# 5 · Deploy, collect, compare

**Goal:** the exact change Predict judged, on the routers, and `workshop verify compare` saying **MATCH**.
*About 25 minutes.*

**Why this matters.** Approval is only worth something if what gets deployed is what was approved. Then Verify closes the
loop: it checks the real network against what Predict promised.

## Deploy, one step at a time (10 min)

Be on `main` with the merge pulled (exercise 4, step 3). The green check's summary has these four commands written out
with your values, ready to copy:
```
workshop deploy gates --pr N --confirm HASH
workshop deploy render --pr N
workshop deploy apply --pr N --confirm HASH
workshop deploy readback
```
`N` is the merged pull request's number. `HASH` is the first 7 characters of the candidate's sha256: the exact bytes
Predict judged (not a git commit). Get it wrong and the refusal prints the right command.

1. **Gates**: every check, nothing sent. The evidence is a PASS for this lab; the candidate and requirements are the ones
   predicted; the pull request is merged with its check green; your baseline is still the newest; and the routers still
   match it (nobody changed one by hand). Try `--confirm 0000000` to see a refusal.
2. **Render**: a dry run, two ways. The lines inside Forward's model, and the same lines staged on r4 in an EOS
   configuration session, with r4's own diff, then thrown away. They should agree. If they didn't, what Predict judged
   wouldn't be what the router does: stop there.
3. **Apply**: the gates again, then the same session for real: load, diff, commit. A line the router refuses aborts the
   whole session, so a change never half-applies. Nobody approves it here: the merge was the approval, bound to these bytes.
4. **Readback**: r4's BGP config, checked line by line against what was sent.

<details><summary>What NAPALM does, by hand (optional, before you apply)</summary>

```
docker exec -it clab-autocon6-r4 Cli
enable
configure session preview
router bgp 65004
address-family ipv4
no network 10.20.30.0/24
show session-config diffs
abort
exit
```
`show session-config diffs` is the router's own diff of a change that isn't live yet. NAPALM's `compare_config` is that
command, `discard_config` is `abort`, `commit_config` is `commit`. **Type `abort`**: a session left open blocks NAPALM
("Session is already in use"). To clear one: `docker exec clab-autocon6-r4 Cli -p 15 -c "configure session preview abort"`.
</details>

## Verify, one step at a time (10 min)

```
workshop verify probe       # real packets from the client: 8080 open, 2222 blocked
workshop verify collect     # the collector again, on the network as it is now
workshop verify upload      # into Forward, as a post-change snapshot
workshop verify wait        # Forward builds its model of the real, changed network
workshop verify compare     # every requirement on that model, against the prediction
```
The last line should start `verify: MATCH`. A `DIFFERENT from the prediction` line is the thing to look for.

Don't expect the network to look different. The two stale advertisements were never in anyone's routing table, so no
route changes. That's the good result. `workshop data diff --against post` shows it from Forward's side.

That's the loop: **Baseline → Propose → Predict → Approve → Deploy → Verify**.

## What you just proved

The model said which tests would pass, and the real network, collected again, agreed. That's the evidence that lets you
trust the next prediction. Be precise about what MATCH compares: each requirement's verdict, predicted against collected,
plus the live probes. Not every route.

**At work:** this is the part you keep even if you change every tool. Write down what you expect, deploy, and compare.

**Behind?** `workshop deploy gates`, `apply` and `readback` (skip `render`), then the five verify steps.

**Next:** [6 · Beyond the lab](06-beyond.md), optional: what to check before you trust this at work.

<details><summary>Finished early?</summary>

- **Deploy in a change window:** `workshop deploy apply --pr N --confirm HASH --at HH:MM` checks every gate now, waits,
  and checks them all again when the window opens. Change a router in between (`workshop link down` in a second
  terminal) and nothing is sent. The Codespace's clock is UTC: prefix `TZ=America/Chicago` (your zone), or give an ISO
  time with its offset.
- **Make it drift.** Add a line on r4 by hand (`docker exec -it clab-autocon6-r4 Cli`, `enable`, `configure`,
  `router bgp 65004`, `address-family ipv4`, `network 10.20.50.0/24`), then the verify steps again. Which test catches
  it? The pull request check can't: it never reads the routers. Put it back with `workshop restore`, then the baseline steps.
- **The records:** `jq . $WORKSHOP_STATE_DIR/$WORKSHOP_LAB_ID/deploy.json` (what was sent, and r4's diff) and `verify.json`.
- What the gates, render and MATCH do and don't protect: [How it works](how-it-works.md).
</details>

More: [NAPALM](https://napalm.readthedocs.io/en/latest/) · [EOS configuration sessions](https://www.arista.com/en/um-eos/eos-configure-session) · [the gates](how-it-works.md#e-the-gates-and-what-approval-means-here) · [Go deeper](go-deeper.md)
