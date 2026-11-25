# Bord en velden

Op het [TLE2-bord](https://github.com/users/Richievdheij/projects/6) staat elke issue van [tle-2](https://github.com/Richievdheij/tle-2). Het bord is een kopie van het [Project Board · Template](https://github.com/users/Richievdheij/projects/5), dus het heeft dezelfde velden en views als elk ander project. De namen op het bord zijn Engels; hieronder staat wat ze betekenen.

## Velden

| Veld | Waarden | Waarvoor |
|:--|:--|:--|
| **Status** | Backlog · Ready for Development · In Progress · Code Review · Testing · Approved · Done | Waar het item staat in de [[Werkwijze]] |
| **Story Points** | `1` · `2` · `3` · `5` · `8` · `13` | Inschatting, vóórdat je het in een sprint zet |
| **Priority** | `P0 Critical` · `P1 High` · `P2 Medium` · `P3 Low` | Volgorde van werken: hoe dringend het is |
| **MoSCoW** | `Must Have` · `Should Have` · `Could Have` · `Won't Have` | Scope: hoe belangrijk het is voor de oplevering |
| **Sprint** | Sprints van één week, vanaf maandag | Wanneer het gepland is |
| **Start Date** / **Target Date** | Datum | Zet epics en features op de roadmap |

### Story Points

Story points schatten **hoeveel werk, hoe ingewikkeld en hoe onzeker** iets is, vergeleken met andere items. Het zijn geen uren. Je schat door te vergelijken: "is dit groter of kleiner dan dat inlogformulier van vorige week?"

| Punten | Ongeveer |
|:--|:--|
| **`1`** | Heel klein en helemaal duidelijk, zoals een tekst aanpassen |
| **`2`** | Klein, één plek in de code |
| **`3`** | Een normaal stuk werk, een paar onderdelen |
| **`5`** | Groter, meerdere onderdelen of een paar onzekerheden. Het maximum voor één item in een sprint van een week |
| **`8`** | Te groot voor één sprint: **splits het op** in sub-issues |
| **`13`** | Veel te groot: eerst opsplitsen of eerst uitzoeken (een _Research_-issue) |

Schat samen tijdens de refinement, zodat jullie het eens zijn over wat een `3` is. Epics krijgen zelf geen story points, hun sub-issues wel. De views _Sprint Board_ en _Sprint Planning_ laten het totaal per kolom of sprint zien, en _Velocity per Sprint_ laat zien hoeveel punten er per sprint af zijn gekomen. Dat gemiddelde plan je in de volgende sprint.

### Priority

| Waarde | Betekenis | Reactie |
|:--|:--|:--|
| **`P0 Critical`** | Iets is kapot of een deadline komt in gevaar | Alles laten vallen, dezelfde dag |
| **`P1 High`** | Is snel nodig | Deze of volgende sprint |
| **`P2 Medium`** | Belangrijk | Als er ruimte is in een sprint |
| **`P3 Low`** | Leuk om te hebben | Pas als de rest af is |

### MoSCoW

_Priority_ zegt **wanneer**, _MoSCoW_ zegt **of** het nodig is voor de oplevering.

| Waarde | Betekenis |
|:--|:--|
| **`Must Have`** | Zonder dit mislukt de oplevering. Daar valt niet over te onderhandelen |
| **`Should Have`** | Belangrijk en verwacht, maar de oplevering werkt ook zonder |
| **`Could Have`** | Leuk om te hebben, alleen als er tijd over is |
| **`Won't Have`** | Afgesproken dat het er deze keer niet in komt, bewaard voor later |

## Views

| View | Weergave | Laat zien |
|:--|:--|:--|
| **Product Backlog** | Tabel | Alles wat nog niet af is, gegroepeerd op MoSCoW, gesorteerd op priority, met sub-issues eronder en het totaal aan story points |
| **Sprint Board** | Bord | De huidige sprint in kolommen per status, met story points per kolom |
| **Roadmap** | Tijdlijn | Epics en features tussen _Start Date_ en _Target Date_, bijvoorbeeld de pagina's tot een inlevermoment |
| **My Work** | Tabel | Wat aan jou is toegewezen en nog niet af is, gegroepeerd op status |
| **Sprint Planning** | Tabel | Alles wat nog niet af is, per sprint, met het totaal aan story points |

## Insights

| Grafiek | Laat zien |
|:--|:--|
| **Velocity per Sprint** | Hoeveel story points er per sprint af zijn gekomen. Plan de volgende sprint op het gemiddelde |
| **Sprint Burn-up** | De story points van de huidige sprint door de tijd heen, per status |
| **Current Sprint by Status** | Waar de story points van de huidige sprint nu staan |

## Labels

Labels zeggen **wat voor soort** werk het is; velden zeggen **waar het staat**. De issue forms zetten het type-label er automatisch op. De standaardlabels van GitHub (`bug`, `documentation`, `enhancement`, `question`) bestaan nog, maar gebruik de `type: …`-labels.

| Label | Betekenis |
|:--|:--|
| `type: epic` | Een groot doel, opgedeeld in sub-issues |
| `type: feature` | Nieuwe functionaliteit voor de gebruiker |
| `type: task` | Een concreet, afgebakend stuk werk |
| `type: bug` | Iets werkt niet zoals bedoeld |
| `type: research` | Iets uitzoeken of beslissen, met een vaste tijd |
| `type: docs` | Documentatie, verslag of handleiding |
| `accessibility` | Iets waar mensen met een beperking last van hebben |
| `blocked` | Kan niet verder, in de laatste comment staat waarom |
| `needs info` | Wacht op informatie van degene die het meldde |
| `good first issue` / `help wanted` | Geschikt om mee te beginnen / extra hulp welkom |
| `duplicate` / `invalid` / `wontfix` | Gesloten zonder het werk te doen, met de reden erbij |

## Handige filters

Typ deze in de filterbalk van een view:

```text
assignee:@me sprint:@current                     mijn werk deze sprint
label:blocked                                    alles wat vastzit
priority:"P0 Critical","P1 High" -status:Done    hoge priority en nog open
moscow:"Must Have" -status:Done                  must haves die nog open staan
label:"type: bug" -status:Done                   open bugs
no:assignee status:"Ready for Development"       klaar om op te pakken, nog niemand op
no:story-points -status:Done                     moet nog geschat worden
sprint:@next                                     gepland voor volgende sprint
```
