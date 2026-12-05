# 3 · A change that looks safe

**Goal:** watch the pipeline stop a change that is perfectly valid config, then find the line that caused it.
*About 40 minutes.*

**Why this matters.** This is the failure the whole workshop is about. The change is three lines on r4, valid EOS, and
it looks right in review. It also cuts the service off. The damage lands on r2, r3 and r1, two hops from the line you
changed. Lint passes it, and a reviewer reading r4's diff has no reason to stop it.

## Make the change (10 min)

All three of r4's `network` statements look alike. Retire all of them.

1. **Start from `main`:** click the branch name at the bottom-left, pick `main`, then click it again → **Create new
   branch…** → `retire-all`.
2. **Edit** `candidate/r4-bgp.eos` so it ends like this, then save:
   ```
   router bgp 65004
      address-family ipv4
         no network 10.20.20.0/24
         no network 10.20.30.0/24
         no network 10.20.40.0/24
   ```
3. **Commit** (`Retire r4's network statements`), **Publish Branch**, and **Create Pull Request** into `main`.

<details><summary>Or in the terminal</summary>

```
git switch main && git switch -c retire-all
# edit candidate/r4-bgp.eos
git commit -am "Retire r4's network statements" && git push -u origin HEAD && gh pr create --fill
```
</details>

## Watch it fail, before anything is deployed (5 min)

On the pull request:

- **lint: PASS.** Valid, in scope. If lint were your only stage, this would merge.
- **forward/predict: FAIL.** `APP-EXISTING`, `ROUTE-SERVICE` and `PATH-SERVICE` fail. The client can't reach the service.

Scroll down the pull request's **Conversation**: the check posted a **Change analysis**, the change package a reviewer
reads before approving. It has every requirement before and after, which router loses which route, every host in the lab
traced to the service before and after, and what Forward's own checks say.

Your routers weren't touched. `workshop probe` sends real packets: 8080 is still open.

## Find out why (15 min)

1. **Which routes disappear?** Run the predict steps on this branch, then the diff:
   ```
   workshop predict changeset
   workshop predict run
   workshop predict check
   workshop data diff
   ```
   Something like "3 routes removed on r1, r2, r3 for 10.20.20.0/24". The change is on r4. The damage is on three
   other routers.
2. **Follow the packet:** `workshop path --compare predicted`. The baseline goes r1 → r2 → r4; the prediction stops at
   r1, which has no route left.
3. **The question:** why does removing a `network` statement on r4 take a route away from r1? Which of the three
   statements carried the service, and how could you have known before writing the change?

<details><summary>Answer</summary>

`network 10.20.20.0/24` carried the service. It's the one statement with a connected route behind it (the subnet on
r4's service-facing interface), so it's the only one r4 actually advertised. Retire it and r4 stops telling r2 and r3
about the service, they stop telling r1, and r1 has no route left. You could have known from exercise 1: the NQE query
listed only `10.20.30.0/24` and `10.20.40.0/24` as stale, and `workshop data routes --prefix 10.20.20.0/24` showed r4
with it connected.
</details>

## What you just proved

A valid change that takes the service down was caught in a pull request, by a test someone wrote down, and you can point
at the line that caused it. Lint couldn't: it checks the file, not the network.

**At work:** think of the last change you approved because the diff looked fine. This is the question the diff can't answer.

**Behind?** Make the change, open the pull request, see it go red, read the answer above.

**Next:** [4 · Fix it](04-fix-it.md).

<details><summary>Finished early?</summary>

- **Why one query isn't enough.** `STALE-CLEARED` *passes* on this change: no stale advertisements are left, because no
  advertisements are left. If the hygiene query were your only test, this would have merged. The behavior tests caught it.
- **Predict them all.** `workshop matrix` predicts four ways of retiring r4's statements (about two minutes). Guess first
  which rows pass everything, then compare. Only one row is green: why isn't "retire everything" it?
- **Ask Forward AI:** the **forward/advice** check on the pull request is its review, if you added that job.
  `workshop ask --prompt predicted-why-broken` asks why. Asked with no context, it may blame the router where traffic
  drops rather than the change that caused it. The requirements decide; AI advises.
- How the requirements decide, exactly: [How it works](how-it-works.md).
</details>

More: Forward's [snapshot diffs](https://docs.fwd.app/latest/application/diffs/) · [a time the model was wrong](how-it-works.md#b-a-time-the-model-was-wrong) · [Go deeper](go-deeper.md)
