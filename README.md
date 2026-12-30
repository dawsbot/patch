<img src="assets/icon.svg" width="64" height="64" alt="">

# Patch

A desktop GitHub client, written in [Blood](https://blood-lang.org) with nothing but its own
packages. It shows code, issues, pull requests with their diffs, and Actions runs.

Install it from [patch.smr.gg](https://patch.smr.gg). It signs in through the [GitHub CLI](https://cli.github.com), so
run `gh auth login` once.

```sh
patch-gui                      # open Patch
patch-gui cli/cli              # …at a repository
patch-gui cli/cli#9000         # …at an issue or a pull request
patch-gui https://github.com/… # …at any page it knows
```

## Layout

| Folder | What is in it |
| --- | --- |
| `core/` | GitHub client (`gh`), what GitHub answers, pages and addresses, Markdown, diffs, logs, updates |
| `gui/` | The desktop app, on Blood's `ui` |
| `website/` | [patch.smr.gg](https://patch.smr.gg), with the installers |

`core/github.blood` is the only place that talks to GitHub. It has one way to sign in, the GitHub CLI; another would be
one more layer for its `GitHub` service.

## Building

```sh
scripts/setup.sh                                   # Blood 0.0.26, and on Linux what its ui package links with
blood test
(cd gui && blood build --dev -o /tmp/patch-gui) && /tmp/patch-gui cli/cli
scripts/build.sh 0.1.0 out                         # release builds, packed for the installers
```

`patch-gui … --shot page.png --headless-daemon` saves a picture of a page without opening a window.

The desktop app follows the system's theme until another is chosen from the top bar. `--auto`, `--light` and `--dark`
pick one for a single launch.

Pages can load before you open them. The account's menu has the choice under Prefetch, and Patch remembers it:

| Prefetch | What loads ahead of time |
| --- | --- |
| No prefetch | Nothing |
| On hover / focus | A link the pointer or the keyboard rests on. This is the default |
| On screen-view | Every link that is on screen, once scrolling stops |
| On render | Every link on the page, up to 20 pages a visit |

Prefetches wait until the open page has loaded, run up to six at a time, and stop for a minute when GitHub's request limit is
used up. The last two choices make at most 30 requests a visit.

## The inspector

A panel beside the page shows what the cache and the prefetcher do while they do it: every query with its state and
timers, every link of the page with the reason it is prefetched or not, and a log. It can ask a query again, invalidate
or evict it, prefetch one link, and copy everything for a bug report. The top bar's pulse button and
<kbd>Cmd/Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>D</kbd> open and close it. It is open when Patch starts, and in a `--shot`
only with `--debug`, or with `--debug-tab cache`, `prefetch` or `events`.

## Releases and updates

[apps.yml](.github/workflows/apps.yml) checks and tests every push that touches the app. On `main` it also builds
it for macOS, Windows and Linux, tries the installers on each, makes a GitHub release and puts the website up with
it. The version is `0.1.<run number>`. Installed copies look for a new version when they start and every six hours,
install it, and have it the next time they open. The account's menu checks on demand and restarts into a version that
is ready.

A branch named `preview/…` gets the same on its own preview site, to try before it is merged. Its builds update from
`patch.smr.gg`, so they move to the next release of `main`.

## Commit hook

The `.githooks/commit-msg` hook rejects commit messages that credit Claude or Anthropic.
Enable it in an existing clone with:

```sh
scripts/install-hooks.sh
```

CI checks every commit message with the same hook.

## Website

[website/](website/) is deployed by [website.yml](.github/workflows/website.yml) with SST on Cloudflare Workers:

| Branch | Address |
| --- | --- |
| `main` | [patch.smr.gg](https://patch.smr.gg) |
| any other | `<alias>-patch.smr.gg`, removed when its PR is merged or the branch is deleted |

`website/scripts/branch.mjs` maps a branch to its alias, SST stage and release. The workflow reads
`CLOUDFLARE_DEFAULT_ACCOUNT_ID` and `CLOUDFLARE_API_TOKEN` from GitHub repository secrets.

## Credits

Created in [T3 Code](https://t3.codes). [Third-party notices](THIRD-PARTY-NOTICES.md).
