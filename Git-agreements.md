# Git agreements

The agreements for branches, commits and pull requests in tle-2. The branching model itself, and the reasons for it, are in [docs/branching.md](https://github.com/Richievdheij/tle-2/blob/develop/docs/branching.md). This page is the short version, plus how it connects to the board.

## Branches

**Nobody commits to `main`.** `main` is the last release and always works, finished work comes together in `develop`, and every issue gets its own branch cut from `develop`.

| Branch | Cut from | Merged into | Example |
|:--|:--|:--|:--|
| `feature/<issue>` | `develop` | `develop` | `feature/12` |
| `fix/<issue>` | `develop` | `develop` | `fix/27` |
| `hotfix/<issue>` | `main` | `main` **and** `develop` | `hotfix/31` |

After the slash comes the number of the issue, without `#`. That way every branch shows which card it belongs to. Keep a branch small enough to merge within a few days.

```shell
git switch develop && git pull
git switch -c feature/12
```

## Commits

`type(scope): subject`, in English: lower case, imperative, no full stop, at most 90 characters. Then an empty line and **why**, because the code already shows what changed. The template in [.gitmessage](https://github.com/Richievdheij/tle-2/blob/develop/.gitmessage) shows this in your editor.

```text
feat(events): let guests sign up without an account
fix(donations): count only paid donations in the total
docs(erd): add the role column to the planned model
chore(deps): update vite to patch a security advisory
```

| Type | When |
|:--|:--|
| `feat` | New functionality |
| `fix` | Solving a bug |
| `docs` | Documentation only |
| `style` | Formatting, the code does nothing different |
| `refactor` | Restructuring code without changing its behaviour |
| `perf` | Faster, same behaviour |
| `test` | Adding or repairing tests |
| `build` / `ci` | The build or the CI workflow |
| `chore` | Tools, dependencies, configuration |
| `revert` | Undoing an earlier commit |

> [!NOTE]
> `composer commit-messages` **warns** about a message written another way, but never blocks it. No `Co-authored-by` line from an AI tool goes in: the developer is always the author of every commit.

## Before you push

```shell
composer verify
```

Run it yourself: there are no git hooks. A red check names the command that fixes it, usually `composer format`. Never turn a check off; fix it in the code or in the rule. The checks and the reasons behind them are in [docs/toolchain.md](https://github.com/Richievdheij/tle-2/blob/develop/docs/toolchain.md).

## Pull requests

1. Push the branch and open a pull request into **`develop`**, never into `main`. Open it early as a **draft** if you want feedback.
2. Fill in the template, including the **steps for the tester** and **AI usage** (which tool and what for, or _None_), and add the issue number (`#<issue>`). Then link the pull request to the issue **by hand**: on the right of the pull request, under **Development**, choose the issue. `Closes #` does not do that, because the pull request goes into `develop` and not into `main`.
3. Keep it small: one issue, one pull request.
4. Finished? Set it to **Ready for review** and move the issue to _Code Review_.
5. **@CaspervGameren** is a reviewer by default. Two teammates have to approve the pull request, otherwise it cannot be merged. The teammate who gives the second approval moves the issue to _Testing_. Changes needed? Then it goes back to _In Progress_.
6. The tester switches to the branch, opens the site through Herd and follows the steps. Does everything work? Then the issue goes to _Approved_.
7. Merge only when the issue is on _Approved_. Keep the merge commit.
8. Move the issue to **_Done_** yourself, because a merge into `develop` does not close it.
9. Delete the branch.

> [!IMPORTANT]
> Nothing gets into `develop` without a review **and** a test, and nothing gets into `main` without going through `develop` first. The only exception is a `hotfix/` branch.

## Releasing to main

When `develop` is worth releasing, for example for a demo or a deadline, open one pull request from `develop` into `main` and merge it once CI is green. CI runs only on pull requests into `main`; for `develop` you run `composer verify` yourself. GitHub reads the issue forms and the pull request template from `main`, so changes in `.github/` only show up after a release.

## Working together on one branch

Pull with `git pull --rebase` before you push, push often, and never force-push a branch you share. The details are in [docs/branching.md](https://github.com/Richievdheij/tle-2/blob/develop/docs/branching.md#working-together-on-one-branch).
