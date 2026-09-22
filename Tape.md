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
| `<ext>` | Any file extension (e.g., `.img`, `.tap`) |

Examples:
- `TP0_512.img` - Tape on SCSI ID 0, 512-byte blocks
- `TP3.tap` - Tape on SCSI ID 3, default block size

A single image file holds one tape file. The end of the file is its filemark, followed by end of data.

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

Tape images grow as the host writes them, so a blank tape is an empty (0-byte) image file or an empty multi-file tape directory. There is no need to preallocate the image. A host that checks for a blank tape by reading at the beginning gets a filemark on the first read and end of data on the next, and can then write the tape.

To limit how much a host can write, set `TapeCapacityMB` (see below).

### Configuration via bluescsi.ini

```ini
[SCSI0]
Type = tape
BlockSize = 512
TapeCapacityMB = 500
```

| Setting | Default | Description |
|---------|---------|-------------|
| `BlockSize` | 512 | Block size in bytes |
| `TapeCapacityMB` | 0 (unlimited) | Maximum tape length in megabytes. A write that would cross the limit is refused with VOLUME OVERFLOW and the end-of-medium bit set, and READ POSITION reports end of partition once the head reaches the limit. |

The default SCSI inquiry response identifies as `BLUESCSI TAPE`. An Apple-specific variant (`APPLE_TAPE`) is used when Apple quirks are enabled.

## Supported SCSI Commands

| Command | Code | Description |
|---------|------|-------------|
| REWIND | 0x01 | Reset tape position to beginning |
| READ BLOCK LIMITS | 0x05 | Report min/max block size |
| READ(6) | 0x08 | Read blocks from tape (fixed or variable length) |
| WRITE(6) | 0x0A | Write blocks to tape (fixed or variable length) |
| WRITE FILEMARKS | 0x10 | End the current tape file |
| SPACE | 0x11 | Move forward/backward by blocks or filemarks |
| VERIFY | 0x13 | Verify blocks (byte compare not supported) |
| ERASE | 0x19 | Erase from current position to end of tape |
| LOCATE(10) | 0x2B | Seek to a specific block position |
| READ POSITION | 0x34 | Report current tape position |

Standard SCSI commands (INQUIRY, MODE SENSE, MODE SELECT, REQUEST SENSE, TEST UNIT READY) are also supported through the common SCSI2SD layer.

## Operations Detail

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

### Mode Page 0x10 (Sequential Device Configuration)

Reports density code 0x13 (DAT Data Storage) with a 100ms write delay and auto-generation of end-of-data markers.

## Limitations

- A single image file holds one tape file and one filemark; use a multi-file tape directory for archives with several files
- **VERIFY with byte compare** is not supported (returns ILLEGAL REQUEST)
- No data compression support
- No partition support (single partition only)
- OMTI compatibility mode forces fixed-block reads/writes regardless of host request

## Compatibility

The OMTI tape drive quirk mode is automatically applied for hosts that require it. In this mode, all read and write operations use fixed-block transfers regardless of what the host requests.