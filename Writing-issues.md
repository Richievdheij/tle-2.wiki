# Writing issues

Write issues in tle-2 in **English**, like the platform and the issue forms. Keep them short and easy to scan: within a few seconds you should see what it is about and when it is done.

## Choose the right form

| Form | Use it for | Style of the title | Example |
|:--|:--|:--|:--|
| 🧱 **Epic** | A goal of a few weeks, divided into sub-issues | The outcome as a noun | _Event registration_ |
| ✨ **User story** | New functionality for the user | What the user can do | _Sign up for an event without an account_ |
| 🔧 **Task** | Concrete work without direct value for the user, with a fixed **owner** and **deadline** | Starts with a verb | _Add the events migration_ |
| 🐞 **Bug** | Something works differently than intended | What goes wrong, and where | _Donation total counts pending payments_ |
| 🔍 **Research** | A question you answer within a fixed amount of time | The question or the subject | _Choose a payment provider for donations_ |
| 📝 **Docs** | Documentation, report or manual | What is described | _Describe the roles in the ERD_ |

No `[BUG]` or `Feature:` in front of the title: the label already says that.

## Formatting rules

| Formatting | Use it for | Example |
|:--|:--|:--|
| **Bold** | The one thing nobody may miss: a decision or a hard requirement | Must be live **before Friday** |
| _Italic_ | Names of buttons and screens, statuses and terms | Move it to _Code Review_ |
| `Code` | Anything you type or copy literally: commands, file names, values | Run `composer test` |
| Code block | More than one line of code, logs or config, **always** with the language | ` ```shell ` |

### Lists

- **Checklists** (`- [ ]`) for anything you tick off. GitHub shows the progress on the issue.
- **Numbered lists** (`1.`) when the order matters, such as the steps to reproduce a bug.
- **Bullets** (`-`) for the rest.

Write acceptance criteria as _Given · When · Then_:

```markdown
- [ ] Given an event is full, when I open it, then I see _Full_ and cannot sign up
```

## Designs

An issue about a page or component links to the frame in Figma, not to a screenshot of it: the frame stays up to date, a screenshot does not. Name the Blade component if it already exists (`<x-button>`, `<x-action-card>`), so that nobody builds it twice.

## Linking

| Write | Effect |
|:--|:--|
| `#12` | Links to issue or pull request 12 |
| `@login` | Sends that person a notification, so only when it is needed |
