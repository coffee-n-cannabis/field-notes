# One database setting was wearing out a drive

```
CASE     2026-09-12
JOB      Infrastructure: a host audit, and one fix from it
CLIENT   [removed], on hardware we host for them
SCOPE    A virtualisation host, the consumer NVMe drive under its
         guests, a MySQL 8.0 server in one guest
ACCESS   One live setting changed, on the production database
REMOVED  Names, hostnames, what the database serves
```

## What the audit saw

On 8 September the audit looked at how much was being written to the NVMe drive under the host's virtual machines: 31.03 TiB since the last boot, about 3.5 TiB a day. It is a consumer drive.

Most of that traced to one guest, and inside that guest to one process. In the 4.9 days since its last boot the guest had written 3,458 GiB. The database server accounted for about 2,980 GiB of it, which is 86%. The audit put the ratio at about 74 times more page flushing than the redo log it was protecting.

The database was not busy:

- its buffer pool was 84% free pages
- it had 2 dirty pages at the moment we looked
- it had written 97.1 million pages to disk to carry 21.0 GB of redo log

## Cause

`innodb_idle_flush_pct` was at 100, which is the default in MySQL 8.0.

The MySQL manual says the setting "limits page flushing when InnoDB is idle" and is a percentage of `innodb_io_capacity`. On this server that was 1000. At 100%, an idle database is allowed the full flushing rate. The same page of the manual says that limiting it "can help extend the life of solid state storage devices".

## What changed

One statement, on 12 September:

```sql
SET PERSIST innodb_idle_flush_pct = 0;
```

It takes effect at once, needs no restart, and `PERSIST` keeps it across one.

| | Before | After |
|---|---|---|
| Database page flushing | 229.8 pages/s | 3.2 pages/s |
| That guest's writes | 1,227 GiB/day | 26 GiB/day |
| The physical drive | about 6,400 GiB/day | 1,065 GiB/day |

The after figure is a five-minute average, and the cut is 83%. The record does not say how the before figure was sampled. It is higher than the audit's average since boot, which was about 3.5 TiB a day. Against that average, the cut is about 70%, by our arithmetic on the record's figures.

The drive was at 57% of its rated wear, with full spare capacity and no media errors. The record of the fix projected its life going from about four months to about two years, from the five-minute sample. A follow-up audit five weeks after the fix measured the drive at 61% worn, writing about 1.6 TB a day against the first audit's 3.8 TB (the 3.5 TiB above). On those figures it projected about ten months of rated life left; the first audit, on its full-day figures, had put it at about five.

We left `innodb_io_capacity` at 1000. The one setting took nearly all of it, and the 3.2 pages a second left over is real work.

## What it costs

The manual names the side effects: "a longer shutdown time following a lengthy idle period, and a longer recovery period should a server failure occur".

The sign of trouble would be the count of dirty pages climbing towards the dirty-page low-water mark (`innodb_max_dirty_pages_pct_lwm`, 10% of the buffer pool), about 104,857 pages on this server, by our arithmetic. In testing it levelled off near 7,700.

Undoing it is the same statement with 100.

## Still open, as of that day

The drive was still writing ten to twenty times what the guests wrote: 1,065 GiB a day, against 50 to 100. Three causes were verified:

- the VM images sit on a copy-on-write filesystem with copy-on-write left on
- that filesystem writes its metadata twice
- a daily snapshot was still alive 13 hours after it was taken, and a live snapshot forces a new extent for every overwrite beneath it

Turning copy-on-write off needs a maintenance window, since an image only gets that flag when it is created. Shortening the snapshot's life does not. Both went on their own list.

## What we took from it

- Sample for long enough. Ten-second samples of the drive ranged from 6 to 36 MiB/s and could have been used to show anything. Five minutes was the floor.
- Look at the write rate as well as the health readout. The readout was clean. It was the rate that was wrong.
- On any MySQL 8.0 server that sits on an SSD and is idle for much of the day, check `innodb_idle_flush_pct`. It arrived in 8.0.18 and defaults to 100.
