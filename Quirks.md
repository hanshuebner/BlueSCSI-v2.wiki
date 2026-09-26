Quirks is a setting that allows BlueSCSI to emulate differences vendors may have that may be required for different vintage machines.

This can be set per-device in the [bluescsi.ini](bluescsi.ini) file.

Note: Quirks only changes SCSI behaviors, not any format of images.

## Apple Quirks `1` (Default)

* Adds an Apple vendor page so drives work with Apple utilities.
* Changes the vendor to Quantum.
* Does a read-only check of Hard Disk images to see if they are valid.

This mode is compatible with most other systems as well - hence why it is the default.

## None `0`

No vendor specific quirks added.

## OMTI `2`

* OMTI non-standard LINK control.
* Non standard REQUEST SENSE response.
* Fixes for Tape drive support on OMTI.

## XEBEC `4`

* Provides many vendor specific commands.
* Adds selection workarounds.

## VMS `8`

* Work around for allocation length of inquiry.

## X68000 `16`

* Non Standard 0x00 command.