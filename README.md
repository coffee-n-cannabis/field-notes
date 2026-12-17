# Field notes

Case notes from security and infrastructure jobs: what was asked, what we found, how we know, what changed, and what we still do not know.

Each note opens with its case header. Client names, hostnames and addresses are removed. Where a name would give the system away, the note says `[removed]`.

The [compromise check](notes/2026-11-22-has-anyone-been-in.md) was done before our [Data and AI](https://github.com/coffee-n-cannabis/paperwork/blob/main/forms/02-data-and-ai.md) rule was written down in December 2026. In it our agents, on the rented model, read logs and records that identify people, with the system owner's yes. Client work now follows the rule.

## The cases

- **2026-12** · [Four hangs our script counted as catches](notes/2026-12-planted-faults.md)<br>Software, with code review. Faults planted in a publish script to test its tests, and the counting turned out to be wrong.
- **2026-11-22** · [Has anyone been in this box?](notes/2026-11-22-has-anyone-been-in.md)<br>Compromise check. Two production servers, asked from inside and from outside, and what the answer does not prove.
- **2026-11-08** · [Restoring a backup copy nobody had restored](notes/2026-11-08-restore-drill.md)<br>Restore drill. 188,416 entries decrypted with every checksum matching, after the first try returned nothing at all.
- **2026-09-12** · [One database setting was wearing out a drive](notes/2026-09-12-one-setting.md)<br>Infrastructure. A 70 to 83% cut in drive writes on the day, from one line of SQL, and the part that one line did not fix.
- **2026-09-10** · [The tunnel made the whole internet look local](notes/2026-09-10-the-tunnel-made-everyone-local.md)<br>Hardening review. An admin API with no login, reachable by anyone, because the tunnel client sat inside the trusted subnet.

## How these are written

- Every number comes from a record made at the time: a log line, a command and what it printed, a commit. Where a note leans on something written down later, it says so.
- What we could not find out is said in the note.
- Software is named where naming it helps the reader. Whose it was is not.
- Open security findings on a live system stay out until they are closed.
- A client's job goes up only with the client's yes in writing, and with their name removed unless they ask for it.

The skeleton we start from is in [`template.md`](template.md). The rules these notes are held to are in [`the-bar`](https://github.com/coffee-n-cannabis/the-bar).

## Copyright

All rights reserved: see [LICENSE](LICENSE). If you think we got a cause wrong, we would like to hear it: [info@coffee-n-cannabis.com](mailto:info@coffee-n-cannabis.com).
