# Know Before You Deploy: exercises

About four hours, hands-on, at your own pace. **New here? Read [Start here](start-here.md) first** (5 minutes): the
problem, what Forward is and isn't, and what you'll build.

**Baseline → Propose → Predict → Approve → Deploy → Verify**

| Exercise | You're done when |
|---|---|
| [Start here](start-here.md) | you know what problem this solves, and what you keep without Forward |
| [0 · Launch your lab](00-launch.md) | `workshop doctor` says READY and BGP is up on all four routers |
| [1 · Take a baseline, and write down what must stay true](01-baseline.md) | `workshop baseline check` is all PASS |
| [2 · Build the pipeline](02-pipeline.md) | your fork runs `lint` and `forward/predict` on every pull request, and they're required |
| [3 · A change that looks safe](03-break-it.md) | lint passed, forward/predict failed, and you know which line did it |
| [4 · Fix it, and let it through the gate](04-fix-it.md) | a green check, pull request merged |
| [5 · Deploy, collect, compare](05-deploy-verify.md) | `workshop verify compare` says MATCH |
| [6 · Beyond the lab](06-beyond.md) | optional: what to check before you trust this at work |

**Behind?** The shortest way through is 0 → 1 → 2 (copy the finished pipeline) → 3 → 4 → 5. Each exercise ends with a
**Behind?** line.

Every exercise has the same shape: a goal, why it matters, numbered steps with what you should see, and **what you just
proved**. The **Finished early?** boxes are extras; you never need them to keep up.

## Two ways through

- **The Your lab page** (port 8765; `workshop status` prints its address): every step is a button with its command
  shown underneath. Commit and open pull requests from the editor's **Source Control** and **GitHub Pull Requests** panels.
- **The terminal:** every step by hand. Each command prints the library calls it makes (`→` lines); add
  `WORKSHOP_TRACE=http` to see the HTTP. Git from the CLI (each Git step has the commands folded away).

Switch whenever you like: both run the same commands.

## When you need more

- **Stuck?** [If something goes wrong](stuck.md).
- **What does a command do?** [Every command, in its pieces](commands.md).
- **How does it work, and where does it stop?** [How it works](how-it-works.md): what Predict models and what it
  doesn't, the five result words, what the gates protect and what they don't.
- **What does each step leave behind?** [Artifacts](artifacts.md).
- **Where does this fit?** [The NAF framework map](framework.md).
- **More to do?** [Side quests](side-quests.md). **Read further?** [Go deeper](go-deeper.md).
- **Forward AI** answers questions about your network's model: `workshop ask "which routers carry 10.20.20.0/24?"`
  (a minute or two). It's an adviser. Check what it says with `workshop path` or `workshop data`; the requirements decide.
