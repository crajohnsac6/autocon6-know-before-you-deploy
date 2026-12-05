# 2 · Build the pipeline

**Goal:** a pipeline on your fork that tests every pull request, and your first change through it. *About 50 minutes.*

**Why this matters.** Most teams already review changes in pull requests, and many have a lint stage. You'll build both,
then add the stage this workshop is about: one that asks what the network will do with the change. You write the
pipeline yourself, so you'll know exactly what it does and what it doesn't.

## Part 1 · First, the way it often goes (10 min, skip if you're behind)

Send a change the way many still go out: straight to the router, with nobody checking first.

1. **The question that starts it.** `workshop nqe nqe/stale_bgp_advertisements.nqe` lists r4's BGP `network` statements
   with no route behind them: `10.20.30.0/24` and `10.20.40.0/24`. They advertise nothing. **The change request**
   (`intent.md`) is to retire them, and it runs through every exercise from here.
2. **The change.** Add three lines under `address-family ipv4` in `candidate/r4-bgp.eos` (or tick all three prefixes on
   the Your lab page's **Propose** stage). Don't commit it:
   ```
         no network 10.20.20.0/24
         no network 10.20.30.0/24
         no network 10.20.40.0/24
   ```
3. **Deploy it, no questions asked:** `workshop deploy apply --without-predict --confirm HASH` (the hash is on the
   Propose stage, or in the refusal if you guess). It says **PREDICT OVERRIDDEN** and opens a change ticket, an issue on
   your fork (if your fork has Issues turned on: **Settings → General → Features**). Then `workshop deploy readback`.
4. **Find out:** `workshop probe`. 8080 is blocked: the service is down. Then the five verify steps
   (`workshop verify probe`, `collect`, `upload`, `wait`, `compare`) say **FAIL** and post Forward's verdict to the ticket.
   All true, and all after the users noticed.
5. **Back it out:** `workshop revert plan`, then `workshop revert apply --confirm HASH` with the hash it prints, then the
   four baseline steps. Empty the candidate: `git restore candidate/r4-bgp.eos`.

Every answer Forward gave was right, and every one came too late. The rest of the workshop asks the same questions
*before* the change.

## Part 2 · Build the pipeline (25 min)

The pipeline is one GitHub Actions file, `.github/workflows/forward-predict.yml`. It doesn't exist yet: you write it.
`pipeline/forward-predict.yml` is the finished version, if you want to compare.

1. **Turn on Actions.** GitHub keeps a fork's workflows off. On your fork on github.com: **Actions** tab → **I
   understand my workflows, go ahead and enable them**.

2. **Give the pipeline your lab's key.** If `workshop connect` said it saved the `FORWARD_LAB` secret, skip this.
   Otherwise: **Settings → Secrets and variables → Actions → New repository secret**, name `FORWARD_LAB`, and paste the
   whole of `.env` (open it in the editor, select all, copy). The pipeline reads its Forward settings from there.

3. **Stage 1: lint.** In the Explorer, create `.github/workflows/forward-predict.yml` and paste this in:
   ```yaml
   name: forward-predict

   on:
     pull_request:
       types: [opened, synchronize, reopened]

   permissions:
     contents: read
     pull-requests: write   # the change analysis is posted on the pull request (one comment, updated on each push)

   concurrency:
     group: forward-predict-${{ github.event.pull_request.number }}
     cancel-in-progress: true

   jobs:
     # Stage 1: the check most pipelines already have. It knows nothing about the network.
     lint:
       name: lint
       runs-on: ubuntu-latest
       timeout-minutes: 5
       permissions:
         contents: read   # lint only reads: no secrets, and no token that can write
       steps:
         - name: Check out the base branch (code comes from here)
           uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
           with:
             ref: ${{ github.event.pull_request.base.sha }}

         - name: Take only the candidate from the pull request
           env:
             HEAD_SHA: ${{ github.event.pull_request.head.sha }}
           run: |
             git fetch --no-tags origin "$HEAD_SHA"
             git show "$HEAD_SHA:candidate/r4-bgp.eos" > candidate/r4-bgp.eos

         - name: Set up Python
           uses: astral-sh/setup-uv@c18668ad3cf93ea998bef934396af7bb5c839dc7 # v10.2.0

         - name: Install the workshop tools
           run: uv sync --frozen --no-dev

         - name: Lint the change (valid, and in scope)
           run: uv run --frozen workshop lint
   ```
   What it says:
   - `on: pull_request`: run on every pull request, and on every push to one.
   - It checks out **`main`** and takes only `candidate/r4-bgp.eos` from the pull request. The code that does the
     checking always comes from `main`. More on why in step 5.
   - `workshop lint`: the file parses, and every line is a `no network` for r4. That's what most pipelines check.

4. **Commit it to `main`.** In **Source Control**: message `Add the pipeline: lint`, **Commit**, then **Sync Changes**.
   Yes, straight to `main`: nothing protects it yet. Step 7 fixes that.

5. **Stage 2: Forward Predict.** Paste this at the end of the same file, under the lint job:
   ```yaml
     # Stage 2: the test stage this workshop is about. What will the network do with this change?
     predict:
       name: forward/predict
       if: github.event.pull_request.head.repo.full_name == github.repository
       runs-on: ubuntu-latest
       timeout-minutes: 15
       env:
         BASE_SHA: ${{ github.event.pull_request.base.sha }}
         HEAD_SHA: ${{ github.event.pull_request.head.sha }}
         PR_NUMBER: ${{ github.event.pull_request.number }}
         FORWARD_LAB: ${{ secrets.FORWARD_LAB }}   # your lab's .env from workshop connect, as one Actions secret
         WORKSHOP_STATE_DIR: ${{ runner.temp }}/workshop-state
       steps:
         - name: Check out the base branch (code and requirements come from here)
           uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
           with:
             ref: ${{ github.event.pull_request.base.sha }}
             fetch-depth: 0

         - name: Take only the candidate from the pull request
           run: |
             git fetch --no-tags origin "$HEAD_SHA"
             # Three dots: what this pull request changed since it branched (the merge base), not whatever has reached main since.
             outside=$(git diff --name-only "$BASE_SHA...$HEAD_SHA" | grep -v '^candidate/' || true)
             if [ -n "$outside" ]; then
               echo "::error::This pull request changes files outside candidate/: $(echo $outside)"
               { echo "## Forward Predict: ⚠️ ERROR"; echo; echo "Only files under \`candidate/\` may change in a pull request. Also changed:"; echo; echo "$outside" | sed 's/^/- /'; } >> "$GITHUB_STEP_SUMMARY"
               exit 2
             fi
             git show "$HEAD_SHA:candidate/r4-bgp.eos" > candidate/r4-bgp.eos

         - name: Set up Python
           uses: astral-sh/setup-uv@c18668ad3cf93ea998bef934396af7bb5c839dc7 # v10.2.0

         - name: Install the workshop tools
           run: uv sync --frozen --no-dev

         # The same three steps you run one at a time in your Codespace. A step that stops writes the evidence saying why.
         - name: "1. Change set: check the baseline, put the candidate's lines in a Forward change set"
           run: uv run --frozen workshop predict changeset --pr "$PR_NUMBER" --head-sha "$HEAD_SHA" --base-sha "$BASE_SHA" --out evidence

         - name: "2. Predict: Forward builds the network that would result"
           run: uv run --frozen workshop predict run --pr "$PR_NUMBER" --head-sha "$HEAD_SHA" --base-sha "$BASE_SHA" --out evidence

         - name: "3. Check: the requirements on the predicted network, and the evidence"
           env:
             GITHUB_TOKEN: ${{ github.token }}
           run: uv run --frozen workshop predict check --pr "$PR_NUMBER" --head-sha "$HEAD_SHA" --base-sha "$BASE_SHA" --out evidence

         - name: Keep the evidence (workshop deploy reads it)
           if: always()
           uses: actions/upload-artifact@043fb46d1a93c77aae656e7c1c64a875d1fc6a0a # v7.0.1
           with:
             name: forward-predict-evidence
             path: evidence/
             if-no-files-found: ignore
             retention-days: 14
   ```
   What it adds:
   - **The trust boundary.** The job runs `main`'s code against `main`'s requirements, and fails any pull request that
     changes a file outside `candidate/`. If the test came from the pull request, a change could delete the test that
     would catch it.
   - **The three predict steps**, each its own job step: a change set in Forward holding the candidate's lines; Predict
     builds the network that would result; the requirements are checked on that network. They're the same three
     commands you can run in the Codespace (Part 4).
   - **The evidence** (`evidence/evidence.json`) is kept with the run. Deploy refuses to send anything without it.
   - `FORWARD_LAB` is your secret from step 2. Only this job sees it: lint never gets a secret.

   Commit (`Add the pipeline: Forward Predict`) and **Sync Changes**.

6. **Check it.** `diff .github/workflows/forward-predict.yml pipeline/forward-predict.yml` should show only the
   finished file's opening comments, blank lines, and its optional third job, `forward/advice` (Forward AI's review; copy it in too
   if you like). Stuck? `cp pipeline/forward-predict.yml .github/workflows/`, then commit and sync.

7. **Make it a gate.** On github.com: **Settings → Rules → Rulesets → New ruleset → New branch ruleset**. Name it
   `main`, set **Enforcement status** to **Active**, **Add target → Include default branch**, then tick **Require a
   pull request before merging** and **Require status checks to pass**, adding `lint` and `forward/predict`. **Create**.
   Now nothing reaches `main` without both passing, including you.

## Part 3 · Your first change through it (15 min)

Retire **one** stale advertisement.

1. **New branch:** click `main` at the bottom-left of the window → **Create new branch…** → `retire-one`.
2. **Edit** `candidate/r4-bgp.eos`: one line under `address-family ipv4`, then save:
   ```
         no network 10.20.30.0/24
   ```
3. **Commit** in Source Control (`Retire 10.20.30.0/24 on r4`), then **Publish Branch**.
4. **Pull request:** in the **GitHub Pull Requests** panel, **Create Pull Request** from `retire-one` into `main`.

<details><summary>Or in the terminal</summary>

```
git switch -c retire-one
git commit -am "Retire 10.20.30.0/24 on r4"
git push -u origin HEAD
gh pr create --fill
```
</details>

Open the pull request on github.com and watch the checks (a minute or two; if none start, check step 1):

- **lint: PASS.** The file is fine.
- **forward/predict: FAIL.** Click **Details** → **Summary**. `STALE-CLEARED` fails and every behavior test
  (`APP-EXISTING`, `MGMT-DENY`, `ROUTE-SERVICE`, `PATH-SERVICE`) passes. One stale advertisement is still there, so the
  change request isn't done. A red check here means "not done", not "broken". The gate doesn't care which: only PASS
  merges.

Leave this pull request open.

## Part 4 · Predict it yourself (10 min, optional)

The check is three steps. Run the same three here, on your branch:
```
workshop predict changeset   # a Forward change set on your baseline, holding r4's lines
workshop predict run         # Forward builds the predicted network
workshop predict check       # the requirements on it; writes evidence/evidence.json
```
Same answer as the pull request. Then look at the predicted network the way you looked at the baseline:
`workshop path --compare predicted` and `workshop data diff`.

## What you just proved

You built a pipeline that judges a change before anything reaches a router: one stage that checks the file, one that
checks the network. Its code and tests come from `main`, so a change to the candidate can't weaken them. One gap to know about: GitHub
runs a pull request's own copy of the workflow file, so a pull request that edits `.github/workflows/` can change the
check itself. At work, make `.github/` need a named reviewer (a `CODEOWNERS` file plus **Require review from Code
Owners** in the ruleset).

**Behind?** Do Part 2 (or just step 6's `cp`, then step 7), skip the rest, and go to exercise 3.

**Next:** [3 · A change that looks safe](03-break-it.md).

<details><summary>Finished early?</summary>

- **Write your own test.** r1's ACL blocks HTTPS (8443) too, but nothing says it must stay blocked. Copy
  `requirements/candidate.yml` to `requirements/mine.yml`, add one, and run the predict steps with
  `--requirements requirements/mine.yml` (on `changeset` and `check`):
  ```yaml
    - id: HTTPS-DENY
      kind: flow
      port: 8443
      expect: deny
      deny_at: r1
      title: HTTPS stays blocked at r1
      why: Only the application port may cross r1.
  ```
- **Try to cheat the gate.** On a scratch branch, change the candidate *and* delete `APP-EXISTING` from
  `requirements/candidate.yml`, then open a pull request. `forward/predict` ends in ERROR before Forward is asked
  anything. Close it when you're done.
- **The code behind the check:** `src/workshop/predict.py` (the gate, step by step), `forward.py` (the SDK calls),
  `evaluate.py` (the judge: Forward answers, this decides), `evidence.py` (what deploy trusts). `examples/predict_by_hand.py`
  is the same thing as bare SDK calls, and `examples/gitlab-ci.yml` is this pipeline for GitLab.
</details>

More: GitHub's [status checks](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/collaborating-on-repositories-with-code-quality-features/about-status-checks) and [rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets) · Forward's [Predict overview](https://docs.fwd.app/latest/application/predict/overview/) · [Go deeper](go-deeper.md)
