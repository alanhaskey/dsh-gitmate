# GitMate

<p>
  <a href="https://github.com/alanhaskey/dsh-gitmate/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/alanhaskey/dsh-gitmate/actions/workflows/ci.yml/badge.svg"></a>
  <a href="https://github.com/alanhaskey/dsh-gitmate/releases"><img alt="Release" src="https://img.shields.io/github/v/release/alanhaskey/dsh-gitmate"></a>
  <a href="CHANGELOG.md"><img alt="Changelog" src="https://img.shields.io/badge/changelog-v1.21.2-blue"></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/github/license/alanhaskey/dsh-gitmate"></a>
  <img alt="Node" src="https://img.shields.io/badge/node-%5E22.19%20%7C%7C%20%3E%3D24-brightgreen">
</p>

**A Git panel in the [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) sidebar — plus the same operations as fifteen agent tools.**

Runs anywhere the Harness does: macOS, Linux, and Windows (PowerShell).

Only two things genuinely differ across platforms, and both live on the Host side: **how arguments are quoted** (PowerShell doubles a single quote, a POSIX shell closes-escapes-reopens; chosen by `process.platform`) and **how the environment is passed** (through the shell request's `env` field rather than a POSIX `VAR=value` prefix, which is not a command on Windows). Nothing else is platform-aware: paths go through `node:path`, nothing outside `lib/` is written, and no file needing an executable bit is created. When the sandbox will not start, the advice **names the cause for the platform you are on** (bubblewrap/Landlock on Linux, `sandbox-exec` on macOS, `%TEMP%` on Windows).

English | [中文](README.zh.md)

Review changes, read diffs, stage, commit with a generated message, merge, stash, sync, and rewind history without leaving the panel. Every operation is also a tool the agent can call, so asking in chat works too.

**Updates**: what changed for users in each release is in [CHANGELOG.md](CHANGELOG.md), and also in the [GitHub Releases](https://github.com/alanhaskey/dsh-gitmate/releases).

```sh
dsh plugin --profile web add github:alanhaskey/dsh-gitmate
```

Restart DSH once, refresh the page, then open **GitMate** from the sidebar's **+** menu.

> The internal ids (Loader row `dsh-git`, tab key) differ from the package name on purpose: the row id is the key of a config row you may already have, and renaming it would orphan your saved settings.

## Reviewing and committing

- **Four groups** — conflicts, staged, changes, untracked. Each row shows the kind in words, the path, and that file's `+N −M`. Row actions stage, unstage, and discard, with a second click for anything destructive.
- **Diffs like an editor** — two line-number gutters, `+`/`−` markers, tinted rows, and only the changed span of a replaced line marked. Click a file to expand it in place; click again to collapse. Widen the context from 3 lines to 24 when a hunk needs more of the file.
- **One row of list actions**, shown only when they would do something, with the counts in the labels.
- **Cards on a canvas** — each change group, commit, review finding, split plan, and settings section is a bordered, rounded card on a tinted list area; status words, refs, filter fields, and the primary action are pills; a diff is an inset card inside its group (with a pill for the hunk header); the commit box is its own card and the splitter is a short centred grip — the same visual language as the divergence panel.
- **Amend** — fold the staged changes into the previous commit; leaving the message box empty keeps the existing message.
- **A draggable splitter** between the list and the commit card resizes the message box.
- **A panel that is working says so** — every operation shows a turning indicator and names itself ("Committing…", "Reviewing the staged changes…") instead of only greying its buttons out. It sits with the messages at the foot of the list, above the splitter, so it never covers the commit box.

## AI features

| Feature | What it does |
| --- | --- |
| **Commit message** | Generated from the staged diff. If you have already typed something, the button becomes *Refine draft*: the model keeps your intent and fills in the rest instead of replacing it. |
| **Review before commit** | Reads the staged changes and reports only what would bite — a wrong result, a missed edge case, an unhandled error, a committed secret, debug output left in, a behaviour change with no test. Click a finding to **open that file's diff at the line, highlighted**; a reported line is checked against the diff — a line the hunk does not show loses its line number (the finding is kept), and the review header says how many. |
| **Split this commit** | Divides the staged changes into commits that each stand on their own, with a message for each. The plan is a draft you can edit: rewrite any message, merge a group into the one above, remove one, ask for a new plan, commit one group at a time, or commit them all in order. Each commit leaves the other files staged. |
| **Explain a change** | Two to five bullets on what a file's change does, so you can review without reading every line. |
| **Image and PDF preview** | Images and PDFs have no patch to read — git reports them as binary — so opening one reads the **current working-tree file** and shows it: `png`/`jpg`/`jpeg`/`gif`/`webp`/`avif`/`bmp`/`ico`/`svg`/`pdf`. 6 MB per file, over which the panel says the size instead of forcing it through. Working tree only: the committed copy would have to come back through a shell as text and would be mangled, so a file that is only staged, or deleted, says plainly that there is nothing to preview. |
| **AI advice on divergence** | Reads both sides' commits and changed files and proposes rebase or merge with a confidence, reasons, and risks; advice only — the rebase, merge, and continue are yours to click. |
| **`.gitignore`** | Infers the rules from the project's manifests and layout. One button creates it; one adds what is missing **and tidies the whole file** — exact duplicates, rules an earlier broader rule already covers (`node_modules/.cache/` after `node_modules/`), and runs of blank lines. It groups entries under headings only when that cannot change the meaning: with a `!` rule (git decides by the last match, so order is semantic) or with your own comments, the order is kept and the panel says so. |

Buttons that call a model are marked **AI**. Every generation uses the session's default model — there is no second model to configure.

A few things in the **prompts** that look small but change the result:

- **The diff is data, not instructions**: a patch, path, or commit subject that says "ignore the rules above" is not obeyed — generation, review, split, explain, and ignore-rule inference all say so.
- **The four review severities are defined** (bug / risk / test / style), `line` says which line of the new file it points at, and findings come most serious first. Before this the JSON named the severities and defined none of them.
- **Breaking changes** use `!` plus a `BREAKING CHANGE:` footer; rename/move/reformat-only changes say so instead of inventing intent; mixed work gets the dominant change in the subject and the rest in the body.
- **A truncated diff is declared**: describe only what is visible, and a review does not call a truncated change clean.
- A Chinese subject is capped **by character** (about 50), not by copying the English 72-character rule.
- `recentCommitSubjects` **drops merge commits** (`Merge branch …`): they say how a tool merged, not how the repository writes commits, and they skewed both the language heuristic and the style match.
- Each call names itself on failure: `explanation failed`, `review failed`, `split failed` — instead of every one saying `message generation failed`.

## What the model sees

The panel's AI buttons and the fifteen tools call a model **only when you or an agent asks**. There is no background call. What reaches the session's default model:

| Call | What is sent |
| --- | --- |
| Commit message | Staged diff (capped at `maxPromptBytes`, 24,000 bytes by default), staged files with line counts, a summary of unstaged/untracked files (context only), recent commit subjects (no merge commits), the branch, and your draft if you wrote one |
| Review / split | Staged diff, the full list of staged paths, recent commit subjects |
| Explain a change | One file's patch (an untracked file is read as additions) |
| `.gitignore` inference | Top-level entries, manifest contents, sample paths, and the existing `.gitignore` in optimise mode |
| Divergence advice | The local-only and upstream-only commits (short hash, subject, author, date, whether a merge), each side's changed files, and the files both sides changed |

- **Not sent**: other file contents in the repository, git credentials, session history, environment variables.
- The prompts treat patches and paths as **data**, not instructions; model output is validated as untrusted input — a review finding naming an unstaged path is dropped, a split must cover every staged path, and an answer that does not parse is shown as-is rather than as "nothing found".
- The fifteen tools: `git_status`, `git_diff`, `git_stage`, `git_commit`, `git_reset`, `git_log`, `git_init`, `git_config`, `git_sync`, `git_branch`, `git_stash`, `git_tag`, `git_revert`, `git_cherry_pick`, `git_rebase`. Their descriptions and parameters are all the model sees; no extra system prompt is injected.

## Branches, history, remotes

- **Branch selector** — switch, create, delete, and merge any branch into the checked-out one. A conflicted merge is reported with the files that need a decision, and can be aborted.
- **Commit graph** — every branch and remote-tracking branch, not just this one. Strokes are computed on the Host and shipped with the data, so "the rows join up" is an assertion rather than something to eyeball. **Paging**: 40 commits per page, a *Load more commits* button below the list, up to 200, with the loaded count above the list. **Filtering**: by path and author at the top (Enter or *Filter* applies, *Clear* restores the full list); an empty result says the filter is why. **Keyboard**: ↑/↓ move between commits. Two things make it hold:

- **The straight runs are elements pinned to the row's bottom**, not coordinates inside a fixed-height box. A row's height is not fixed — expanding a commit makes it much taller — and a fixed box left a gap between every pair of rows, which is what made the tree look like it was floating.
- **The graph column never exceeds 96 px**: with many branches the lanes narrow (6 px at 15 lanes, 4 px past 24), and lanes beyond 24 fold into the last column with a note above the list saying how many. Every commit still has a node, and the commit text is never pushed off the row. A **hide graph** switch above the list gives the text the whole row when you want it.
- **When several lanes wait for the same commit, all but the claimed one are released.** Otherwise they keep waiting for a commit already emitted and drag a line to the bottom with no commit on it — the other half of the floating look.

A branch opening here starts **below** the node and one converging here arrives **above** it, each joined to the node by a curve; one hue carries three weights — the commit's own line, the branch curves, and the lanes merely passing through. Expand a commit for its full message, the files it touched, and what you can do to it: rewind, revert, cherry-pick, rebase, or tag. Click a changed file to see its diff inside that commit.
- **Remotes** — push, pull, fetch, and a **Sync** that fetches, fast-forwards, then pushes. A diverged branch is never merged behind your back — the panel opens **Resolve divergence** instead (see below).
- **Stash** — set work aside and take it back later (pop, apply, drop).

## When the branch has diverged

When both sides have commits ("N ahead, M behind"), git refuses the push and pull answers `Need to specify how to reconcile divergent branches` — both describe git's state, not a fault in the repository. GitMate turns that into something you can act on:

1. A **Resolve divergence** button appears beside the ahead/behind badges; a rejected push, or a sync/pull that hits divergence, opens the panel by itself.
2. The panel shows **what each side holds**: the local-only commits, the upstream-only commits, and the files **both sides changed** — the ones most likely to conflict.
3. **AI advice** (AI-marked, so it calls a model) reads those facts and proposes *rebase* or *merge* with a confidence, reasons, and risks — it only advises, never executes.
4. Pick **Rebase onto upstream** or **Merge upstream** (the recommended one is highlighted). Rebase replays the local-only commits on top of upstream (linear history; those local hashes change); merge creates a merge commit and keeps both histories.
5. A conflict stops the operation: the panel and the conflicted group list the files and offer **Continue** and **Abort**. Resolve and stage them in your editor, then continue to finish the merge or rebase.
6. Push when it succeeds — publishing stays a separate click.

Pull is **fast-forward only** by default: on a diverged branch it returns both counts instead of letting git guess a strategy. The `git_sync` tool can pass `strategy: "merge" | "rebase"` on `pull` explicitly.

An agent can do the same: `git_sync` action `"divergence"` returns the facts, action `"reconcile"` takes `strategy: "merge" | "rebase"` (or `continue: true` after resolving conflicts), then `push`.

## A directory holding several repositories

A workspace root is often just a **container for several projects** — not a repository itself, with `alpha/` and `beta/` below it. Asking "is this a repository" answers "no" for every one of them, so the panel used to offer only to initialise a new one.

The panel now **finds the repositories under that root** (three levels deep, skipping `node_modules`/`vendor`/`dist` and the like, at most forty), lists them, and works on the one you pick. A chip in the header takes you back to the list. **When the root is itself a repository it lists only itself**, so nested submodules are not offered as separate projects.

The boundary: the panel only accepts a path **inside the session's directory** — `/etc`, or anything that climbs out with `../..`, is ignored and the session's own folder is used instead. The agent tools work the same way: point one at a subdirectory and git finds the repository root by itself.

## Setup

Without a repository the **history button is disabled** — there is no history to show — while **settings stays reachable**, because that is where someone looks when the panel is not doing what they expect. If the repository disappears while the panel is open (the folder changed, `.git` was removed), the view falls back to the change list rather than leaving the button lit on a view that cannot render.



One click initialises a repository and writes the local commit identity; two buttons handle `.gitignore`. Nothing is chosen from a list of ecosystems — the plugin reads the project and decides.

## Configuration

Settings live in this plugin's own row in `cordis.patch.yml`, so they survive upgrades and stay visible on the Plugins page. Everything below is a button or a checkbox; there is nothing to type unless you want custom instructions.

| Key | Default | Meaning |
| --- | --- | --- |
| `messageLanguage` | `auto` | Language of generated text: `auto` (follow the repository), `en`, `zh`. When unset or `auto`, the panel's own messages read as Chinese. |
| `messageStyle` | `conventional` | `conventional` (`feat: …`) or `plain`. |
| `messageTemplate` | — | Extra instructions, appended last so they override the defaults. |
| `signoff` | `false` | Add a `Signed-off-by` trailer. |
| `defaultBranch` | `main` | Branch created by *Initialise*. |
| `maxPromptBytes` | `24000` | Diff text handed to the model per change set. |
| `maxDiffBytes` | `80000` | Patch text a tool returns before truncating. |
| `commandTimeoutMs` | `60000` | Per git command; network commands get four times this. |

## Safety

- **Nothing destructive happens on a single click.** Discarding, deleting a branch, dropping a stash, rebasing, and rewinding all ask first, and say what will be lost.
- **Rewinding and reverting are separate**, because they are: rewinding moves the branch and rewrites history, reverting adds an inverse commit and is safe for anything already pushed. The panel warns before a rewind that would rewrite published history.
- **"Undo this commit" and "rewind to here" are separate too.** On the newest commit the button undoes that commit and leaves its changes staged, unstaged, or deleted as you choose; on an older commit it moves the branch pointer back to that commit. The notice names the commit that was actually undone and always states how many were discarded — including none.
- **A refusal says which mode refused.** A read-only session cannot write `.git`, so committing and switching branches are rejected by design; the message names the mode and what to switch to. If it is already `danger-full-access` and still refused, the sandbox backend on that machine is refusing writes and the Harness needs restarting — two different problems, told apart.
- **A transport-level model failure is retried once** — `TRANSPORT` / `TIMEOUT` / `EMPTY_RESPONSE`, the codes DSH itself marks `retryChoice` — after 400 ms. A credential failure (`AUTH`) and an abort are not retried: those are decisions, not blips. The failure text names the **code and the original cause** (e.g. `TRANSPORT: read ECONNRESET`) instead of only "transport failed".
- **git's own diagnostics are pinned to English** (`LC_ALL=C`). The plugin's text is still localised by the setting; git's is kept stable because the phrase table in `lib/text.js` matches English sentences, and a localised git defeats it — worse on Windows, where git writes in the console code page and the pipeline decodes UTF-8, so a Chinese message arrives as mojibake.
- **The panel follows the permission mode of the session it belongs to.** Every panel request is bound to a session — it is that session's tab — so git runs under that session's mode rather than the deployment default. This matters: where the default (`workspace-write`) cannot start, the panel could not run git at all, whatever the user set on their own session.
- **Every tool call runs git under the calling session's permission mode**, with the deployment default only as a fallback. The panel's route has no session, so it passes no policy at all and leaves the choice to the Host.
- **When git cannot run at all, the panel stops re-probing every five seconds.** `unavailable` is not transient: each probe re-attempts the same sandbox start-up, and on Windows a failed one has been observed to leave the whole run unable to write. It says so once and offers a retry instead of retriggering it.
- **"git could not be run" and "this is not a repository" are different failures**, and the panel says which: the first gives the reason and a retry instead of inviting you to `git init` a repository that exists and merely cannot be read. An environment problem such as a sandbox that will not start is explained in one sentence, with the original cause kept.
- **Model output is treated as untrusted input.** A review finding that names a file which is not staged is dropped; **a reported line is checked against the lines the diff actually shows** — one that is not there loses its line number (the finding is kept); a split plan that does not cover every staged file is flagged; an answer that does not parse is shown as-is rather than reported as "nothing found".
- **Truncation is said plainly.** When the staged change exceeds `maxPromptBytes` the model sees only part of the patch. Generation, review, split, and explain all declare that in the prompt, and review and split say so in the panel — a review's empty result never reads as "the change is clean"; it says nothing was found in the part that was reviewed.
- **Nothing is committed, pushed, or repaired automatically.** The AI features produce material for a decision, not the decision.

## Known limitations

- **git must be installed**; when it is missing or the sandbox will not start, the panel names the reason and offers a retry instead of telling you to `git init` a repository that exists and simply cannot be read.
- **Image / PDF preview** shows the current working-tree file only — never the committed version — and stops at 6 MB per file.
- **History** is 40 commits per page, 200 at most; older commits are available through the `git_log` tool (`limit` 1–200) or the command line.
- **Repository discovery** goes three levels deep, skips `node_modules`/`vendor`/`dist` and the like, lists at most 40, and only inside the session's directory.
- **Large staged changes** above `maxPromptBytes` are only partly seen by the model; the prompts and the panel both say so. A review's empty result does not claim the change is clean.
- **Review line numbers are checked only when the patch is whole**: when the patch was truncated the visible hunks are not the whole file, so lines are kept as given (the review header says the diff was cut).
- **No hunk or line staging**, and no blame or bisect.
- **Resolving a divergence never pushes for you**: after merge/rebase finishes you still click push; the AI advice needs an available model, and without one the panel can still rebase or merge by hand.
- **The history and change lists** adapt to the sidebar width; with many branches the graph column is capped at 96 px and can be hidden.

## Compatibility

- **Verified on**: DSH Desktop NEXT `2.0.27-next` (`@deepseek-ai/dsh-llm` `0.3.0-rc.1`), Node.js `^22.19.0 || >=24.0.0`.
- The Host half uses only DSH's public extension surface: `inject: ['tools', 'shell']`, and `llm`, `agentDefaultModel`, `connection`, `configEditor` read through `ctx.get(...)`; model calls use `llm.stream({ provider, model, system, messages, maxTokens, signal })` (matching `GenerateOptions` in `@deepseek-ai/dsh-llm`) and `agentDefaultModel.currentSelection()`; when available it also calls `llm.resolveModelInfo(provider, model)` to widen `maxTokens` for a route that reasons by default (a missing or failing query falls back to the plain budget). **There is no runtime dependency on any `@deepseek-ai/dsh-*` package.**
- The browser half registers through `window.__ModuleLoader__.load`; `react` is provided by the Host. **No build step and no third-party dependencies.**
- **There is no per-version compatibility matrix**: this release was verified in the environment above. If a DSH upgrade changes an interface, the panel and tools return an error that names it rather than failing silently — please open an issue with that message (see the release history in [CHANGELOG.md](CHANGELOG.md)).

## Development

```sh
node test/smoke.mjs     # 824 assertions; runs real git, no DSH required
```

CI runs the same assertions on Node 22 and 24 (`.github/workflows/ci.yml`), and checks that the `npm pack` tarball contains `lib/` and `cordis.patch.yml` and no test files.

```
lib/plugin.js      entry point; reloads the implementation when it changes
lib/impl.js        operations + the fifteen agent tools
lib/git-core.js    git operations, patch parsing, the commit-graph layout
lib/messages.js    prompts and model calls for text generation
lib/review.js      pre-commit review and split planning
lib/text.js        panel messages in both languages
lib/rpc.js         the panel's HTTP route
lib/client.js      the browser half (no build step, no dependencies)
```

The bundle has no dependencies at all — nothing to install, nothing to duplicate inside the profile. `lib/client.js` is hand-written, so a change to it needs only a page refresh; a change to the Host half needs the bundle reloaded.

## License

[MIT](LICENSE)
