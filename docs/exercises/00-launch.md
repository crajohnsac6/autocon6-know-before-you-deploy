# 0 · Launch your lab

**Goal:** a running lab, and `workshop doctor` saying **READY**. *About 25 minutes, most of it waiting for the lab.*

New here? Read [Start here](start-here.md) first: it explains what you're building and why.

**Why this matters.** Every later step compares against a starting point you can name and rebuild. The lab is yours
alone, so you can break it on purpose. You can't do that on a network that carries traffic.

## Steps

1. **Set up once.** Fork the repository, open a Codespace on your fork, import the cEOS image and run `workshop connect`.
   The [README](../../README.md#running-it-yourself) has each step. When the terminal at the bottom shows a prompt
   ending in `$`, setup is done.

2. **Check everything:**
   ```
   workshop doctor
   ```
   Every line should say **OK**, and the last one **READY**. A **FAIL** line says what to do. The common ones:
   - *No Forward lab here yet*: run `workshop connect`.
   - *router image*: the cEOS image isn't imported yet (README step 2).
   - *you can push to this repository*: this Codespace isn't on your own fork. Fork the repository and open a Codespace there.

3. **Build the lab:**
   ```
   workshop up
   ```
   3 to 10 minutes. Leave it running and read on. You'll see `Warning in ansible: Cannot determine Ansible version`:
   ignore it, nothing here uses Ansible. It's done when it prints `BGP established on all four routers`.

4. **Open the Your lab page.** It shows where you are and what to run next. If it isn't open beside the editor: the
   **Ports** tab at the bottom, port **8765**, the globe icon. `workshop status` prints its address.

5. **Look at a router.** When `workshop up` has finished:
   ```
   docker exec -it clab-autocon6-r1 Cli
   show ip bgp summary
   exit
   ```
   r1 should have two neighbors (r2 and r3), both **Established**.

## What `workshop up` did

netlab read `lab/topology.yml` (about 40 lines: the routers, the hosts, the links) and had containerlab start them. Then
it configured each router over SSH: interfaces, BGP, and two workshop pieces from `lab/*.j2` (r1's `CLIENT-IN` ACL, and
r4's stale advertisements). That's the starting point, and `lab/baseline/r4.eos` is a copy of it you can read.

From here on, netlab never touches a router again. Every change goes through NAPALM, so there's one way in, and Deploy
can check it.

<details><summary>Look at what netlab generated (optional)</summary>

```
sed -n 1,40p lab/clab.yml            # what containerlab runs: nodes, the image, the links
grep -B3 ansible_host lab/hosts.yml  # the management addresses NAPALM and the collector use
ls lab/node_files/r4                 # r4's configuration, in pieces
cd lab && netlab status && cd ..     # the lab's ten nodes and their state
```
Compare what is **on** r4 with what is **in Git**: they match.
```
docker exec clab-autocon6-r4 Cli -p 15 -c "show running-config section router bgp"
sed -n '/router bgp/,$p' lab/baseline/r4.eos
```
</details>

## What you just proved

You have a lab and a Forward network that only you can touch, and you can rebuild both in minutes (`workshop reset --to 1`).

**Behind?** The one thing that matters is `workshop up` running. The BGP check can wait.

**Next:** [1 · Take a baseline](01-baseline.md), as soon as `workshop up` finishes.

More: [every `workshop` command, in its pieces](commands.md) · [netlab](https://netlab.tools/) · [containerlab](https://containerlab.dev/)
