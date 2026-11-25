# Getting Started

From a fresh laptop to your first issue on the board.

## 1. Get access

| What | How |
|:--|:--|
| **Repository** | Collaborator on [Richievdheij/tle-2](https://github.com/Richievdheij/tle-2) |
| **Project board** | Collaborator with **Write** access on the [TLE2 board](https://github.com/users/Richievdheij/projects/6), so you can move cards |
| **Figma** | Access to the TLE2 Styleguide and the page designs |

## 2. Run it locally

Clone the repository into your Herd folder and run one command:

```shell
git clone https://github.com/Richievdheij/tle-2.git
cd tle-2
composer run setup
```

That installs everything, creates `.env` and the MySQL database `tle_2`, builds the CSS and arms the git hooks. It ends with the URL to open, usually `https://tle-2.test`. Sign in with `test@example.com` / `password`.

The [README](https://github.com/Richievdheij/tle-2/blob/develop/README.md) has the requirements (PHP 8.4, Node 24, MySQL 8.4), the everyday commands and what to do when something looks wrong. On Windows, `make` needs WSL2; the `composer` and `php artisan` commands work without it.

## 3. Know where things live

| You need | Read |
|:--|:--|
| How work moves over the board | [[Workflow]] |
| What a field, view or label means | [[Board and Fields]] |
| How to write an issue | [[Writing Issues]] |
| Branches, commits and pull requests | [[Git Conventions]] |
| The data model | [docs/erd.md](https://github.com/Richievdheij/tle-2/blob/develop/docs/erd.md) |
| Why the toolchain works this way | [docs/toolchain.md](https://github.com/Richievdheij/tle-2/blob/develop/docs/toolchain.md) |
| Styling: tokens, SCSS layers, Blade components | [README › Styling](https://github.com/Richievdheij/tle-2/blob/develop/README.md#styling) |

## 4. Your first issue

1. Open the _Sprint Board_ and pick an item from _Ready for Development_. Nothing there? Ask in refinement which item from the _Product Backlog_ is next.
2. Assign yourself and move it to _In Progress_.
3. `git switch develop && git pull`, then `git switch -c feature/<short-name>`.
4. Build it. Visible text in English through `__('…')`, styling with the tokens and Blade components of the TLE2 Styleguide.
5. `make verify`, push, open a pull request into `develop` and follow [[Git Conventions#pull-requests]].

## Checklist

- [ ] Access to the repository, the board and Figma
- [ ] `composer run setup` ran and the site opens
- [ ] Signed in with the seeded account
- [ ] Read [[Workflow]] and [[Git Conventions]]
- [ ] First issue picked up from the board
