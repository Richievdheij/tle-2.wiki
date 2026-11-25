# Workflow

How a piece of work travels from idea to `develop`.

## Status flow

```mermaid
flowchart LR
  B[Backlog] --> R[Ready for Development] --> P[In Progress] --> C[Code Review] --> T[Testing] --> A[Approved] --> D[Done]
  C -. changes requested .-> P
  T -. problem found .-> P
```

| Status | Meaning | Who moves it here |
|:--|:--|:--|
| **Backlog** | Accepted, not planned in a sprint yet | Automatic when an issue is created in tle-2 |
| **Ready for Development** | Meets the _Definition of Ready_ and is planned in a sprint | You, during sprint planning |
| **In Progress** | Actively being built on a `feature/` or `fix/` branch | The person who picks it up, or automatic when a pull request is linked |
| **Code Review** | Pull request into `develop` is open, the other teammate reviews the code | The developer, when the pull request is ready for review |
| **Testing** | Code review passed, the tester checks the acceptance criteria on the branch | The reviewer, after approving the pull request |
| **Approved** | Tested and accepted, the pull request may be merged | The tester |
| **Done** | Merged into `develop` and meets the _Definition of Done_ | The developer, right after merging. The issue then closes itself |

> [!IMPORTANT]
> Testing happens on the **feature branch**, before merging. Switch to the branch, the git hooks run `make update`, and open the site through Herd (`make status` shows the URL). Only work on _Approved_ gets merged into `develop`, and right after the merge you move the issue to _Done_. Does the tester find a problem? The item goes back to _In Progress_ with a comment that says what fails.

> [!TIP]
> Stuck? **Do not** move the item back. Keep its status, add the `blocked` label and write a comment with **what** or **who** unblocks it.

### Who reviews and who tests

The person who built it never reviews or tests their own work. With two people that means: one builds, the other reviews **and** tests. The pull request template has a _How to test it_ section, so the tester knows what to check without asking.

## From develop to main

_Done_ means the work is in `develop`. `main` is the last release and is always deployable. When `develop` is worth releasing, for example before a demo or a hand-in, `develop` is merged into `main` in one pull request. The full branching model is in [docs/branching.md](https://github.com/Richievdheij/tle-2/blob/develop/docs/branching.md).

## Automations

These run on the board without any action:

| When | Then |
|:--|:--|
| An open issue is created in tle-2 | It is added to the board, status `Backlog` |
| A pull request is linked to an issue | Status becomes `In Progress` |
| An issue is closed | Status becomes `Done` |
| Status is set to `Done` | The issue is closed |
| An item is reopened | Status becomes `Backlog` |
| A sub-issue is created | It is added to the board too |
| An item has been closed for two weeks | It is archived |

> [!WARNING]
> `main` is the default branch of tle-2, and GitHub only closes an issue through `Closes #12` when a pull request merges into the **default** branch. A merge into `develop` therefore does **not** close the issue or move the card. Move it to _Done_ yourself after merging; the issue closes automatically. `Closes #12` is still worth writing: it links the pull request to the issue.

> [!NOTE]
> The board also has _Code review approved_ (to `Testing`) and _Code changes requested_ (to `In Progress`). GitHub only runs these on **pull request** cards. The board tracks **issues**, so you move the issue between _Code Review_, _Testing_ and _Approved_ yourself.

## Definition of Ready

An item may move to **Ready for Development** when:

- [ ] The **goal** is clear in one sentence, also to someone outside the project
- [ ] There are **acceptance criteria** or steps to check "done" against
- [ ] The design is in Figma, if it is a page or component
- [ ] **Story Points**, **Priority** and **MoSCoW** are filled in
- [ ] It is **8 story points or less**; anything bigger is split into sub-issues first
- [ ] Nothing blocks the start
- [ ] It is planned in a **Sprint**

## Definition of Done

An item may move to **Done** when:

- [ ] Every acceptance criterion is checked
- [ ] Code is reviewed and approved in a pull request by the other teammate
- [ ] It is tested against the acceptance criteria on the branch, **before** merging
- [ ] `make verify` passes and CI is green
- [ ] Visible text is in English and goes through `__('…')`
- [ ] It matches the TLE2 Styleguide: tokens and Blade components, no raw values
- [ ] It is merged into `develop`
- [ ] README, `docs/` or the ERD are updated where needed (`make erd` after a migration)
- [ ] No secrets or personal data ended up in code or commits

## Rhythm

Sprints take two weeks and start on Monday.

| Moment | What you do |
|:--|:--|
| **Sprint planning**, first day of the sprint | Check the average of _Velocity per Sprint_ under Insights. Pick about that many story points from the _Product Backlog_, check the Definition of Ready, set the _Sprint_ field and move them to _Ready for Development_ |
| **Every working day** | Open the _Sprint Board_ and work from right to left: merge what is _Approved_, test what is in _Testing_, review what is in _Code Review_, continue _In Progress_, and only then pick something new from _Ready for Development_ |
| **Refinement**, once per sprint | Walk through the _Product Backlog_: close what is no longer relevant, add story points and acceptance criteria, re-prioritise the rest |
| **End of the sprint** | Sprint review: look at what moved to _Done_ and decide whether `develop` goes to `main`. Retrospective: agree on one thing to improve. Move unfinished work to the next sprint |
