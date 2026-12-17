# Restoring a backup copy nobody had restored

```
CASE     2026-11-08
JOB      Restore drill
CLIENT   [removed]
SCOPE    The newest database dump and the newest full file
         archive of one site, both encrypted zips
ASKED    Would this copy come back?
ACCESS   Read-only on the storage host. A scratch database on a
         development machine.
REMOVED  Names, hostnames, paths
```

This was a drill. Nothing was broken. One copy of the site's backups, the one held on the storage host, had never been restored from. An earlier drill, on 10 September, had tested a different copy.

## What we did

We took the newest archive of each kind. The scope was written down and agreed before we started. The storage host was only read.

### The database

- The archive is 258 MB and holds one entry. It decrypted to 1.88 GB in 7 seconds.
- The dump has 234 `CREATE TABLE` lines, and no `USE` or `CREATE DATABASE` line. That matters: a dump like that can only load where you point it.
- It loaded into a new, empty MySQL 8.0 database on a development machine: exit 0, in 394 seconds. That machine was also running another job's test suite, and the archive check below, at the time. September's smaller dump had taken 2 minutes 54 seconds.
- We compared the table count and the row counts of six tables against the development copy of the same data, which was about four hours older than the backup. Every difference ran the way four hours explain. Nothing was missing.

Then we dropped the drill database and deleted the copied archive and the extracted dump.

### The full archive

It is about 10 GB.

**First try,** as scoped: stream it over SSH into `bsdtar`. Zero bytes, zero entries, and an error that read `bsdtar: (null)`.

The archive was fine. A zip read from a pipe cannot seek, and this archive's layout needs seeking. The database archive had worked because it was read from a file. The big one could not be copied over to do the same, because the machine running the drill had 11 GB free: too little for the 10 GB copy and the work around it.

**Second try,** a change from the scope and still read-only: we read the archive where it sat, over a read-only network mount, and unmounted on exit.

- 188,416 entries
- 10,174,169,497 bytes decrypted, in 351 seconds
- 0 error lines

Every entry decrypted and its checksum matched. Nothing was written to disk.

## What it found that it was not looking for

The development database was keeping 30 days of binary logs, about 13 GB, on a disk that was 96% full. It does not replicate, so the logs served nothing.

Deleting them needed a yes, so we asked, and got one. Expiry is now one day, and the disk went from 8.8 GB free to 21.

## Footprints

The decryption key was handed to `bsdtar` as a command-line argument, twice. It was read from the password store inside the command, so it was never typed and never reached shell history. For as long as each run took, it could be read in that one machine's process list. It was never printed and never written to a file, and it did not leave that machine, so there was nothing to rotate.

## What we took from it

- Test the copy you would reach for on a bad day. It may not be the one that is easiest to test.
- `bsdtar: (null)` on a zip read from a pipe is about the pipe. Read the zip from a file or a mount.
- After a restore, compare row counts against a second copy and explain the direction of every difference.
- Keep a key off the command line. Every argument shows in the process list.
- Write down where you departed from the plan, and what you cleaned up.
