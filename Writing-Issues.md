# Writing Issues

An issue is read far more often than it is written, usually by someone who was not there. Issues in tle-2 are written in **English**, like the platform itself. Formatting exists to make it **scannable**: in three seconds you see what it is about, what "done" means and what to watch out for.

## Choose the right form

| Form | Use it for | Title style | Example |
|:--|:--|:--|:--|
| 🧱 **Epic** | A goal spanning weeks, split into sub-issues | Outcome as a noun | _Event registration_ |
| ✨ **Feature** | New functionality, as a user story | What the user can do | _Sign up for an event without an account_ |
| 🔧 **Task** | Concrete work without direct user value | Starts with a verb | _Add the events migration_ |
| 🐞 **Bug** | Something works differently than intended | What breaks, and where | _Donation total counts pending payments_ |
| 🔍 **Research** | A question to answer within a timebox | The question or topic | _Choose a payment provider for donations_ |
| 📝 **Docs** | Documentation, report or guide | What is documented | _Describe the roles in the ERD_ |

No `[BUG]` or `Feature:` prefixes in titles: the label already says it.

## Formatting rules

| Formatting | Use it for | Example |
|:--|:--|:--|
| **Bold** | The one thing nobody may miss: a decision, a hard requirement | Must be live **before Friday** |
| _Italic_ | Names of UI elements, statuses and terms | Move it to _Code Review_ |
| `Code` | Anything typed or copied literally: commands, file names, values | Run `make test` |
| Code block | More than one line of code, logs or config, **always** with a language | ` ```shell ` |
| <kbd>Key</kbd> | Keyboard shortcuts | <kbd>Cmd</kbd> + <kbd>K</kbd> |

> [!TIP]
> More than one bold phrase per paragraph means nothing stands out anymore.

### Alerts

GitHub renders five coloured callouts. Use **at most two** per issue.

```markdown
> [!NOTE]
> Background that is useful even when skimming.

> [!TIP]
> A better or faster way.

> [!IMPORTANT]
> Something required to succeed, like a timebox or a hard deadline.

> [!WARNING]
> A risk that needs attention.

> [!CAUTION]
> An action that can cause damage or cannot be undone.
```

### Lists

- **Checklists** (`- [ ]`) for anything you tick off. GitHub shows progress on the issue.
- **Numbered lists** (`1.`) when order matters, like reproduction steps.
- **Bullets** (`-`) for everything else.

Write acceptance criteria as _Given · When · Then_:

```markdown
- [ ] **Given** an event is full **when** I open it **then** I see _Full_ and cannot sign up
```

### Tables and collapsible sections

Use a **table** to compare options or list properties. Use a collapsible section for long logs or specs most readers do not need:

```markdown
<details>
<summary><b>Full log</b> (240 lines)</summary>

…

</details>
```

### Diagrams

A `mermaid` code block becomes a diagram:

```mermaid
flowchart LR
  Issue --> Branch --> PR --> Review --> Test --> develop
```

## Designs

A page or component issue links the frame in Figma, not a screenshot of it: the frame stays up to date, a screenshot does not. Name the Blade component when one exists (`<x-button>`, `<x-action-card>`), so nobody builds it twice.

## Linking

| Write | Effect |
|:--|:--|
| `#12` | Links issue or pull request 12 |
| `Closes #12` in a pull request | Links the pull request to issue 12, which moves the issue to _In Progress_. It does not close it on a merge into `develop`, see [[Workflow]] |
| `@login` | Notifies that person, so only when needed |
