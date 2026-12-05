# 1 · Take a baseline, and write down what must stay true

**Goal:** `workshop baseline check` with every requirement **PASS**. *About 45 minutes.*

**Why this matters.** A prediction only means something against a known "before". The baseline is a snapshot of the
network at a moment you can name, plus tests that say what has to stay true. If nobody writes those tests down, no tool
can tell you a change broke something.

## The network (5 min)

The client `10.10.10.10` sits behind **r1** (AS 65001), the service `10.20.20.20` behind **r4** (AS 65004). **r2** and
**r3** connect them over eBGP, and local preference makes r1 → r2 → r4 the primary path. r4 advertises the service's
subnet `10.20.20.0/24` with a BGP `network` statement. The Your lab page draws the diamond.

Check it with real packets from the client:
```
workshop probe
```
**8080 is open** (the application). **8443 and 2222 are blocked** by r1's `CLIENT-IN` ACL.

## The tests (5 min)

Those behaviors are written down as tests. Read them:
```
cat requirements/baseline.yml
```
Each test has an id, a **kind** and what it expects:

| kind | asks Forward |
|---|---|
| `flow` | can this traffic get through, on this port? |
| `route` | does this router have this route, via this next hop? |
| `path` | which routers does the traffic cross? |
| `nqe` | a query over the model (here: are there stale advertisements?) |

<details><summary>Which test would catch the service going down? Which would catch 2222 opening up?</summary>

The service going down: `APP-EXISTING` (with `ROUTE-SERVICE` and `PATH-SERVICE`). 2222 opening up: `MGMT-DENY`.
`requirements/candidate.yml` adds one more, `STALE-CLEARED`: the change request is done when no stale advertisements
are left. It fails on today's network, which is why it only runs on the change.
</details>

## Take the baseline, one step at a time (10 min)

Four commands. Each does one thing, prints the call it makes, and leaves evidence for the next.

1. **Collect.** Forward's headless collector logs in to r1 to r4 over SSH, runs `show` commands and writes a snapshot ZIP.
   It also takes a **fingerprint** of all four routers' configs, so later steps can prove nothing changed.
   ```
   workshop baseline collect
   ```
2. **Upload** the ZIP to your Forward network (`snapshots.upload` in the Python SDK):
   ```
   workshop baseline upload
   ```
3. **Wait** while Forward builds its model: routes, ACLs and forwarding paths. About a minute.
   ```
   workshop baseline wait
   ```
4. **Check** every test against the model:
   ```
   workshop baseline check
   ```
   It first confirms the snapshot is yours and matches the fingerprint, then asks Forward each question and
   `src/workshop/evaluate.py` judges the answer against the YAML. Forward answers; `evaluate.py` decides.

Every line should say **PASS**. Start with the `baseline: PASS` line and **What this means** under it; the blocks below
are the proof, one per test. A **FAIL**? Most likely `workshop up` hadn't finished when you collected: run the four
steps again. Still failing: [If something goes wrong](stuck.md).

## Ask the model some questions (15 min)

None of this touches a router: it's all Forward's model, built from the ZIP you just collected. Do at least the first two.

```
workshop path                                     # client → service, TCP 8080: every hop, and why
workshop path --port 2222                         # routing would deliver it; r1's ACL denies it
workshop data routes --prefix 10.20.20.0/24       # the service's route, on every router
workshop nqe "/L3/BGP/Established BGP Peerings"   # one of Forward's 2,000 built-in queries
```

Every table ends with the SDK call or query behind it. Add `--json` to see Forward's raw answer. Want more:
`workshop data inventory`, `workshop data topology`, `workshop data interfaces --device r1`, `workshop data vulns`.

## See a change the Forward way (10 min, skip if you're behind)

Change the network, collect again, and let Forward tell you what's different.

1. `workshop path`: the service traffic goes r1 → r2 → r4.
2. Shut r2's link to r4: `workshop link down` (or the button on the Your lab page). It goes through NAPALM.
3. `workshop probe`: 8080 still works.
4. The four baseline steps again. Now `ROUTE-SERVICE` and `PATH-SERVICE` **FAIL**, and `APP-EXISTING` still **PASS**es.
5. What changed:
   ```
   workshop data diff --snapshot previous --against baseline   # every route that moved
   workshop path                                               # now r1 → r3 → r4
   ```
   It still works, just a different way. Whether "via r3" is acceptable is your call, and that's what the tests are for.
6. Undo it: `workshop link up`, then the four baseline steps again, all **PASS**. That's the baseline the rest of the
   workshop starts from.

## What you just proved

The network's good behavior is written down as tests a machine can run, and Forward holds a model of it. Every change from
here is judged against that.

**At work:** pick a service you care about and write down three things that must stay true after any change.

**Behind?** The one must-do is `workshop baseline check` all **PASS**. Skip "See a change", and run just `workshop path`.

**Next:** [2 · Build the pipeline](02-pipeline.md).

<details><summary>Finished early?</summary>

- Ask Forward AI about the snapshot: `workshop ask --prompt baseline-stale` (a minute or two). Check its answer on the router.
- Look at the ZIP: it's the whole input to Forward's model.
  ```
  Z=$(ls -t $WORKSHOP_STATE_DIR/$WORKSHOP_LAB_ID/snapshots/baseline_*.zip | head -1)
  unzip -l $Z | head -20
  unzip -p $Z 'r4,configuration.txt' | sed -n '/router bgp/,/^!/p'
  ```
- Run the collector and the upload by hand: `workshop baseline prepare`, then the commands it prints.
</details>

More: Forward's [path analysis](https://docs.fwd.app/latest/application/search/path-analysis/overview/) · the [NQE tutorial](https://docs.fwd.app/latest/application/nqe/nqe-tutorial/) · [Go deeper](go-deeper.md)
