# Has anyone been in this box?

```
CASE     2026-11-22 and 23
JOB      Compromise check
CLIENT   [removed]
SCOPE    Two production servers, Ubuntu virtual machines on one
         hypervisor. One serves a site. One runs chat services.
ASKED    Has anyone but the admins been in either box?
ACCESS   Read-only
REMOVED  Names, hostnames, addresses, the hardening findings
```

The question was scoped before anything was touched: is there a sign that someone other than the admins got into either box, holds a way back in, changed what runs there, took data off it, or took over a staff account on the site.

## The answer

No sign that anyone but the admins had been in either box. Nothing was rated Critical.

The check also produced findings of its own, things that would help a break-in spread or hide. Each went on the fix list with a severity. They are not listed here.

## Asked from inside

- **Who can get in.** Every account with a shell, every authorised key against the list from the last audit, the sudo rules, and the ssh daemon's settings. Every login module belongs to a package, and `pam_unix.so` is byte-identical to Ubuntu's.
- **Who did get in.** Every accepted login in the logs that still existed, grouped by key and source address. Each pair was explained, one of them on evidence we could not fully prove.
- **What runs.** Every process mapped to a known service. A hidden-process check that compares every process ID with the process list, run twice. The kernel was not tainted and had no module without a file. No preload file. Cron, timers and unit files matched the last audit or a written record.
- **What changed on disk.** `dpkg --verify` showed 19 changed files on one box and 14 on the other, all configuration. Every change under `/etc` in 30 days matched a record, a package run or a snap refresh, apart from two files rewritten at every boot: one service's own config, and a network file the boot process writes. Of 3,037 package actions on one box, none fell outside a package-manager run. Of 4,395 on the other, five did, and they were two hand installs of one service's own package.
- **The web layer.** The deployed tree was re-hashed against its commit: 6,517 tracked files, 0 different. In the dependency folder, 21,647 of 21,675 files were identical to a reference copy. Of the other 28, 27 were accounted for and one was not compared. 670 compiled templates were read for dangerous calls, and none had one.
- **Data leaving.** Database accounts unchanged. No dump in a web folder. No response over 50 MB in the logs. In the databases: no start-up SQL, no loadable function, and no trigger that did not belong to the software.
- **Sudo.** Every sudo line one server's journal held: 99,050 of them, in 2,460 shapes, read with no row cap.

## Asked from outside

A sweep run inside a box trusts that box's kernel. These checks do not, or trust it less.

1. **Port scans from another machine.** All 65,535 TCP ports, over IPv4 and IPv6, compared with each box's own list of listeners. A hidden listener that the firewall lets through would answer and not be on the list. Every port that answered was on its box's list.
2. **Traffic counters read at the same moment** inside each guest and on the hypervisor under it. For one box the two counts of bytes sent were 1,562 bytes apart, out of roughly 747 billion. An implant that hid its traffic from the guest's own counters would show up as a gap.
3. **Files against the packages their publishers ship.** The packages were fetched on a third machine for each box's exact versions, and opened with `ar` and `tar` only.
   - 48 core binaries, `sshd`, `sudo`, `login`, `bash` and `libc` among them: 48 of 48.
   - The libraries those link, and the login modules: 97 of 97.
   - A wider set that included every setuid and setgid file on both boxes outside snap images: 242 of 242.
4. **Hand-installed binaries against their official releases.** All identical.
5. **The Python packages one daemon loads from a home folder.** 279 of 285 files equal the wheels PyPI publishes. The other six are the records pip writes at install.
6. **The hypervisor's definition of each machine.** One disk, one network card, no shared folder, no passed-through device, no snapshot.
7. **The ssh host keys** of both boxes equal the ones another machine had recorded earlier.

## The tools were proven first

Every script was proven before it ran on a box: on another machine with a seeded fault, or on files already settled by hand. Passes that ran as root were checked for writes and rehearsed.

Four of the flaws found in our own tools mattered. The first sweep script and two hand-typed passes capped their output, and were run again with no cap. One later pass also had a cap and was not rerun, so the claim resting on it is marked not proven. The first port scanner missed open ports and was dropped. And the step that masked addresses let one outside address through into an evidence file.

## What this does not prove

- **A kernel-level implant cannot be ruled out from inside a running box.** The outside checks narrow it. Reading each machine's disk from the hypervisor with the machine stopped would narrow it further, and was not done.
- **Time.** The logs only go back so far, days for some and weeks for others. Before those dates this run saw nothing.
- **The scans were from the local network and TCP only.** UDP sockets were listed by process from inside, which trusts the box.
- **Some binaries were built on the boxes from source** and were not checked against a source.
- **Byte counts cannot rule out a small leak** on a box that moves a lot of traffic.

## Footprints

A read-only check still leaves marks. This one left key logins and sudo lines in each box's logs, at least two kernel modules that `ss` loaded and that stay until a reboot, a few hundred web requests, and port scans in the firewall log. What we saw is listed in the report, with times.

## The check on the check

Someone who had run none of it read the report against the saved evidence and re-ran the checksum list over the evidence files. The first read passed it with corrections. The second failed it: the report called one binary package-owned while our own evidence listed it among files no package owns. A further pass showed the package does own it, and that the list had been wrong. The third passed it with six corrections: wording, citations, and one inference that had not been marked as one. A separate check of the evidence then faulted 13 statements, and the re-reads went on until nothing more was required. The answer held through every round.

## What we took from it

- Ask the box. Then ask something that does not trust the box.
- Give the date range with the answer. "No sign since" a date is as far as the logs let anyone go.
- Print every row. Passes that ran under a cap had to be run again, or their claims marked not proven.
