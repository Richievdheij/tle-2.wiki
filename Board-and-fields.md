# Board and fields

The [OceanCleanse board](https://github.com/users/Richievdheij/projects/6) holds every issue of [tle-2](https://github.com/Richievdheij/tle-2). This page explains what the names on the board mean.

## Fields

| Field | Values | What for |
|:--|:--|:--|
| **Status** | Backlog · Ready for Development · In Progress · Code Review · Testing · Approved · Done | Where the item is in the [[Way of working]] |
| **Story Points** | `1` · `2` · `3` · `5` · `8` · `13` | Estimate, made before you put it in a sprint |
| **Priority** | `P0 Critical` · `P1 High` · `P2 Medium` · `P3 Low` | Order of work: how urgent it is |
| **MoSCoW** | `Must Have` · `Should Have` · `Could Have` · `Won't Have` | Scope: how important it is for the delivery |
| **Sprint** | One-week sprints, starting on Monday | When it is planned |
| **Start Date** / **Target Date** | Date | Puts epics and features on the roadmap |

### Story Points

Story points estimate **how much work, how complex and how uncertain** something is, compared to other items. They are not hours. You estimate by comparing: "is this bigger or smaller than last week's login form?"

| Points | Roughly |
|:--|:--|
| **`1`** | Very small and completely clear, such as changing a text |
| **`2`** | Small, one place in the code |
| **`3`** | A normal piece of work, a few parts |
| **`5`** | Bigger, several parts or a few uncertainties. The maximum for one item in a one-week sprint |
| **`8`** | Too big for one sprint: **split it up** into sub-issues |
| **`13`** | Far too big: split it up first, or look into it first (a _Research_ issue) |

Estimate together during the refinement, so that you agree on what a `3` is. Epics get no story points themselves, their sub-issues do. The views _Sprint Board_ and _Sprint Planning_ show the total per column or sprint, and _Velocity per Sprint_ shows how many points were finished per sprint. Plan that average for the next sprint.

### Priority

| Value | Meaning | Response |
|:--|:--|:--|
| **`P0 Critical`** | Something is broken or a deadline is at risk | Drop everything, the same day |
| **`P1 High`** | Needed soon | This sprint or the next |
| **`P2 Medium`** | Important | When there is room in a sprint |
| **`P3 Low`** | Nice to have | Only when the rest is done |

### MoSCoW

_Priority_ says **when**, _MoSCoW_ says **whether** it is needed for the delivery.

| Value | Meaning |
|:--|:--|
| **`Must Have`** | Without this the delivery fails. Not negotiable |
| **`Should Have`** | Important and expected, but the delivery works without it |
| **`Could Have`** | Nice to have, only if there is time left |
| **`Won't Have`** | Agreed that it is not included this time, kept for later |

## Views

| View | Layout | Shows |
|:--|:--|:--|
| **Product Backlog** | Table | Everything that is not finished, grouped by MoSCoW, sorted by priority, with sub-issues below and the total story points |
| **Sprint Board** | Board | The current sprint in columns per status, with story points per column |
| **Roadmap** | Timeline | Epics and features between _Start Date_ and _Target Date_, for example the pages up to a deadline |
| **My Work** | Table | What is assigned to you and not finished, grouped by status |
| **Sprint Planning** | Table | Everything that is not finished, per sprint, with the total story points |

## Insights

| Chart | Shows |
|:--|:--|
| **Velocity per Sprint** | How many story points were finished per sprint. Plan the next sprint on the average |
| **Sprint Burn-up** | The story points of the current sprint over time, per status |
| **Current Sprint by Status** | Where the story points of the current sprint are now |

## Labels

Labels say **what kind** of work it is; fields say **where it stands**. The issue forms add the type label automatically.

| Label | Meaning |
|:--|:--|
| `type: epic` | A large goal, divided into sub-issues |
| `type: feature` | New functionality for the user |
| `type: task` | A concrete, well-defined piece of work |
| `type: bug` | Something does not work as intended |
| `type: research` | Looking into or deciding something, in a fixed amount of time |
| `type: docs` | Documentation, report or manual |
| `accessibility` | Something that affects people with a disability |
| `blocked` | Cannot continue, the last comment says why |
| `needs info` | Waiting for information from the person who reported it |
| `duplicate` / `invalid` / `wontfix` | Closed without doing the work, with the reason |

## Useful filters

Type these in the filter bar of a view:

```text
assignee:@me sprint:@current                     my work this sprint
label:blocked                                    everything that is stuck
no:assignee status:"Ready for Development"       ready to pick up, nobody on it yet
no:story-points -status:Done                     still needs an estimate
```
