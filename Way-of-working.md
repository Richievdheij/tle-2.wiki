# Way of working

How a piece of work gets from idea to `develop`.

## The statuses

This is what the statuses on the board mean:

```mermaid
flowchart LR
  B[Backlog] --> R[Ready for Development] --> P[In Progress] --> C[Code Review] --> T[Testing] --> A[Approved] --> D[Done]
  C -. changes requested .-> P
  T -. problem found .-> P
```

| Status | Meaning | Who moves it here |
|:--|:--|:--|
| **Backlog** | New and not accepted yet. Every new item arrives here | Automatic, as soon as an issue is created in tle-2 |
| **Ready for Development** | Accepted: meets the _Definition of Ready_. The _Sprint_ field decides when it is picked up | The team together, during the refinement |
| **In Progress** | Being built on a `feature/` or `fix/` branch | Whoever picks it up |
| **Code Review** | The pull request into `develop` is open and two teammates look at the code; @CaspervGameren is a reviewer by default | The builder, when the pull request is ready for review |
| **Testing** | The code review is approved and the tester checks the acceptance criteria on the branch | The reviewer who gives the second approval |
| **Approved** | Tested and approved, the pull request may be merged | The tester |
| **Done** | Merged into `develop` and meets the _Definition of Done_ | The builder, right after merging. The issue then closes by itself |

> [!NOTE]
> **Backlog** is the inbox: everything that might get done. Moving an item to **Ready for Development** is the moment it is accepted. During the sprint planning you fill in the _Sprint_, and that decides when.

> [!IMPORTANT]
> Testing happens on the **feature branch**, before merging. Switch to the branch, run `composer run refresh`, and open the site through Herd (`composer site:status` shows the URL). Only work that is on _Approved_ is merged into `develop`, and right after that you move the issue to _Done_. Does the tester find a problem? Then the item goes back to _In Progress_, with a comment that says what goes wrong.

> [!TIP]
> Are you stuck? Do **not** move the item back. Leave the status, add the label `blocked` and write in a comment **what** or **who** can solve it.

### Who reviews and who tests

Whoever builds something never reviews or tests their own work; a teammate does that. What has to be tested is in the pull request under _How to test it_.

## Automations

These happen on the board by themselves:

| When | Then |
|:--|:--|
| An open issue is created in tle-2 | It is added to the board, with status `Backlog` |
| A pull request is linked to an issue by hand (under _Development_) | The status becomes `In Progress` |
| An issue is closed | The status becomes `Done` |
| The status becomes `Done` | The issue is closed |
| An item is reopened | The status becomes `Backlog` |
| A sub-issue is created | It is added to the board too |
| An item has been closed for two weeks | It is archived |

> [!WARNING]
> `main` is the default branch. Because of that, `Closes #12` does **not** link a pull request into `develop` to the issue, and a merge into `develop` does not close the issue either. Link the pull request by hand under _Development_, and move the issue to _Done_ yourself after merging; it then closes by itself.

## Definition of Ready

An item may go to **Ready for Development** when:

- [ ] The **goal** is clear in one sentence, also for someone outside the project
- [ ] There are **acceptance criteria**, or steps to check whether it is done
- [ ] The design is in Figma, if it is about a page or component
- [ ] **Story Points**, **Priority** and **MoSCoW** are filled in
- [ ] It is **5 story points or fewer**, so that it fits in a one-week sprint; split anything bigger into sub-issues first
- [ ] Nothing blocks it

## Definition of Done

> [!NOTE]
> This is a **temporary version**. It will be adjusted to what we agree on as a team.

An item may go to **Done** when:

**Functional**

- [ ] All acceptance criteria of the issue are met.
- [ ] It works on desktop and mobile.

**Code**

- [ ] The code went into `develop` through a pull request.
- [ ] There is no `dd()`, `dump()`, `console.log` or commented-out code left.
- [ ] There are no passwords, keys or personal data in the code.

**Review**

- [ ] At least two teammates reviewed and approved the pull request.

**Finishing**

- [ ] The docs and/or README are updated where needed.

## Rhythm

A sprint lasts **one week** and starts on Monday.

| Moment | What you do |
|:--|:--|
| **Sprint planning**, Monday | Look at the average of _Velocity per Sprint_ under Insights. Take roughly that many story points from _Ready for Development_ and fill in the _Sprint_ field of those items |
| **Every working day** | Open the _Sprint Board_ and work from right to left: merge what is on _Approved_, test what is in _Testing_, review what is in _Code Review_, continue with _In Progress_, and only then pick something new from _Ready for Development_ |
| **Refinement**, once per sprint | Go through everything on _Backlog_: give story points, complete the acceptance criteria, move what meets the Definition of Ready to _Ready for Development_ (accepted), close what is no longer needed and put the rest in order |
| **End of the sprint**, Friday | Sprint review: look at what went to _Done_ and decide whether `develop` goes into `main`. Retrospective: agree on one thing that can be better. Move what is not finished to the next sprint |
