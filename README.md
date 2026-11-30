<p align="center"><img src="assets/banner.svg" alt="Git: The Three-Way Collision" width="100%"></p>

| | |
|-|-|
| **Time** | 60 min |
| **Cost** | free |
| **You need** | Git in your Ubuntu environment |

## How this lab works

1. **Fork** this repository to your own GitHub account (button at the top right).
2. Clone **your fork** in your Ubuntu environment (WSL on Windows, your OrbStack machine on Mac).
3. Read the lab below (the same text is in [`LAB.md`](LAB.md)) and follow the mission.
4. Answer the questions in [`SUBMISSION.md`](SUBMISSION.md). Where a question asks for output, paste it in a code block. No screenshots needed.
5. Commit and push. Open the **Actions** tab of your fork (click *I understand my workflows, go ahead and enable them* the first time). The **Lab check** shows what is still missing.
6. When the check is green, **submit the URL of your fork** in the course platform.

> [!NOTE]
> The check only looks at your answers and any files the lab asks you to commit. Your instructor reads your work and may ask you to explain any line.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## 🎬 The situation

<p align="center"><img src="assets/gifs/situation.gif?v=57c236a3" width="300" alt="A file with conflict markers from two branches, then the hand-merged result that keeps both changes"></p>

```text
clippy-core  /  pull requests                                  release freeze in 60 minutes

#341  Custom aliases for short links     Priya   approved   "needs rebase"
#343  Rate limiting per client IP        Tomas   approved   "needs rebase"
#344  Run the container as non-root     Maya    approved   "needs rebase"

merge queue: empty        reviewers online: you
```

Three pull requests, three approvals, and every one of them touched `config.yaml`. Each author wrote "needs rebase" under their own PR, and each is waiting for somebody else to merge first, because everybody remembers last month. You are the maintainer on duty, so you are the one who merges.

The rules of the queue: nobody's work may disappear, and `main` must still build. A pull request that merges without a conflict is not necessarily correct, and one that conflicts is not necessarily wrong. Your job is to **review the result**, not to make the red text go away.

> [!IMPORTANT]
> **Your mission**
> - Read each branch to understand what its author wanted
> - Merge all three into `main` and resolve every conflict **on purpose**
> - Make sure the merged result is correct, not merely conflict-free

**Time:** 60 min | **Cost:** free | **You need:** Git in your Ubuntu environment

> [!NOTE]
> **First merge conflict?** Good: by the end of this lab they will not scare you. Every merge below shows what Git prints and what the conflicted file looks like. Your job is to decide what the file should say.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Before you start: what a conflict is

Two branches changed **the same lines** of a file in different ways. Git cannot know which version you want, so it stops, writes **both** versions into the file between markers, and waits for you:

```text
<<<<<<< HEAD
what the branch you are ON has (here: main)
=======
what the branch you are MERGING IN has
>>>>>>> feature/something
```

To resolve it: open the file, write what it should really say (often a combination of both sides), **delete the three marker lines**, save. Then `git add FILE` tells Git "this one is resolved", and `git commit --no-edit` finishes the merge with Git's default message.

Two safety nets:

- `git status` always tells you which files are still in conflict (`UU` in the short form, "both modified" in the long one).
- `git merge --abort` throws away a half-finished merge and puts everything back as it was before.

> [!TIP]
> Every `git merge` and `git commit` below has `--no-edit`: without it Git opens a text editor for the message. If you ever land in a full-screen editor with `~` on the left (vim), press `Esc`, type `:wq` and press `Enter`.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 0 - Open the queue

Fork this repository, clone your fork, go into its folder and run the setup:

```bash
cd devops-lab-git-merge-conflicts
./setup.sh
```

It ends by listing the branches:

```text
Ready: /home/you/devops-lab-git-merge-conflicts/sandbox/clippy
  feature/aliases
  feature/container
  feature/ratelimit
* main
```

Three teammates each opened a pull request: Priya's `feature/aliases`, Tomas's `feature/ratelimit` and Maya's `feature/container`. Go into the repository; **work there for the rest of the lab**:

```bash
cd sandbox/clippy
```

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 1 - Recon: read the three pull requests

<p align="center"><img src="assets/gifs/recon.gif?v=daf9e6ad" width="640" alt="Terminal recording: three feature branches and a diff of one against main"></p>

For each branch, see its commits and what it changed (`main..BRANCH` = "commits on BRANCH that main does not have"; `--stat` = only the file names and counts):

```bash
git log --oneline main..feature/aliases
git diff main...feature/aliases --stat
git diff main...feature/aliases
```

and the same for `feature/ratelimit` and `feature/container`. In the full diff, lines starting with `-` were removed and lines starting with `+` were added. Note which **files and lines** each branch changes. Draw a small table:

| File | aliases (Priya) | ratelimit (Tomas) | container (Maya) |
|------|-----------------|-------------------|------------------|
| `config.yaml` | | | |
| `requirements.txt` | | | |
| `app.py` | | | |
| `Dockerfile` | | | |

> [!NOTE]
> **Predict** Before merging anything: which files do you expect to conflict, and between which branches? Which will **not** conflict even though two branches changed them?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 2 - Merge them, one at a time

### Merge 1: aliases

```bash
git merge --no-edit feature/aliases
```

```text
Updating e2d29a3..8432190
Fast-forward
```

No conflict: `main` had not moved, so Git just moved `main` forward to Priya's commit ("fast-forward").

### Merge 2: ratelimit

```bash
git merge --no-edit feature/ratelimit
```

```text
Auto-merging app.py
CONFLICT (content): Merge conflict in app.py
Auto-merging config.yaml
CONFLICT (content): Merge conflict in config.yaml
Auto-merging requirements.txt
CONFLICT (content): Merge conflict in requirements.txt
Automatic merge failed; fix conflicts and then commit the result.
```

Three conflicts. `git status --short` shows them as `UU`. (The `Dockerfile` change merged by itself: only Tomas touched it so far.)

> [!WARNING]
> **Break it** Before you resolve, try the tempting shortcut on one file: `git checkout --theirs config.yaml`, then `cat config.yaml`. Which feature just disappeared? Undo the whole merge with `git merge --abort`, check with `git status` that you are back to a clean `main`, and run the merge command again.

Now resolve each file. Open it in your editor.

**`requirements.txt`** looks like this:

```text
fastapi==0.115.5
uvicorn==0.32.1
<<<<<<< HEAD
pydantic==2.10.3
=======
slowapi==0.1.9
>>>>>>> feature/ratelimit
```

Both sides added a line at the end. Both packages are needed: keep both lines, each once, and delete the markers.

**`config.yaml`** has a bigger block:

```text
limits:
  max_url_length: 2048
<<<<<<< HEAD
  max_alias_length: 32
features:
  qr: false
  aliases: true
=======
  rate_per_minute: 60
features:
  qr: false
  ratelimit: true
>>>>>>> feature/ratelimit
```

The final file must have **both** limits under `limits:` and **both** flags under `features:`, each key once. Keep the indentation (two spaces): in YAML, the spaces decide what belongs to what.

**`app.py`**: both branches added a different parameter to the same function, `alias=None` and `ip=None`. The final signature must accept both: `def shorten(url, alias=None, ip=None):`.

When all three files are clean, check that no marker is left, then mark them resolved and finish the merge:

```bash
git grep -n '<<<<<<<'
git add config.yaml requirements.txt app.py
git commit --no-edit
```

`git grep` prints nothing when no marker is left. The commit prints `[main ...] Merge branch 'feature/ratelimit'`.

### Merge 3: container

```bash
git merge --no-edit feature/container
```

This time only the `Dockerfile` conflicts (`config.yaml` merged by itself: Maya changed the port, a line nobody else touched). The conflict:

```text
<<<<<<< HEAD
RUN pip install --no-cache-dir -r requirements.txt
=======
RUN pip install -r requirements.txt && adduser --system clippy
USER clippy
>>>>>>> feature/container
```

Tomas added `--no-cache-dir`; Maya added a non-root user. Combine them into **one** `RUN` line that has both, followed by `USER clippy`. Then `git grep`, `git add Dockerfile` and `git commit --no-edit` as before.

> [!NOTE]
> **Think** Some conflicts are *textual* (the same line) and some are *semantic* (Git merges cleanly and the result is still wrong, for example two branches both add a `pip install` line). Which did you meet here?

> [!TIP]
> **Stuck?**
>
> | You see | It means | Do this |
> |---------|----------|---------|
> | `error: Committing is not possible because you have unmerged files.` | a file is still not `git add`ed | `git status`, then `git add` the files marked `UU` |
> | `fatal: You have not concluded your merge (MERGE_HEAD exists).` | you started a new merge before finishing the last | finish it (`git add` + `git commit --no-edit`) or `git merge --abort` |
> | a mess you cannot follow any more | | `git merge --abort` and start that merge again; nothing is lost |
> | you want to start the whole lab over | | `cd ../..` and `./setup.sh` |

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 3 - Review the merged result like a reviewer

A clean merge is not a correct merge. Before you approve your own merge, read the final files as if somebody else had written them:

```bash
cat config.yaml Dockerfile requirements.txt app.py
python3 -m py_compile app.py
```

`py_compile` prints nothing when the Python file is valid. Read the final `Dockerfile` as if you were about to build it. Does the order of lines make sense (user created before it is used)? Does the port in `config.yaml` match the port in the Dockerfile?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 4 - Prove it

<p align="center"><img src="assets/gifs/verify.gif?v=36552b08" width="640" alt="Terminal recording: verify.sh ending with ALL CHECKS PASSED 19 of 19"></p>

Go back to the lab folder and run the checker:

```bash
cd ../..
./verify.sh
```

It checks that all three branches are merged, that no markers remain and that **every author's change survived**. Each line starts with `PASS` or `FAIL` and names the author whose change it checks, for example `FAIL  config.yaml: rate limit per minute (Tomas)`. Fix what is red inside `sandbox/clippy` (edit, `git add`, `git commit -m "..."`) and run it again until it ends with **ALL CHECKS PASSED (19/19)**.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Level up (optional)

- **Order matters.** Run `./setup.sh` again and merge in the opposite order. Which conflicts changed?
- **rerere.** Enable `git config rerere.enabled true`, resolve a conflict, abort, and redo the merge. What did Git remember?
- **Visual tools.** Run `git mergetool` or open the conflicted file in VS Code's merge editor. Compare it with editing markers by hand.

<!-- teardown:start (generated by labs.py, do not edit) -->
## Tear down (mandatory)

<p align="center"><img src="assets/gifs/teardown.gif?v=abcb5ed4" width="640" alt="Terminal recording: teardown.sh then verify-teardown.sh ending with TEARDOWN VERIFIED 1 of 1"></p>

Resources left behind cost money, keep doors open and pollute the next lab. Removing what you created is part of the job, so it is part of the submission: **you must prove it is gone**.

Do this **last**, after you have pasted your `verify` output into `SUBMISSION.md` (once you tear down, the lab can no longer be verified).

1. Run `./teardown.sh`. It deletes the `sandbox/` repository.

Then run the proof:

```bash
./verify-teardown.sh
```

It prints a list of checks and must end with **TEARDOWN VERIFIED**. If it reports leftovers, remove them and run it again. Paste the full output in your submission.
<!-- teardown:end -->

<!-- submission:start (generated by labs.py, do not edit) -->
## 📬 Submission

Answer the questions in `SUBMISSION.md` in **your fork** (paste output in code blocks where asked), push, then submit the **URL of your fork**.

**Questions to answer**

1. Pick one conflict. Paste the conflict markers as Git left them, then the resolved lines, and explain what each side was trying to do.
2. Why is `git checkout --ours file` (or `--theirs`) usually the wrong way to resolve a conflict in `config.yaml`? Which of the three conflicts would it have silently broken?
3. What does `git merge --abort` do, and when did you use it (or when would you)?
4. Would you see the same conflicts if you merged the three branches in another order? (Try it: `./setup.sh`, then merge `feature/container` first.) What could the team do to see fewer conflicts?
5. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.
6. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.
<!-- submission:end -->
