# HANDOFF — extreme-challenges verification (DELETE THIS FILE WHEN DONE)

> Temporary working notes for finishing the live verification of branch
> `feature/extreme-challenges` on **charlie** (native Arch Linux). Delete this
> file in the final commit, before opening the PR.

## Goal

Every extreme-challenge solution (lessons 00–05) must be run against a live lab
and shown to work **verbatim as written in the README**, plus every lesson's
pytest suite must pass, before the branch gets a PR. Nothing has been merged.

## Status

Verified on a Mac (Docker Desktop arm64, 16 GB, containerlab 0.83.0 in a
container, gNMIc 0.40.0, ansible-core 2.22.1). Fixes already committed on this
branch:

| Lesson | Item | Result |
|---|---|---|
| 05 | Ch.1 route hijack | **Fixed.** Solution had no setup commands; added them. Blackhole uses `next-hop-groups group nhg-blackhole blackhole` (student report confirmed: `ip-address 192.0.2.1` leaves the static route inactive). Hijack policy now chains `[export-hijack export-connected export-bgp]` with `default-action next-policy` so /31s don't leak. Replayed verbatim: pass. |
| 05 | Ch.2 graceful spine drain | **Rewritten.** LOCAL_PREF is stripped over eBGP (leaves showed `No LocalPref`, kept ECMP). Now AS-path prepend (`as-number 65000 repeat-n 3`, `next-policy`), staged restore (re-enable → wait 4/4 sessions → undrain). 0 / 3,918 pings lost. Replayed verbatim: pass. |
| 04 | Ch.1 AS-path prepend | **Fixed.** `as-number [65003 65003 65003]` is a parse error → `as-number 65003 repeat-n 3`, chained with `next-policy`. Pass. |
| 04 | Ch.2 prefix filter | **Fixed.** After exercise 2, srl1 relearns 10.1.4.0/24 via srl3; filter now on both neighbors (10.1.2.2, 10.1.3.2). Pass before and after exercise 2. |
| 03 | Ch.1 routing loop | **Fixed.** SR Linux rate-limits ICMP TTL-exceeded; solution now uses `traceroute -n -q 1 -z 1000 -w 2 -m 12` and explains the `*`s. Pass. |
| 03 | Ch.2 fourth spoke | **Fixed** placeholder `<srl1-link-ip>` and showed inventory entry. Built and passed (all pings 0% loss). |
| 01–03 tests | container-count tests | **Fixed.** Current containerlab adds a `<node>-netns` helper per SR Linux node (label `clab-internal-node=true`); tests now exclude them. Lesson 03 suite 22/22 on Mac. |
| 04, 05 suites | pytest | 12/12 and 26/26 on Mac. |

## Remaining work (do on charlie)

1. **Toolchain** (non-interactive; pin versions, never `latest`):
   containerlab (current release from containerlab.dev install script or AUR),
   gnmic, ansible-core (current), docker running, user able to run docker.
   `uv` for pytest (`uv run --group test pytest tests/ -q` from each lesson dir).
2. **Lesson 00** — not yet tested. Native host only (ip netns / iptables).
   - Ch.1 three-namespace isolation: run solution verbatim, then cleanup.
     Note Docker may own the FORWARD chain policy; confirm cleanup restores state.
   - Ch.2 DIY port forwarding: **suspected broken.** `curl localhost:9090` with
     OUTPUT DNAT to 10.0.0.1:8080 likely needs `sysctl net.ipv4.conf.all.route_localnet=1`
     and a MASQUERADE/SNAT for source 127.0.0.1; the solution's
     `-s 10.0.0.0/24 -o br-study MASQUERADE` matches the wrong direction.
     Also check `echo -e` under `sh` and `nc -q` availability. Fix the README
     with whatever actually works and replay verbatim.
3. **Lesson 01** — not yet tested. Ch.1 full mesh (4 SR Linux), Ch.2 startup
   configs (`show interface brief` does not show descriptions/IPs — verify the
   solution's verification commands actually show what the criteria claim).
   Run suite (01 container-count test was changed: it now filters
   `name=clab-first-lab` — confirm the lab name matches).
4. **Lesson 02** —
   - Suite on Mac: 24/25. `test_srl1_pings_srl2` fails consistently: route
     to 10.1.2.2 becomes usable ~5 s after the playbook, fixture waits 5 s.
     Re-run natively; if it still fails, add a short retry loop to that test.
   - Ch.1 IP scheme: **suspected incomplete.** Lesson 02 has no static routes,
     so the solution's `host1 ping 10.99.2.2` (host1→host2 across routers)
     should fail. Solution's topology snippet also drops `ip link set eth1 up`.
   - Ch.2 duplicate IP: **suspected wrong.** host1/host2 are on different L2
     segments, so srl1's ARP only reaches host1 — the "flapping ARP" claim
     should not reproduce. Rewrite to match observed behavior.
   - Note: lesson 02 playbook uses `lookup('template', …) | from_json`, which
     fails on ansible-core 2.17 but works on 2.22. Record, don't fix.
5. **Re-run all six suites natively** on charlie and replay every challenge
   block verbatim (lessons 03–05 were already verified on Mac; a fast re-run
   is enough).
6. Delete this file, commit, push, then open the PR.

## Method: replay solution blocks verbatim

Extract SR Linux `set`/`delete` lines from the Nth code block of a README
section and pipe them into a node as one candidate commit:

```python
# extract.py <README> "<## section heading>" <N>
import sys, re
text = open(sys.argv[1]).read(); sec = sys.argv[2]; n = int(sys.argv[3])
body = text.split(sec, 1)[1].split('\n## ', 1)[0]
blocks, cur = [], None
for line in body.splitlines():
    if line.startswith('```'):
        if cur is None: cur = []
        else: blocks.append(cur); cur = None
    elif cur is not None: cur.append(line)
blocks = [b for b in blocks if any(re.match(r'(set|delete) /', l) for l in b)]
print('\n'.join(l for l in blocks[n] if re.match(r'(set|delete) /', l)))
```

```bash
python3 -I extract.py lessons/clab/05-spine-leaf-bgp/solutions/README.md "## Extreme Challenge 1" 0 \
  | docker exec -i clab-spine-leaf-bgp-leaf1 sr_cli -ed --post 'commit now'
```

## Gotchas observed

- BGP lessons need the exercise state first: lesson 04 exercise 1 (and 2) and
  lesson 05 exercise 1 are applied via gNMIc JSON files in `gnmic/configs/`.
- Every `sr_cli -c` printed `Parsing error: Unknown token 'commit'` and exited
  1 even for `show version`; stdout was correct. Possibly a Mac/containerized
  artifact — check whether it appears natively.
- Wait for SR Linux readiness (`show system application xdp_lc_1` = running,
  interfaces up) before applying config; BGP fabrics take ~30–40 s to converge.
- Lesson 05 needs ~16 GB for Docker (6 SR Linux nodes); under 8 GB the kernel
  OOM-kills `sr_xdp_lc` and ports show `port-not-present`.
- Deploys leave `topology/clab-<lab>/` and `topology/.lab.clab.yml.bak`
  untracked in the repo; delete them (consider a `.gitignore` entry).
