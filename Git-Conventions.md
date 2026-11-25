# Git Conventions

The rules for branches, commits and pull requests in tle-2. The branching model itself, and why it looks like this, is in [docs/branching.md](https://github.com/Richievdheij/tle-2/blob/develop/docs/branching.md); this page is the short version plus how it connects to the board.

## Branches

**Nobody commits to `main`.** `main` is the last release and always deployable, `develop` is where finished work comes together, and every issue gets its own branch cut from `develop`.

| Branch | Cut from | Merged into | Example |
|:--|:--|:--|:--|
| `feature/<short-name>` | `develop` | `develop` | `feature/event-registration` |
| `fix/<short-name>` | `develop` | `develop` | `fix/donation-total` |
| `hotfix/<short-name>` | `main` | `main` **and** `develop` | `hotfix/session-driver` |

Lower case, hyphens, no spaces. Keep a branch small enough to merge within a few days.

```shell
git switch develop && git pull
git switch -c feature/event-registration
```

## Commits

`type(scope): subject`: lower case, imperative, no full stop, at most 90 characters. Then a blank line and **why**, because the diff already shows what. The template in [.gitmessage](https://github.com/Richievdheij/tle-2/blob/develop/.gitmessage) shows it in your editor.

```text
feat(events): let guests sign up without an account
fix(donations): count only paid donations in the total
docs(erd): add the role column to the planned model
chore(deps): update vite to patch a security advisory
```

| Type | When |
|:--|:--|
| `feat` | New functionality |
| `fix` | Bug fix |
| `docs` | Documentation only |
| `style` | Formatting, no code change |
| `refactor` | Code change without behaviour change |
| `perf` | Faster, same behaviour |
| `test` | Adding or fixing tests |
| `build` / `ci` | Build setup or the CI workflow |
| `chore` | Tooling, dependencies, configuration |
| `revert` | Undoing an earlier commit |

> [!NOTE]
> The commit-msg hook and `make commit-messages` **warn** about a message written another way, they never block it. No `Co-authored-by` line for an AI tool: the developer is the author of every commit.

## Before you push

```shell
make verify
```

It runs every check CI runs that needs no database, in a few seconds, and the pre-push hook runs it for you. A red check names the command that fixes it, usually `make format`. Never silence a check; fix the code or the rule. The checks and the reasons behind them are in [docs/toolchain.md](https://github.com/Richievdheij/tle-2/blob/develop/docs/toolchain.md).

## Pull requests

1. Push the branch and open a pull request into **`develop`**, never into `main`. Open it early as a **draft** when you want feedback.
2. Fill in the template, including the **steps for the tester**, and write `Closes #<issue>` so the pull request is linked to the issue.
3. Keep it small: one issue, one pull request.
4. Ready? Mark it **Ready for review** and move the issue to _Code Review_.
5. The other teammate reviews and approves the pull request, then moves the issue to _Testing_. Changes requested? It goes back to _In Progress_.
6. The tester switches to the branch, opens the site through Herd and follows the steps. Everything works? The issue moves to _Approved_.
7. Merge only when the issue is on _Approved_ and CI is green. Keep the merge commit.
8. Move the issue to **_Done_**: a merge into `develop` does not close it, because `main` is the default branch. The board then closes the issue.
9. Delete the branch.

> [!IMPORTANT]
> Nothing reaches `develop` without a review **and** a test, and nothing reaches `main` without going through `develop`.

## Releasing to main

When `develop` is worth releasing, for example before a demo or a hand-in, open one pull request from `develop` into `main` and merge it once CI is green. Issue forms and the pull request template are read from `main`, so changes to `.github/` only show up after a release.

## Working together on one branch

Pull with `git pull --rebase` before you push, push often, and never force-push a shared branch. The details are in [docs/branching.md](https://github.com/Richievdheij/tle-2/blob/develop/docs/branching.md#working-together-on-one-branch).
