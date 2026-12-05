# 4 · Fix it, and let it through the gate

**Goal:** a corrected change with every check green, merged. *About 25 minutes.*

**Why this matters.** Catching the problem is half of it. The fix goes through the same gate, and nobody gets a way
around it: not you, not a deadline, not an AI draft.

## Correct the change (10 min)

On your `retire-all` branch (bottom-left), edit `candidate/r4-bgp.eos`: delete the `no network 10.20.20.0/24` line and
keep the two stale ones:
```
      no network 10.20.30.0/24
      no network 10.20.40.0/24
```
Save, commit (`Keep the live service advertisement`) and **Sync Changes**. Or: `git commit -am "Keep the live service advertisement" && git push`.

Both checks run again by themselves, on every push. When **forward/predict** is green, open its summary (**Details** →
**Summary**). All five rows should be **PASS**:

| Test | Means |
|---|---|
| `APP-EXISTING` | the client still reaches the service on 8080 |
| `MGMT-DENY` | 2222 is still blocked |
| `ROUTE-SERVICE` | r1 still has the service route, through r2 |
| `PATH-SERVICE` | traffic takes the same path |
| `STALE-CLEARED` | no stale advertisements are left |

## Approve (10 min)

**You are the approver.** Merging is the approval: read the summary, then merge. At work you'd also require a second
reviewer. Your ruleset only allows the merge once `lint` and `forward/predict` have passed.

1. In the **GitHub Pull Requests** panel, open the pull request. At the bottom: **Squash and Merge** → **Merge Pull
   Request**, then **Squash and Merge** again on the form. (On github.com: **Squash and merge** → **Confirm**.)
2. VS Code offers to delete the local branch: leave **Delete local branch** ticked and *Suspend Codespace* unticked (that
   would stop your lab). **OK** puts you back on `main`.
3. Pull the merge: the circular-arrows icon next to `main` at the bottom-left (or `git pull`).
4. If you still have the `retire-one` pull request from exercise 2, close it. Its check is red, so GitHub wouldn't
   merge it anyway.

Terminal: `gh pr merge N --squash` (N is the pull request's number), then `git switch main && git pull`.

## What you just proved

The only way into `main` is a green check, so approval is a person looking at evidence, not a hunch. That holds no matter
who wrote the change.

**Behind?** No red pull request of your own? From `main`: `git switch -c fix-it`, put the two stale lines in the
candidate, commit, push, `gh pr create --fill`, and merge when it's green.

**Next:** [5 · Deploy, collect, compare](05-deploy-verify.md).

<details><summary>Finished early?</summary>

- Run your `HTTPS-DENY` test from exercise 2 against the fix: the predict steps with `--requirements requirements/mine.yml`.
- `workshop agent`: on a scratch branch, put the broken change back and let Forward AI iterate to a passing change. It
  stops before approval. Compare its answer with yours.
</details>

More: Forward AI's [limits and scope](https://docs.fwd.app/latest/application/forward-ai/limits-and-scope/) · deploy a FAIL on purpose and back it out: [SQ12](side-quests.md#sq12--deploy-it-anyway-then-back-it-out) · [Go deeper](go-deeper.md)
