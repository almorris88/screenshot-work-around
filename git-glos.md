---
tags: [glos, git, mesh]
created: 2026-12-11
---

# git — glos

Git tracks every change to a folder and can sync that folder between places.
In mesh terms: **GitHub is a carrier, not a member you sit at.** It moves work
between nodes, and between the mesh and a Claude Code cloud session, which
can't reach the 4x4 directly.

The round trip: a cloud session commits and pushes to GitHub, then any node pulls.
It works the other way too.

## Terms

| Term | Meaning |
|---|---|
| **git** | The version-control program itself. Runs locally on each box |
| **GitHub** | A website that hosts git repos. The shared copy every node syncs with |
| **repo** (repository) | A project folder whose full history git tracks |
| **clone** | Copy a repo from GitHub onto a box, history included. Done once per box |
| **commit** | A saved snapshot plus a message saying what changed and why |
| **stage** (`add`) | Choose which changes go into the next commit |
| **push** | Send local commits up to GitHub |
| **pull** | Bring commits down from GitHub and merge them in |
| **fetch** | Download what's new on GitHub *without* merging it yet |
| **branch** | A parallel line of work. Lets an experiment run without touching main |
| **main** | The default branch, the "official" version |
| **remote** / **origin** | The copy on GitHub. `origin` is git's default name for it |
| **merge** | Combine one branch's changes into another |
| **fast-forward** | The simplest merge. The target branch has no new commits of its own, so git just slides its label forward to the other branch's latest commit. No merge commit is made |
| **merge commit** | The extra commit git creates when both branches have new work, joining the two lines of history |
| **conflict** | Two edits touched the same lines. Git stops and asks a human to choose |
| **PR** (pull request) | A GitHub page that proposes merging a branch into main, for review |
| **HEAD** | Git's "you are here": the commit you're currently on |
| **`gh`** | GitHub's own CLI (command-line interface). Handles login and GitHub tasks |

## One-time setup, per node

```bash
sudo dnf install git gh
gh auth login            # GitHub.com → HTTPS → log in with a web browser
git config --global user.name "Your Name"
git config --global user.email "you@example.com"   # or GitHub's private noreply address
```

## Get a repo onto a box

```bash
cd ~
gh repo clone almorris88/screenshot-work-around
cd screenshot-work-around
```

## The daily loop

```bash
git pull                  # bring down what changed elsewhere
git status                # what's changed here, not yet committed
git add <file>            # stage one file   (git add .  = stage everything)
git commit -m "message"   # snapshot
git push                  # send it up
```

## Looking around

```bash
git log --oneline -10     # last 10 commits, one line each
git diff                  # unstaged changes, line by line
git branch -a             # all branches, local and on GitHub
git switch <branch>       # move to another branch
git fetch origin          # see what's new on GitHub without merging
```

## Getting a Claude cloud session's work

Cloud sessions push to their own `claude/...` branch, never to main.

```bash
git fetch origin
git switch claude/<branch-name>
git log --oneline -5
```

## Undo, safely

```bash
git restore <file>        # throw away uncommitted edits to a file
git restore --staged <file>   # un-stage, keep the edits
git revert <commit>       # new commit that undoes an old one (history stays intact)
```

Avoid until you're sure: `git reset --hard` and `git push --force`. Both
destroy work.

## Membership vs. function

Membership and function are separate questions here too. Every 4x4 node can
have git; not every node needs a clone of every repo. Decide per repo which
nodes carry it.

## The mesh, as it bears on git

| Node | What it is | Git role (proposed) |
|---|---|---|
| **fwo** | Framework laptop, always on | Best candidate to run `claude remote-control`, since a cloud session can only reach a box that is awake |
| **fw16** | Framework laptop, the server | Second candidate for the same job; holds clones of repos that services depend on |
| **vivo** | Current travel laptop | Where git gets learned first; day-to-day clone, pull, commit, push |
| **zen** | Older wide-screen laptop | Clone only if a repo is needed there |
| **nuc** | The original Fedora box | Clone only if a repo is needed there |
| **opp3** | Large OnePlus pad (Android) | No git needed; reads results through the GitHub site or app, or through Syncthing |
| **opp88**, **opp882** | Smaller OnePlus pads (Android) | Same as opp3 |

The 4x4 is the Fedora subset: nuc, fwo, fw16, zen, vivo. The pads are in the
mesh but outside the 4x4.

## Open questions

- Which node is the main git workstation? Start on vivo, then decide.
- Which node runs `claude remote-control` for cloud sessions? One node per session. fwo and fw16 lead because they stay on.
- Where should the vault live after the git changes? Decide before moving anything. The choice to make first: does the vault sync by Syncthing only, by git only, or does one node hold a git copy while Syncthing carries the rest? Do not let Syncthing sync a folder's `.git` directory between nodes; two nodes writing to it can corrupt the history.
