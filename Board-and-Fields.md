# Board and Fields

The [TLE2 board](https://github.com/users/Richievdheij/projects/6) holds every issue of [tle-2](https://github.com/Richievdheij/tle-2). It is a copy of the [Project Board · Template](https://github.com/users/Richievdheij/projects/5), so it has the same fields and views as every other project.

## Fields

| Field | Values | Use it for |
|:--|:--|:--|
| **Status** | Backlog · Ready for Development · In Progress · Code Review · Testing · Approved · Done | Where the item is in the [[Workflow]] |
| **Story Points** | `1` · `2` · `3` · `5` · `8` · `13` | Estimate before planning it in a sprint |
| **Priority** | `P0 Critical` · `P1 High` · `P2 Medium` · `P3 Low` | Order of work: how urgent it is |
| **MoSCoW** | `Must Have` · `Should Have` · `Could Have` · `Won't Have` | Scope: how important it is for the release |
| **Sprint** | Two-week sprints, starting on Monday | When it is planned |
| **Start Date** / **Target Date** | Date | Places epics and features on the roadmap |

### Story Points

Story points estimate **effort, complexity and uncertainty together**, compared to other items. They are not hours. Estimate by comparing: "is this bigger or smaller than that login form we did?"

| Points | Rough feel |
|:--|:--|
| **`1`** | Tiny and fully clear, like a text change |
| **`2`** | Small, one place in the code |
| **`3`** | A normal piece of work, a few parts |
| **`5`** | Bigger, several parts or some unknowns |
| **`8`** | Large, many parts or clear risks. The maximum for one sprint item |
| **`13`** | Too big: **split it up** before it moves to _Ready for Development_ |

Estimate together during refinement, so both of you agree on what a `3` is. Epics get no story points of their own; their sub-issues do. The _Sprint Board_ and _Sprint Planning_ views show the total per column or sprint, and _Velocity per Sprint_ shows how many points were finished per sprint. That average is what you plan in the next sprint.

### Priority

| Value | Meaning | Response |
|:--|:--|:--|
| **`P0 Critical`** | Something is broken in production or a deadline is at risk | Drop everything, same day |
| **`P1 High`** | Needed soon | Current or next sprint |
| **`P2 Medium`** | Important | When there is room in a sprint |
| **`P3 Low`** | Nice to have | Only when everything else is done |

### MoSCoW

_Priority_ says **when**, _MoSCoW_ says **whether** it is needed for the release.

| Value | Meaning |
|:--|:--|
| **`Must Have`** | Without it the release fails. Non-negotiable |
| **`Should Have`** | Important and expected, but the release still works without it |
| **`Could Have`** | Nice to have, only if time allows |
| **`Won't Have`** | Agreed to leave out of this release, kept for later |

## Views

| View | Layout | Shows |
|:--|:--|:--|
| **Product Backlog** | Table | Everything not done, grouped by MoSCoW, sorted by priority, with sub-issues nested and the story point total |
| **Sprint Board** | Board | The current sprint in columns per status, with story points per column |
| **Roadmap** | Roadmap | Epics and features between _Start Date_ and _Target Date_, for example the pages up to a hand-in |
| **My Work** | Table | Items assigned to you that are not done, grouped by status |
| **Sprint Planning** | Table | Everything not done, grouped per sprint with the story point total |

## Insights

| Chart | Shows |
|:--|:--|
| **Velocity per Sprint** | Story points finished per sprint. Plan the next sprint on the average |
| **Sprint Burn-up** | Story points in the current sprint over time, per status |
| **Current Sprint by Status** | Where the story points of the current sprint are right now |

## Labels

Labels describe **what kind** of work it is; fields describe **where it stands**. The issue forms add the type label automatically. GitHub's default labels (`bug`, `documentation`, `enhancement`, `question`) still exist, but use the `type: …` labels instead.

| Label | Meaning |
|:--|:--|
| `type: epic` | A large goal, broken down into sub-issues |
| `type: feature` | New functionality for the user |
| `type: task` | Concrete, well-scoped piece of work |
| `type: bug` | Something does not work as intended |
| `type: research` | Investigation or decision, with a timebox |
| `type: docs` | Documentation, report or guide |
| `accessibility` | A barrier for people with disabilities |
| `blocked` | Cannot move forward, the latest comment says why |
| `needs info` | Waiting for information from the reporter |
| `good first issue` / `help wanted` | Good for newcomers / extra hands welcome |
| `duplicate` / `invalid` / `wontfix` | Closed without doing the work, with the reason |

## Useful filters

Type these in the filter bar of any view:

```text
assignee:@me sprint:@current                     my work this sprint
label:blocked                                    everything that is stuck
priority:"P0 Critical","P1 High" -status:Done    high priority and still open
moscow:"Must Have" -status:Done                  must haves that are still open
label:"type: bug" -status:Done                   open bugs
no:assignee status:"Ready for Development"       ready to pick up, nobody on it yet
no:story-points -status:Done                     still needs an estimate
sprint:@next                                     planned for the next sprint
```
