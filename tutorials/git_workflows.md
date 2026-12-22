# Git workflows

Five people work on the same repo. Each one has a branch. Someone wants to see their change running on a real server before growers get it. Someone else needs to fix a bug in production right now.

Without rules, this becomes a mess. A **git workflow** is the rules: which branches exist, what gets merged into what, and which branch is deployed where.

## Gitflow

The most famous workflow is **Gitflow**. You'll see it in many companies, so it's worth knowing.

In Gitflow, two branches live forever:

- **`main`** has only code that was released to customers. Every commit on it gets a version tag, like `v1.1`.
- **`develop`** is where the next version is built. All new features go here first.

And three kinds of branches live for a few days, and are then deleted:

- **`feature/...`**: you build one feature. It starts from `develop` and goes back into `develop`.
- **`release/...`**: when `develop` has enough features for a new version, you open a release branch from it. On this branch the team only tests and fixes bugs, no new features. When it's ready, it goes into `main` (that's the release), and also back into `develop`, so the bug fixes aren't lost.
- **`hotfix/...`**: a bug in production that can't wait for the next version. It starts from `main`, and goes back into `main` **and** into `develop`.

```text
main         ●──────────────────────────────●──────────●───
             v1.0                          / v1.1 \    / v1.1.1
                                          /        ●──●  hotfix/1.1.1
                                         /
release/1.1                     ●───●───●
                               /
develop      ●───●───────●────●────────────────────────────
                  \     /
feature/x          ●───●
```

(To keep the drawing simple, it doesn't show the release and the hotfix also going back into `develop`.)

Why does a hotfix go into `develop` too? Because `develop` is where the next version comes from. If the fix is only in `main`, the next release won't have it, and the bug is back in production.

Gitflow is a good fit when you ship **versions**: a mobile app, or software a customer installs on their own servers. You release v1.1, you fix bugs in it, and at the same time you build v1.2.

For a web service like AgroPilot, which we deploy many times a day, it's too heavy:

- Every release and every hotfix is merged twice. Forget the second merge, and a fix disappears in the next version.
- A feature waits in `develop` until the next release. Many features go out together, and if something breaks, it's hard to know which one did it.
- More branches means more merges, and more conflicts.

**We won't use Gitflow in this course.** We use a simpler workflow, with one main rule: **`main` is production**. What's on `main` is what growers use.

## Our workflow

First, two words:

- **Environment**: a place where the app runs. **PROD** (production) is the real one that growers use. **DEV** is a copy that only the team uses, to try things out. If DEV breaks, nobody outside the team cares.
- **CI / CD**: from the [CI](github_actions_intro.md) and [CD](github_actions_cd.md) tutorials. CI runs the tests automatically. CD deploys automatically.

We have three kinds of branches:

| Branch | What it is | Lives | When it changes, GitHub Actions... |
| --- | --- | --- | --- |
| `main` | Production. You change it only through a PR. | forever | runs the tests, then deploys to **PROD** |
| `feat/...` | Your work on one feature or fix. Starts from the latest `main`. | days | runs the tests on the PR |
| `dev` | Where you try your branch on a real server. | forever | deploys to **DEV**, **without tests** |

```text
                         merge          merge again
dev          ──●───────────●──────────────●──────────►  deploy to DEV (no tests)
                           ↑              ↑
feat/plot-area       ●─────●──────●───────●
                    /                      \
main         ──●───●────────────────────────●────────►  tests, then deploy to PROD
                                     PR: tests + review
```

`dev` looks like Gitflow's `develop`, but it's not. Nothing goes from `dev` to production. Your feature goes to production **from its own branch**, through a PR into `main`. `dev` is only for trying things.

### Step 1 - Start a branch from the latest `main`

```bash
git checkout main
git pull
git checkout -b feat/plot-area
```

Work, commit, and push the branch:

```bash
git push -u origin feat/plot-area
```

### Step 2 - Try it on DEV

Some things you can't check on your laptop: the real database, the real network, another service calling yours. That's what DEV is for.

To deploy your branch to DEV, merge it into `dev` and push:

```bash
git checkout dev
git pull                     # get what your teammates merged into dev
git merge feat/plot-area     # bring your commits into dev. May have a conflict, see below
git push                     # GitHub Actions deploys dev to the DEV server
git checkout feat/plot-area  # go back to your branch
```

The workflow that deploys to DEV is almost the same as the PROD deploy from the [CD tutorial](github_actions_cd.md). Two differences:

- It runs on a push to `dev`, not to `main`:

    ```yaml
    on:
      push:
        branches: [dev]
    ```

- There are no tests before the deploy. That's on purpose: you want to see your change on DEV fast. If it breaks DEV for a while, that's OK.

### Step 3 - Found a bug? Fix it on your branch

Fix it on `feat/plot-area`, commit, and do Step 2 again. Don't fix it on `dev`.

### Step 4 - PR into `main`

When it works on DEV, open a PR from `feat/plot-area` into `main`. The tests run, a teammate reviews, you merge, and `main` is deployed to PROD. Delete the branch.

### The rules for `dev`

1. **Don't commit on `dev`.** Only merge into it. Otherwise your fix is on DEV, but not in your branch, so it never reaches production.
2. **Don't merge `dev` into anything.** Not into your branch, and not into `main`. `dev` has your teammates' work, some of it not ready. If you merge `dev` into your branch, their unfinished code comes along into your PR, and from there into production.
3. **`dev` can be thrown away.** After a while it collects old experiments. Then the team agrees to make it a copy of `main` again:

    ```bash
    git checkout dev
    git fetch origin
    git reset --hard origin/main    # dev now points to the same commit as main
    git push --force origin dev     # replace dev on GitHub too
    ```

    `--force` overwrites the branch on GitHub and deletes its history. Never do this on `main` or on someone else's branch. On `dev` it's fine, because nothing there is the only copy: every change on `dev` also lives in someone's feature branch. After the reset, whoever still needs their branch on DEV merges it again.

Everyone merges into `dev`. If your branch and a teammate's branch changed the same line, git doesn't know which version to keep. That's a **conflict**, and on `dev` you'll meet them often. To handle one, you first need to understand what `git merge` does.

## How `git merge` works

> [!TIP]
> There's a short visual deck for this section: [Git merge, step by step](../slides/git_merge.html). Use the arrow keys.

`git merge feat/x` means: *bring the commits of `feat/x` into the branch I'm on now*.

Two names you'll see a lot:

- **Ours**: the branch you're on. Git also calls it `HEAD`.
- **Theirs**: the branch you bring in. VS Code calls it **incoming**.

Git looks back in the history of both branches and finds the last commit they share. That's the **merge base**: the point where the branches split. Then there are two cases.

### Case 1: fast-forward

You're on `main`, and nobody committed on `main` since `feat/a` split from it. So `feat/a` is just `main` plus a few more commits. There's nothing to combine. Git moves the name `main` forward to the last commit of `feat/a`, and that's it. No new commit.

```text
Before:                       After  git checkout main && git merge feat/a

     main                                       main
      ↓                                          ↓
A─────B                       A─────B─────C─────D
       \                                         ↑
        C─────D                                feat/a
              ↑
            feat/a
```

```console
$ git merge feat/a
Updating d2e40f6..fd707a8
Fast-forward
 config.py | 1 +
 1 file changed, 1 insertion(+)
```

The history stays one straight line.

### Case 2: three-way merge

This time someone committed on `main` too (commit `E`). Both branches moved, so git can't just move a name. It has to combine the changes.

It's called **three-way** because git looks at three versions of each file:

- **base**: the file at the merge base, before anyone changed it.
- **ours**: the file on our branch.
- **theirs**: the file on their branch.

The result goes into a new commit, the **merge commit**. It's the only kind of commit with **two parents**: the last commit of each branch.

```text
Before:                       After  git checkout main && git merge feat/b

           main                                       main
            ↓                                          ↓
A─────B─────E                 A─────B─────E───────────M     M = merge commit
       \                             \               /      parents: E and C
        C                             C─────────────
        ↑                             ↑
      feat/b                        feat/b
```

```console
$ git merge feat/b
Auto-merging config.py
Merge made by the 'ort' strategy.
 config.py | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)

$ git log --oneline --graph
*   945a7e6 Merge branch 'feat/b'
|\
| * 0ceb788 Raise daily max to 10
* | 5ee52a1 Use dunam
|/
* cc80b85 Initial config
```

When you merge into `dev`, it's almost always a three-way merge, because your teammates merged into `dev` since you started your branch.

## Merge conflicts

A conflict happens when git can't combine the two sides by itself:

- Both branches changed the **same line**, differently.
- Both changed lines **right next to each other**. Even if they're different lines, git treats them as one part of the file.
- One branch **deleted** a file, and the other branch changed it.

Git stops in the middle of the merge and waits for you:

```console
$ git merge feat/c
Auto-merging config.py
CONFLICT (content): Merge conflict in config.py
Automatic merge failed; fix conflicts and then commit the result.
```

You're now **in the middle of a merge**. `git status` tells you so, and also tells you how to get out:

```console
$ git status
On branch dev
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)
	both modified:   config.py
```

Files with no conflict are already merged. Only the files under `Unmerged paths` wait for you.

### What's in the file

Git writes both versions into the file, with markers around them:

```text
<<<<<<< HEAD
MAX_DAILY_MM = 6
=======
MAX_DAILY_MM = 12
>>>>>>> feat/c
SOIL = "loam"
TIMEZONE = "Asia/Jerusalem"
UNIT = "dunam"
```

| Marker | Meaning |
| --- | --- |
| `<<<<<<< HEAD` | Ours starts here (the branch you're on, `dev`) |
| `=======` | Ours ends, theirs starts |
| `>>>>>>> feat/c` | Theirs ends here |

The lines outside the markers merged fine. Your job: edit the part between the markers so it's what the code **should** be, and delete the three marker lines. You can keep ours, theirs, both, or write something new.

> [!IMPORTANT]
> Don't just click on one side. First understand what each branch was trying to do. Here, one teammate lowered the daily max to 6 and another raised it to 12. Only they know why. Ask them.

### Resolve in VS Code

In the **Source Control** panel (`Ctrl+Shift+G`), the conflicted files are under **Merge Changes**. If you don't see it, click the refresh button (↻) at the top of the panel.

Open the file. Above each conflict, VS Code shows buttons:

| Button | Result |
| --- | --- |
| **Accept Current Change** | Keep ours |
| **Accept Incoming Change** | Keep theirs |
| **Accept Both Changes** | Keep both, one after the other |
| **Compare Changes** | Show the two sides next to each other |

For a big conflict, click **Resolve in Merge Editor**. It shows theirs (**Incoming**) on the left, ours (**Current**) on the right, and the final file (**Result**) at the bottom. You can also type in the Result. When the conflict counter at the bottom right reaches 0, click **Complete Merge**.

### Finish the merge

```bash
git add config.py   # tell git: this file is resolved
git commit          # create the merge commit. Git already wrote the message for you
```

Got lost in the middle? This takes you back to exactly where you were before `git merge`:

```bash
git merge --abort
```

### Conflicts in our workflow

**A conflict when you merge into `dev`.** Resolve it on `dev`, commit, and push. The resolution stays only on `dev`. It doesn't go into your branch or into `main`, and that's fine, since `dev` can be thrown away.

Don't solve a `dev` conflict by merging `dev` into your branch. 

**A conflict in your PR into `main`.** GitHub says *This branch has conflicts that must be resolved*. Someone merged a change into `main` that touches the same lines as yours. Bring the latest `main` into **your branch**, and resolve there:

```bash
git checkout main
git pull origin main
git checkout feat/plot-area
git merge main          # may have a conflict, see above
# resolve it, then:
git push                    # the PR updates, and the tests run again
```

This time the resolution is part of your PR, so it gets tested and reviewed like the rest of your code.


# Exercises

### :pencil2: Resolve a conflict on `dev`

You'll play two teammates who change the same line, and both want to try their change on DEV.

1. In your AgroPilot repo, create a `dev` branch from `main` (if you don't have one yet), and push it.
2. From `main`, create `feat/title-a`. Change the first line of `README.md` to `# AgroPilot - smart irrigation`. Commit.
3. From `main` (not from `feat/title-a`!), create `feat/title-b`. Change the same line to `# AgroPilot - irrigation planning`. Commit.
4. Merge `feat/title-a` into `dev`. Fast-forward or three-way? Why?
5. Merge `feat/title-b` into `dev`. You get a conflict. Resolve it in VS Code to `# AgroPilot - smart irrigation planning`, and finish the merge.
6. Run `git log --oneline --graph --all` and find the merge commit on `dev`.
7. Does `feat/title-b` have your resolution? Does `main`?
8. Open a PR from `feat/title-a` into `main`, and merge it. Now open a PR from `feat/title-b` into `main`. GitHub says there are conflicts. Resolve them on `feat/title-b`, as shown above, and push. The PR should now say it can be merged.

