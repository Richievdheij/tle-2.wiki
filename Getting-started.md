# Getting started

From a new laptop to your first issue on the board.

## 1. Make sure you have access

| What | How |
|:--|:--|
| **Repository** | Collaborator on [Richievdheij/tle-2](https://github.com/Richievdheij/tle-2) |
| **Project board** | Collaborator with **Write** access to the [OceanCleanse board](https://github.com/users/Richievdheij/projects/6), so you can move cards |
| **Figma** | Access to the OceanCleanse Styleguide and the page designs |

## 2. Run it locally

Clone the repository into your Herd folder and run one command:

```shell
git clone https://github.com/Richievdheij/tle-2.git
cd tle-2
composer run setup
```

This installs everything, creates `.env` and the MySQL database `tle_2`, and builds the CSS. At the end it shows the URL to open, usually `https://tle-2.test`. Log in with `test@example.com` / `password`.

You need PHP 8.4, Node 24 and MySQL 8.4. The everyday commands, and what to do when something looks off, are in the [README](https://github.com/Richievdheij/tle-2/blob/develop/README.md).

## 3. Your first issue

1. Open the _Sprint Board_ and pick an item from _Ready for Development_. Is it empty? Then nothing else has been accepted for this sprint: decide together which item from _Backlog_ is accepted and planned next.
2. Assign it to yourself and move it to _In Progress_.
3. `git switch develop && git pull`, then `git switch -c feature/<issue>`, with the number of your issue, for example `feature/12`.
4. Build it. Write visible text in English, and style it with the tokens and Blade components of the OceanCleanse Styleguide.
5. Push your branch, open a pull request into `develop` and continue with [[Git agreements#pull-requests]].
