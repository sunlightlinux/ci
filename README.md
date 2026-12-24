# ci

<sub>Part of **[Sunlight Linux](https://github.com/sunlightlinux)** · [slinit](https://github.com/sunlightlinux/slinit) · [slpam](https://github.com/sunlightlinux/slpam) · [slinstaller](https://github.com/sunlightlinux/slinstaller) · [slkernel](https://github.com/sunlightlinux/slkernel) · [slpkgs](https://github.com/sunlightlinux/slpkgs) · [slxbps](https://github.com/sunlightlinux/slxbps) · [sldist](https://github.com/sunlightlinux/sldist) · [sldocs](https://github.com/sunlightlinux/sldocs) · [.github](https://github.com/sunlightlinux/.github) · [slmanifests](https://github.com/sunlightlinux/slmanifests) · **ci**</sub>

The continuous integration of Sunlight Linux: one Jenkins pipeline that
builds packages with `xbps-src` on Sunlight build machines, and the
script it runs there. The scripts and settings of the machines that
build, sign, publish and watch the distribution are kept elsewhere, in a
private repository.

Everything is built as an xbps package from a template in
[slpkgs](https://github.com/sunlightlinux/slpkgs). There is no separate
job for the kernel or for slinit: each is a template, built like any
other.

## Layout

| Path | What it is |
|---|---|
| `Jenkinsfile` | the pipeline; the Jenkins Organization Folder finds it here |
| `bin/slpkgs-build` | builds templates in the agent's `slpkgs` tree; installed on the build machines as `/usr/local/bin/slpkgs-build` |
| `tools/check` | checks the scripts under `bin/` and `tools/`; the pipeline's first stage, also usable by hand |

## The pipeline

It runs on a Sunlight build machine and calls `slpkgs-build`
(`bin/slpkgs-build`, installed on the agent), which builds in the
agent's own `slpkgs` tree. Nothing in it signs or publishes.

| Stage | Runs on | Does |
|---|---|---|
| Check | every branch and pull request | `tools/check --strict` |
| Watch slpkgs next | `main` | checks out the tip of slpkgs' `next`, so that the poll notices a new one |
| Build packages | `main` | `slpkgs-build --changed`, or `slpkgs-build <PACKAGES>` |

Every 15 minutes Jenkins polls slpkgs' `next` and this repository; a new
commit in either starts a run. A run with nothing new on `next` builds
nothing.

| Parameter | Default | Meaning |
|---|---|---|
| `PACKAGES` | empty | templates to build, separated by spaces, e.g. `slinit linux7.3`; empty builds what changed on `next` since the last successful run |
| `AGENT` | `sunlight` | the build machine; `sunlight2` is the second one, with its own tree and its own record of what it built last |

## slpkgs-build

It works in `~/slpkgs` of the user that runs it, one run at a time (a
second one waits for the first), and leaves unsigned packages in
`hostdir/binpkgs/next`.

| Call | Does |
|---|---|
| `slpkgs-build <package>...` | fetches `next`, resets the tree to it, and builds the named templates. A package that fails does not stop the others; the exit status says that one did |
| `slpkgs-build --no-sync <package>...` | the same without the fetch and the reset: builds the tree as it is |
| `slpkgs-build --changed` | builds the packages whose `srcpkgs/` directory changed since the last tip this mode built with success, which it keeps in the tree as `refs/slpkgs/last-built` |
| `slpkgs-build --prune-cache` | only empties the Go build cache when it is too large (below) |

`next` is force-pushed, so the tree is reset to it and a local commit in
that tree is lost; that is why Jenkins has a tree of its own. When
`--changed` finds more than `SLPKGS_MAX_CHANGED` packages (default 15),
the branch was most likely rebased onto a newer Void, and only the
packages of the tip commit are built. When that build succeeds the
reference moves to the new tip all the same, so the other packages that
changed are not built by a later run of this mode: they have to be built
some other way (`slpkgs-build <package>...`). Only paths under `srcpkgs/` are
looked at; a change elsewhere in the tree (`common/shlibs`, a build
style) starts no build. After a failed build the reference stays where
it was, so the next run builds the same packages and whatever came
after.

After every run `slpkgs-build` empties the tree's Go build cache
(`hostdir/gocache-<libc>`) when it is above `SLPKGS_GOCACHE_MAX_GB` (default
20; 0 turns it off): Go keeps what was used in the last five days, and
builds of many Go packages filled 77 GB in a week. `slpkgs-build
--prune-cache` does only that, with no fetch and no reset, so it can also
run in a tree with local work, such as sluser's.

The pipeline runs the installed `slpkgs-build`, not the copy in this
repository. After changing `bin/slpkgs-build`, copy it to
`/usr/local/bin` on the build machines; `tools/check` prints a note when
the two differ.

## Checks

`tools/check` runs `bash -n` and ShellCheck on the shell scripts. A tool
that is not installed is a skip by hand and a failure with `--strict`, so
the build machines carry `shellcheck`. Theirs (0.12) is the one that
counts: it reports things an older ShellCheck on another machine does not
know, such as a pipe into `grep -q` under `pipefail` (SC2337), so a clean
run by hand elsewhere is not yet a clean pipeline.

## Notifications

A run that fails sends a message to ntfy, and so does the first good run
after it. The topic is the secret, so the address is not in any
repository: Jenkins holds it as the credential `ntfy-url`, a secret text
with the whole URL (`https://ntfy.sh/<topic>`), stored in the
`sunlightlinux` folder so that only its jobs can read it. Without the
credential a run says so in its log and its result does not change. The
agents need `curl`.

The same block is in the `Jenkinsfile` of every repository the folder
builds. The monitoring sends its alerts to the same topic.

## Jenkins: the Organization Folder

On the controller, with the GitHub Branch Source plugin:

1. New Item, **Organization Folder**, named `sunlightlinux`.
2. Repository Sources: **GitHub Organization**, owner `sunlightlinux`,
   with a GitHub App or token credential (anonymous scans run into the
   API rate limit).
3. Behaviours: discover branches; discover pull requests from origin.
   Do not discover pull requests from forks: the trust setting covers
   the `Jenkinsfile` only, and `tools/check` would run from the fork's
   tree on a build machine.
4. Project Recipes: **Pipeline Jenkinsfile**, script path `Jenkinsfile`.
5. Scan Organization Folder Triggers: periodically. The controller is
   not reachable from GitHub, so no webhook arrives.

The scan creates a multibranch project for each repository that has a
`Jenkinsfile` at its root; this one becomes `sunlightlinux/ci`, with a
job per branch. Parameters and the poll exist only after the first run
of a branch: start `main` once by hand.

Another repository of the organization joins by adding a `Jenkinsfile`
at its root. To keep the folder to this repository alone, add the
behaviour **Filter by name (with wildcards)** with `ci`.

## Contributing

Commits are signed off (`git commit -s`) and their subject starts with
`CI:`. Run `tools/check` before committing. The organization's
[contributing guide](https://github.com/sunlightlinux/.github/blob/main/CONTRIBUTING.md)
covers the rest.

## Licence

Apache 2.0; see [LICENSE](LICENSE).
