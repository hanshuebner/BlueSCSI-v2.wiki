BlueSCSI can emulate a SCSI sequential access device (tape drive), allowing vintage computers to read and write tape images stored on the SD card.

## Setup

### Single Tape Image

Place a tape image file on the SD card root with the naming convention:

```
TP<id>_<blocksize>.<ext>
```

| Component | Description |
|-----------|-------------|
| `TP` | Device type prefix (case-insensitive) |
| `<id>` | SCSI ID (0-7) |
| `<blocksize>` | Block size in bytes (optional, default 512) |
| `<ext>` | Any file extension (e.g., `.img`, `.tap`, `.tpc`) |

Examples:
- `TP0_512.img` - Tape on SCSI ID 0, 512-byte blocks
- `TP3.tap` - Tape on SCSI ID 3, default block size

A raw image file holds one tape file of fixed-size blocks. The end of the file is its filemark, followed by end of data. An image in SIMH TAP or TPC format holds a whole tape instead, see below.

### Record-Structured Images (SIMH TAP and TPC)

A SIMH TAP or TPC image holds a complete tape in one file: data records of individual lengths, filemarks between them, and end of data at the end of the file. This is the format emulators and tape copy tools use, so archived tapes can be used directly, and the host can read and write records of any length, as VAX/VMS does with ANSI labels and BACKUP save sets.

| Format | Record layout | Recognized |
|--------|---------------|------------|
| SIMH TAP | 32-bit little-endian length, data padded to an even length, the length again. A length of 0 is a filemark. | By content, whatever the file is called |
| TPC | 16-bit little-endian length, data padded to an even length. A length of 0 is a filemark. | Files named `*.tpc` |

- An **empty** `*.tap` file is a blank SIMH TAP tape, an empty `*.tpc` file a blank TPC tape. The host can write them, and they grow as it does.
- TAP images without padding bytes (the E11 variant) and TPC images without padding bytes are recognized as well.
- SIMH TAP erase gaps are skipped, and the end-of-medium marker `0xFFFFFFFF` ends the data. A record of class 8 (recorded with an error) is returned with MEDIUM ERROR.
- A record can be up to 16 MB in a TAP image and up to 65,534 bytes in a TPC image.
- A raw image whose content does not parse as SIMH TAP stays a raw image, even when it is named `*.tap`. The log shows which format an image was recognized as: `Tape image holds SIMH TAP records`.
- Multi-file tape directories always hold raw image files.

A record-structured image starts in **variable block mode**: a READ returns one record, a WRITE writes one record of the transfer length, and READ BLOCK LIMITS reports 1 byte to the format's maximum. When the host selects a fixed block length with MODE SELECT, every record is one block of that length.

Example: a SIMH TAP image as the tape on SCSI ID 4:

```
TP4/vms-backup.tap
```

### Multi-File Tape (Directory-Based)

A directory can represent a tape with multiple file marks. Each file inside the directory is one tape file, and the end of each file is a filemark:

```
tp0 - my tape/
tape.000
tape.001
tape.002
```

- The directory name uses the same `TP<id>` prefix and has more characters after the ID, e.g. `tp0 - my tape`
- A directory inside a `TP<id>` image directory is also a multi-file tape, e.g. `TP4/backup/`
- Files within the directory are enumerated in lexical order
- Each file boundary acts as a tape file mark
- Reading past a file boundary reports a filemark condition to the host, then automatically loads the next file
- An empty directory is a blank tape; BlueSCSI creates an empty `tape.000` in it on first use

### Blank Tapes

Tape images grow as the host writes them, so a blank tape is an empty (0-byte) image file or an empty multi-file tape directory. There is no need to preallocate the image. A blank tape holds no filemark: a host that checks for a blank tape by reading at the beginning gets BLANK CHECK on the first read, as from an erased cartridge, and can then write the tape.

To limit how much a host can write, set `TapeCapacityMB` (see below).

### Configuration via bluescsi.ini

```ini
[SCSI0]
Type = tape
BlockSize = 512
TapeCapacityMB = 500
TapeDensity = 0x13
```

| Setting | Default | Description |
|---------|---------|-------------|
| `BlockSize` | 512 | Block size in bytes in fixed block mode |
| `TapeCapacityMB` | 0 (unlimited) | Maximum tape length in megabytes. A write that would cross the limit is refused with VOLUME OVERFLOW and the end-of-medium bit set, and READ POSITION reports end of partition once the head reaches the limit. |
| `TapeDensity` | 0x13 (DDS) | Density code reported in MODE SENSE until the host selects one with MODE SELECT. Hosts that check the cartridge type against the drive they expect need the matching code, e.g. 0x10 for QIC-150, 0x11 for QIC-525, 0x13 for DDS. |

The default SCSI inquiry response identifies as `BLUESCSI TAPE`. An Apple-specific variant (`APPLE_TAPE`) is used when Apple quirks are enabled. Set `Vendor`, `Product` and `Version` to present the drive a host driver expects.

## Supported SCSI Commands

| Command | Code | Description |
|---------|------|-------------|
| REWIND | 0x01 | Reset tape position to beginning |
| READ BLOCK LIMITS | 0x05 | Report min/max block size; 1 byte to the format maximum for TAP and TPC images |
| READ(6) | 0x08 | Read blocks from tape (fixed or variable length) |
| WRITE(6) | 0x0A | Write blocks to tape (fixed or variable length) |
| WRITE FILEMARKS | 0x10 | End the current tape file |
| SPACE | 0x11 | Move forward/backward by blocks or filemarks |
| VERIFY | 0x13 | Verify blocks (byte compare not supported) |
| COPY | 0x18 | Copy between the tape and a disk emulated by the same BlueSCSI (raw images) |
| ERASE | 0x19 | Erase from current position to end of tape |
| LOCATE(10) | 0x2B | Seek to a specific block position |
| READ POSITION | 0x34 | Report current tape position |
| COPY AND VERIFY | 0x3A | Same as COPY |

Standard SCSI commands (INQUIRY, MODE SENSE, MODE SELECT, REQUEST SENSE, TEST UNIT READY) are also supported through the common SCSI2SD layer.

## Operations Detail

### TAP and TPC images

On a record-structured image every command works on records:

- **READ** in variable block mode returns one record. When the record is shorter or longer than the transfer length, the host gets the data that fits and CHECK CONDITION with the incorrect length indicator (ILI) set; the `info` field holds the transfer length minus the record length, negative for a longer record. The head moves behind the whole record. With the SILI bit set, a length mismatch is not reported. Reading a filemark reports it with the filemark bit, reading at end of data reports BLANK CHECK.
- **READ** with the fixed bit returns records of the selected block length; a record of another length ends the transfer with ILI set and the count of blocks not transferred in `info`.
- **WRITE** in variable block mode writes one record of the transfer length; with the fixed bit, one record per block.
- **WRITE FILEMARKS** writes as many filemarks as requested into the image.
- **SPACE** moves over records, over filemarks, or to end of data, in both directions. For reverse spacing the `info` field holds a negative residue, per SCSI-2.
- **LOCATE** and **READ POSITION** count records and filemarks from the beginning of tape.
- Writing anywhere cuts the image at the head first, as on a real tape. Each writing command flushes the image file to the SD card.
- **COPY** is refused with ILLEGAL REQUEST.

The rest of this section describes raw images.

### READ

Supports both fixed-length (multiple blocks per transfer) and variable-length (single block) reads. A read that ends exactly at the end of a file returns its data with GOOD status. A read that runs into the end of a file transfers the blocks before the filemark and reports the filemark with CHECK CONDITION status; the sense data `info` field reports how many blocks were NOT transferred, per SCSI-2 spec. On a multi-file tape the next read begins in the following file. Reading behind the last filemark reports BLANK CHECK (end of data).

### WRITE

Writes data at the current tape position and grows the image file as needed. Both fixed and variable-length writes are supported. As on a real tape, writing destroys everything behind the head: the image file is cut at the write position, and on a multi-file tape the files that follow are deleted. Write-protected tapes return WRITE PROTECTED sense. When `TapeCapacityMB` is set, a write that would cross the limit is refused with VOLUME OVERFLOW.

### WRITE FILEMARKS

Ends the current tape file at the head position. A single image file holds one filemark, its end. On a multi-file tape each further filemark becomes a new, empty image file, named after the current file with its number incremented: `tape.000` → `tape.001`, `tape_001.tap` → `tape_002.tap`, `backup.tap` → `backup_001.tap`. Data written behind the last filemark starts a new file. A count of zero flushes buffered data.

### ERASE

Cuts the tape at the head position. Everything behind the head is deleted.

### SPACE

- **Code 0** - Space by blocks: Move forward or backward a specified number of blocks within the current file. Running into a filemark or beginning of tape stops with the matching sense data.
- **Code 1** - Space by filemarks: Move forward or backward over filemarks. Spacing back over a filemark positions in front of it, at the end of the preceding file.
- **Code 3** - Space to end-of-data: Positions behind the last filemark

### LOCATE / SEEK

Positions the tape to a specific block address. Simulates a 10ms seek delay. Validates the target position against tape capacity.

### READ POSITION

Returns a 20-byte response including:
- Beginning-of-partition (BOP) flag when at position 0
- End-of-partition (EOP) flag when the head has reached the `TapeCapacityMB` limit
- Current block position (32-bit, big-endian)

### COPY / COPY AND VERIFY

The tape acts as copy manager for a copy between itself and a disk emulated by the same BlueSCSI. Function code 00h copies disk blocks onto the tape at the head position; function code 01h copies tape blocks at the head position onto the disk. A partial tape block at the end of a segment is padded with zeros when the pad bit is set. The copy runs inside the firmware, so the tape stays connected to the host until all segments are done, and the host gets GOOD status once the copy is complete. A segment whose disk is on another SCSI device is refused with ILLEGAL REQUEST, since BlueSCSI does not issue commands on the bus while it emulates a target.

Streamer drives of the QIC era, such as the Tandberg TDC 3600 and 3800 series, implement COPY as a backup facility: the host hands the drive a list of disk block ranges and the drive reads them from the disk itself. The Nixdorf 8870 Quattro/46 running TAMOS backs up and restores the system disk this way.

### MODE SELECT / MODE SENSE

The density code and the buffered mode that the host selects with MODE SELECT are reported back in MODE SENSE. A block length of 0 in the MODE SELECT block descriptor selects variable block mode, and MODE SENSE then reports a block length of 0; a non-zero block length selects fixed block mode with that length. Raw images start in fixed block mode, TAP and TPC images in variable block mode. Until the host selects a density, MODE SENSE reports the `TapeDensity` setting. Mode page 0x10 (Sequential Device Configuration) reports a 100ms write delay and auto-generation of end-of-data markers.

## Limitations

- A raw image file holds one tape file and one filemark; use a multi-file tape directory or a TAP/TPC image for archives with several files
- Raw images keep no record lengths: variable-length reads return one block of the configured block size, and variable-length writes must be one block long
- **VERIFY with byte compare** is not supported (returns ILLEGAL REQUEST)
- **COPY** works only between a raw tape image and a disk emulated by the same BlueSCSI
- No data compression support
- No partition support (single partition only)
- OMTI compatibility mode forces fixed-block reads/writes regardless of host request

## Compatibility

The OMTI quirk mode is selected by setting `Quirks = 2` in the `[SCSI]` section of `bluescsi.ini`; no `System` preset selects it. In this mode, all read and write operations use fixed-block transfers regardless of what the host requests. See [Quirks](Quirks).

### Tested hosts

**SunOS 4.1.4 (SPARCclassic):** `tar` to `/dev/nrst0`, `mt rewind`, `mt fsf` and `mt status` work with a multi-file tape directory. SunOS drives the tape with its generic (Exabyte-like) profile for unknown Inquiry strings. On a Pico 1 board, set `MaxSyncSpeed = 0`, since synchronous transfers with the ESP controller hang. `tar` on a no-rewind device reports "unexpected EOF" after the last archive because BSD close semantics do not space over the filemark; that is the driver's behavior, not a tape error.

**Nixdorf 8870 Quattro/46 running TAMOS:** TAMOS labels the tape, backs up the system disk with COPY and checks the cartridge type from the density code. Both the system disk and the tape live on the same BlueSCSI. Working settings:

```ini
[SCSI4]
Vendor = "TANDBERG"
Product = "TDC 3820"
Version = "01.0"
TapeDensity = 0x10
TapeCapacityMB = 525
```

with the tape as a multi-file directory, e.g. `TP4/tape/`.