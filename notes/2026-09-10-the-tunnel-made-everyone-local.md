# The tunnel made the whole internet look local

```
CASE     2026-09-10
JOB      Hardening review of DNS and tunnels
CLIENT   [removed]
SCOPE    Two DNS zones, four tunnels, 44 public hostnames
ACCESS   Read-only API access for the audit. The same-day fixes
         used separate edit access and the hosts themselves.
REMOVED  Names, hostnames, addresses, which app it was
```

The worst of what the audit found was fixed and verified the same day. Every change was then checked again against the live systems, and 21 of 21 checks passed. A short list stayed open at close, some of it parked by choice. Open items stay out of this note until they are closed.

## The worst one

The first pass read configuration. The second pass asked each of the 44 hostnames what it would hand to a stranger.

One of them answered. The web admin of `[removed]`, a self-hosted app, returned its version and its live data to an anonymous request with no credentials.

## Cause

The app has a setting that skips the login for callers from listed subnets. The local network was on the list.

The tunnel client, `cloudflared`, ran on a host inside that network. Every request that came in through the tunnel reached the app with that host's address as its source. So every visitor from the internet arrived looking local, and the app let them in.

Cross-site request protection was off on the same app.

## What it would have allowed

The app's API is not read-only. An anonymous caller could change its settings, and one of them is enough to run a command inside the app's container, for anyone who found the hostname.

We ran the two read calls that proved it. No write was tested, and nothing was changed until the fix.

## What changed, the same day

- The public hostname was deleted. It no longer resolves. That was the hole.
- Cross-site request protection was turned on, live, without a restart.
- Everything that depends on the app was checked afterwards and still worked.
- If that app is ever wanted from outside again, it goes behind an access proxy with a login of its own.

## Then we hunted the pattern

A third pass looked for the same shape everywhere else: a login bypass keyed on source address, behind a tunnel whose source address is always local.

That one app was the only real instance. The other exposed services were checked for a setting of that kind, and none had one that tunnel traffic could match.

The pass found a related problem. A Gitea server behind one of the hostnames was set to trust the `X-Forwarded-For` header from any source (`REVERSE_PROXY_TRUSTED_PROXIES = *`). That is not a login bypass, but it lets a client forge the address it appears to come from, which spoils the audit log and sidesteps the login rate limit. Trust was narrowed, and we verified that a client's real public address is still what gets logged.

## The check that passed and should not have

The first attempt at that last fix scoped the trust to the wrong network. We assumed `cloudflared` would appear from the container bridge. It runs on the host's network and appears as the host.

The fix quietly broke the header handling. Our script's check passed anyway, because it only looked for the one wrong value we had predicted.

The Cloudflare fix script had a false result of its own, in the other direction. Its smoke test probed a guessed path, got a 401 login prompt, and reported that as a firewall block. The other fifteen checks passed, and the script was corrected.

## Other findings

- **Two DMARC records on one domain.** A domain that publishes more than one is treated by receivers as publishing none (RFC 7489, section 6.6.3), so the strict `p=reject` record was protecting nothing. The weaker record was deleted.
- **A firewall skip rule that matched by substring.** It was written for one path prefix and skipped most of the firewall for it. Because it matched with `contains`, any path with that word anywhere in it got the same pass. It now uses `starts_with`, as its sibling rules already did.
- **Dead records, a lame delegation and an orphaned tunnel** were deleted. Nine live services were checked again afterwards.

## What we took from it

- A tunnel moves the edge of your network to wherever the tunnel client runs. Anything that trusts "local" now trusts the tunnel.
- After reading the configuration, request every public hostname with no credentials and look at what comes back. The configuration pass did not find this. The anonymous request did.
- When a fix changes which addresses are trusted, test that the logged address is a public one. Do not test that it is not one particular private address.
