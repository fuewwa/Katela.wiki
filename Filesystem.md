## Overview

Katela does not have a real filesystem in the traditional sense. Instead, the entire file
table is a single fixed-size in-memory array that gets serialized as one
flat image and written to a fixed location on disk. This keeps the
implementation small, but it also defines the current limits: a hard cap on
file count, a hard cap on file size, and no support for files larger than
that cap.

## In-memory representation

```c
#define MAX_FILES 16
#define FILE_DATA_SIZE 256

struct file {
    char name[32];
    char data[FILE_DATA_SIZE];
};

struct file files[MAX_FILES];
int file_count;
```

`files[]` and `file_count` are the single source of truth while the kernel
is running. Every shell command that touches files (`create`, `set`, `get`,
`rm`, `rename`, `see`) operates directly on this array. `find_file(name)`
does a linear scan over the first `file_count` entries and returns the
index, or `-1` if nothing matches.

Names and file contents are plain, null-terminated C strings. There's no
support for binary data with embedded null bytes, and no support for a file
larger than `FILE_DATA_SIZE - 1` bytes (the last byte is reserved for the
null terminator).

## On-disk layout

The whole `files[]` table is packed into one contiguous byte buffer and
written to a fixed range of disk sectors starting at `FS_LBA_START` (LBA
100). Nothing else on disk is touched by the filesystem code.

```
Offset   Size        Field
------   ----        -----
0        4 bytes     magic number   (0x4B41544C, ASCII "KATL" reversed)
4        4 bytes     file_count     (how many entries follow)
8        288 bytes   entry 0        (32 bytes name + 256 bytes data)
296      288 bytes   entry 1
...
8 + n*288            entry n
```

With `MAX_FILES = 16` and `FILE_DATA_SIZE = 256`, the full image is:

```
8 (header) + 16 * (32 + 256) = 4616 bytes
```

Rounded up to whole 512-byte sectors, that's `FS_IMAGE_SECTORS = 10`
sectors (5120 bytes on disk). Only `file_count` entries are meaningful;
unused entry slots are still zero-filled and written, but ignored on load.

This entire image is read or written as one unit — there is no
partial/incremental write. Every save rewrites all 10 sectors from
scratch, even if only one file changed.

## Loading at boot: `fs_load()`

Called once, early in `kernel_main()`, right after `init()`:

1. Read `FS_IMAGE_SECTORS` sectors starting at `FS_LBA_START` into a
   scratch buffer via `ata_read_sectors()`.
2. If the read fails (no disk attached, hardware not ready), fall back to
   `file_count = 0` — an empty filesystem, not a crash.
3. Check the first 4 bytes against `FS_MAGIC`. If they don't match, this is
   either a blank/uninitialized disk or something that isn't a Katela
   filesystem image — fall back to `file_count = 0` rather than trusting
   whatever garbage bytes are there.
4. Read `file_count` from the next 4 bytes and sanity-check it against
   `MAX_FILES`. An out-of-range value (corruption, or a stale image from a
   build with a different `MAX_FILES`) also falls back to an empty
   filesystem instead of reading past the array bounds.
5. Copy each of the `file_count` entries (name, then data) out of the
   buffer into `files[]`.

The magic number exists specifically so a fresh `disk.img` (all zeros)
or a disk that's never had Katela on it doesn't get misread as "zero
files, but otherwise valid" versus "not our data at all" — both currently
resolve to `file_count = 0`, but the check is what prevents a corrupted or
foreign disk from being loaded as if it were valid.

## Saving: `fs_save()`

`fs_save()` does the reverse: zero the scratch buffer, write the magic
number and `file_count`, copy every entry from `files[]` into the buffer
in the same layout described above, then write all `FS_IMAGE_SECTORS`
sectors back with `ata_write_sectors()`. There's no partial update and no
return value checked by the callers — a failed write is currently silent.

`fs_save()` is called after every operation that mutates `files[]`:
`create`, `set`, `rm`, `rename`, and the `swiss` editor's `?<name>` script
save. `get` and `see` are read-only and never trigger a save.

## Limitations

This is a deliberately minimal design, not a general-purpose filesystem.
Known limitations, in rough order of how much they'll matter:

- **Fixed capacity.** At most `MAX_FILES` (16) files, each at most
  `FILE_DATA_SIZE - 1` (255) bytes. There's no way to store anything
  larger without changing these constants and rebuilding.
- **No directories.** Every file lives in one flat namespace.
- **Whole-image rewrite.** Every single save rewrites the entire image,
  including all unused/empty slots. This is fine at this scale, but
  doesn't scale to a larger `MAX_FILES`/`FILE_DATA_SIZE` without becoming
  slow.
- **No integrity checking beyond the magic number.** There's no checksum
  or CRC over the data itself, so silent disk corruption (a bit flip, a
  torn write) isn't detected — only "this clearly isn't a Katela image at
  all" is.
- **No partition awareness.** The filesystem writes to a hardcoded LBA
  range with no regard for partition tables or anything else that might
  already be on the disk. See the ATA driver notes for why this matters
  on real hardware.
- **No wear leveling / write amplification concerns.** Every save writes
  10 full sectors regardless of what actually changed. Not an issue for a
  hobby OS on QEMU or a spinning disk, but would matter on flash media
  over a long enough time.
- **Single fixed location, single "filesystem".** There's no concept of
  multiple volumes, mount points, or removable storage.

These are all reasonable things to revisit if Katela grows toward
supporting larger, general-purpose files (for example, loading real
executables once a binary loader exists) — that would likely mean moving
away from "one fixed-size array serialized as one blob" toward a real
block-based layout with variable-length files and free-space tracking.