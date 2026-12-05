# Start here

Ten minutes of reading before you touch anything: what problem this solves, what the pieces are, and what you'll build.

## The problem

Most network changes get two checks before they go out. A syntax check says the config is legal. A person reads the
diff for the one device being changed. Neither of them can tell you what the **network** will do once that change is
live.

The change in this workshop shows why. r4 has three BGP `network` statements that look the same. Two of them are stale:
they advertise nothing. One of them is how every other router learns where the service lives. Remove all three and the
config is still valid, the diff is three tidy lines on one router, and the service is down. The damage shows up two
routers away, on r1, where the client's traffic comes in. You find out from the users.

What you'll build is a test stage that asks "what will the network do?" in the pull request, before anything reaches a
router.

## What you'll build

A change pipeline, one step at a time. Each step hands the next one a piece of evidence.

| Step | What happens | What does it |
|---|---|---|
| **Baseline** | Record how the network behaves now, and check it against tests you wrote down | Forward's collector, Forward's model, `requirements/*.yml` |
| **Propose** | Write the change in a file, on a branch | Git |
| **Predict** | Build the network that *would* result, and run the same tests on it | Forward Predict, in a GitHub Actions check |
| **Approve** | A person merges the pull request, and only a passing check can merge | GitHub (a ruleset on `main`) |
| **Deploy** | Send exactly the lines that were tested | NAPALM (an EOS configuration session) |
| **Verify** | Collect the real network again and run the same tests | Forward's collector and model again |

The point isn't any one tool. It's that every step checks the one before it: Deploy refuses anything Predict didn't
pass, and Verify checks Predict's promise against the real network.

## The pieces

```mermaid
flowchart LR
  subgraph cs["Your Codespace"]
    lab["The lab: 4 cEOS routers + 6 Linux hosts<br/>(netlab, containerlab)"]
    cli["workshop command<br/>(Python, prints every call)"]
    col["Forward headless collector"]
  end
  subgraph gh["GitHub: your fork"]
    pr["Pull request<br/>candidate/r4-bgp.eos"]
    ci["Actions check:<br/>forward/predict"]
  end
  subgraph fwd["Forward (fwd.app): your own network"]
    model["Model of your lab<br/>(snapshots)"]
    pred["Predict:<br/>the network after the change"]
  end
  col -- "SSH: configs, routes, BGP" --> lab
  col -- "snapshot ZIP" --> model
  pr --> ci
  ci -- "change set" --> pred
  model --> pred
  ci -- "PASS / FAIL on the PR" --> pr
  cli -- "deploy (NAPALM): only after a green merged PR" --> lab
```

- **The lab** runs inside your Codespace: four Arista cEOS routers in a diamond (r1 to r4, one AS each, eBGP between them),
  a client behind r1, the service behind r4, and four more hosts. netlab builds it from `lab/topology.yml`.
- **`workshop`** is the command you run. Every step is a few calls to netlab, NAPALM, the Forward collector, the Forward
  Python SDK and Git, and it prints each call as it makes it. Nothing is hidden: `src/workshop/` is the code.
- **GitHub** holds the change. The pull request is where it's tested and approved.
- **Forward** holds a model of your lab, on a network that only your key can see.

## What Forward is, and what it isn't

This workshop was written at Forward Networks, and the Predict stage uses Forward. Here's what it does, without the pitch.

Forward reads the state of each device over SSH (configs, routing tables, ARP, LLDP and so on) and builds a model of the
whole network from it. You can then ask the model questions without touching a device: where does this packet go, what
does r1 know about this prefix, which interfaces are down. **Predict** takes proposed config lines, applies them to the
model, and gives you a new model of the network that *would* result. You ask that one the same questions.

What it doesn't do: it doesn't send traffic, it doesn't model timing or convergence, and the model can be wrong
([we hit one case](how-it-works.md#b-a-time-the-model-was-wrong)). That's why the loop doesn't stop at Predict: Verify
checks the real network afterwards.

## What you keep without Forward

Most of this pipeline isn't Forward-specific:

- **Tests in Git** (`requirements/*.yml`): what must stay reachable, what must stay blocked, which path traffic takes.
  Written down, reviewed, versioned.
- **The trust boundary**: the check takes its code and tests from `main`, never from the pull request, so a change to
  the candidate can't weaken its own test. (A pull request that edits the pipeline file itself does run its own copy:
  at work, require a reviewer for `.github/` with CODEOWNERS.)
- **A required check on `main`**: GitHub won't merge a red pull request.
- **Deploy exactly what was tested**: the change is hashed, approval is bound to that hash, and NAPALM sends those bytes
  in a configuration session that commits all or nothing.
- **Drift and verify**: refuse to deploy if a router changed since the baseline, and check the real network afterwards.

The Predict stage is the one piece you'd swap. Anything that can answer the questions in `requirements/` before the
change goes live fits the same slot.

## Before you start

- **Setup** takes 20 to 30 minutes the first time, most of it the lab building. You need a GitHub account (a Codespace
  with 4 cores) and Arista's cEOS-lab image, which Arista lets you download free with an account but we can't
  redistribute. The [README](../../README.md#running-it-yourself) has the steps.
- **Time:** about four hours end to end. The shortest path is 0 → 1 → 2 (copy the finished pipeline instead of building it) → 3 → 4 → 5.
- **Background:** you should be comfortable reading router config and BGP basics. You don't need to know CI, Git or
  Python: every step says what to click or type, and what it's for.

## Words you'll see

| Word | Means |
|---|---|
| **snapshot** | One collection of the network, as Forward holds it. The *baseline* is the snapshot you trust as "before". |
| **change set** | Config lines you hand Forward to apply to a snapshot. Predict turns it into a *predicted snapshot*. |
| **requirement** | One test in `requirements/*.yml`, e.g. "the client reaches the service on TCP 8080". Each gives PASS or FAIL. |
| **NQE** | Forward's query language over the model: devices, routes and config lines as data. |
| **evidence** | `evidence/evidence.json`: what was predicted, against which baseline, with which verdict. Deploy refuses without it. |
| **candidate** | `candidate/r4-bgp.eos`: the change, as config lines for r4. |

Next: [0 · Launch your lab](00-launch.md).
