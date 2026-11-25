# Werkwijze

Hoe een stuk werk van idee naar `develop` gaat.

## De statussen

De statussen op het bord zijn Engels, net als de rest van GitHub. Dit is wat ze betekenen:

```mermaid
flowchart LR
  B[Backlog] --> R[Ready for Development] --> P[In Progress] --> C[Code Review] --> T[Testing] --> A[Approved] --> D[Done]
  C -. wijzigingen gevraagd .-> P
  T -. probleem gevonden .-> P
```

| Status | Betekenis | Wie zet het hier |
|:--|:--|:--|
| **Backlog** | Nieuw en nog niet geaccepteerd. Elk nieuw item komt hier binnen | Automatisch zodra er een issue in tle-2 wordt aangemaakt |
| **Ready for Development** | Geaccepteerd: voldoet aan de _Definition of Ready_. Het veld _Sprint_ bepaalt wanneer het wordt opgepakt | Jullie samen, tijdens de refinement |
| **In Progress** | Wordt gebouwd op een `feature/`- of `fix/`-branch | Degene die het oppakt, of automatisch zodra er een pull request aan gekoppeld wordt |
| **Code Review** | De pull request naar `develop` staat open en je teamgenoot bekijkt de code | De bouwer, als de pull request klaar is voor review |
| **Testing** | De code review is goedgekeurd en de tester controleert de acceptatiecriteria op de branch | De reviewer, nadat hij de pull request heeft goedgekeurd |
| **Approved** | Getest en goedgekeurd, de pull request mag gemerged worden | De tester |
| **Done** | Gemerged in `develop` en voldoet aan de _Definition of Done_ | De bouwer, direct na het mergen. De issue sluit dan vanzelf |

> [!NOTE]
> **Backlog** is de inbox: alles wat misschien gedaan wordt. Een item naar **Ready for Development** zetten is het moment dat het geaccepteerd wordt. Bij de sprintplanning vul je de _Sprint_ in, en daarmee bepaal je wanneer.

> [!IMPORTANT]
> Testen gebeurt op de **feature-branch**, vóór het mergen. Schakel over naar de branch, de git hooks draaien dan `make update`, en open de site via Herd (`make status` laat de URL zien). Alleen werk dat op _Approved_ staat wordt gemerged in `develop`, en direct daarna zet je de issue op _Done_. Vindt de tester een probleem? Dan gaat het item terug naar _In Progress_, met een comment waarin staat wat er misgaat.

> [!TIP]
> Zit je vast? Zet het item **niet** terug. Laat de status staan, voeg het label `blocked` toe en schrijf in een comment **wat** of **wie** het kan oplossen.

### Wie reviewt en wie test

Wie iets bouwt, reviewt en test zijn eigen werk nooit. Met twee mensen betekent dat: de één bouwt, de ander reviewt **en** test. In de pull request template staat een stuk _How to test it_, zodat de tester weet wat hij moet controleren zonder het te hoeven vragen.

## Van develop naar main

_Done_ betekent dat het werk in `develop` zit. `main` is de laatste release en werkt altijd. Is `develop` het waard om uit te brengen, bijvoorbeeld voor een demo of een inlevermoment, dan gaat `develop` in één pull request naar `main`. Het hele branchmodel staat in [docs/branching.md](https://github.com/Richievdheij/tle-2/blob/develop/docs/branching.md) (Engels).

## Automatiseringen

Deze gaan vanzelf op het bord:

| Wanneer | Dan |
|:--|:--|
| Er wordt een open issue in tle-2 aangemaakt | Het komt op het bord, met status `Backlog` |
| Een pull request wordt aan een issue gekoppeld | De status wordt `In Progress` |
| Een issue wordt gesloten | De status wordt `Done` |
| De status wordt `Done` | De issue wordt gesloten |
| Een item wordt heropend | De status wordt `Backlog` |
| Er wordt een sub-issue aangemaakt | Die komt ook op het bord |
| Een item is twee weken gesloten | Het wordt gearchiveerd |

> [!WARNING]
> `main` is de default branch van tle-2, en GitHub sluit een issue via `Closes #12` alleen als een pull request in de **default** branch wordt gemerged. Een merge in `develop` sluit de issue dus **niet** en verplaatst de kaart ook niet. Zet hem na het mergen zelf op _Done_, dan sluit de issue automatisch. Schrijf `Closes #12` er wel bij: zo wordt de pull request aan de issue gekoppeld.

> [!NOTE]
> Het bord heeft ook _Code review approved_ (naar `Testing`) en _Code changes requested_ (naar `In Progress`). GitHub voert die alleen uit op kaarten van **pull requests**. Op het bord staan **issues**, dus die verschuif je zelf tussen _Code Review_, _Testing_ en _Approved_.

## Definition of Ready

Een item mag naar **Ready for Development** als:

- [ ] Het **doel** in één zin duidelijk is, ook voor iemand buiten het project
- [ ] Er **acceptatiecriteria** zijn, of stappen waarmee je kunt checken of het klaar is
- [ ] Het ontwerp in Figma staat, als het om een pagina of component gaat
- [ ] **Story Points**, **Priority** en **MoSCoW** zijn ingevuld
- [ ] Het **5 story points of minder** is, zodat het in één sprint van een week past; alles wat groter is, splits je eerst op in sub-issues
- [ ] Niets het blokkeert

## Definition of Done

Een item mag naar **Done** als:

- [ ] Elk acceptatiecriterium is afgevinkt
- [ ] De code in een pull request is gereviewd en goedgekeurd door je teamgenoot
- [ ] Het **vóór** het mergen op de branch is getest tegen de acceptatiecriteria
- [ ] `make verify` slaagt en CI groen is
- [ ] Zichtbare tekst Engels is en via `__('…')` loopt
- [ ] Het klopt met de TLE2 Styleguide: tokens en Blade components, geen losse waarden
- [ ] Het in `develop` is gemerged
- [ ] De README, `docs/` of de ERD zijn bijgewerkt waar nodig (`make erd` na een migration)
- [ ] Er geen wachtwoorden of persoonsgegevens in de code of commits terecht zijn gekomen

## Ritme

Een sprint duurt **één week** en begint op maandag.

| Moment | Wat je doet |
|:--|:--|
| **Sprintplanning**, maandag | Kijk naar het gemiddelde van _Velocity per Sprint_ onder Insights. Pak ongeveer zoveel story points uit _Ready for Development_ en vul bij die items het veld _Sprint_ in |
| **Elke werkdag** | Open het _Sprint Board_ en werk van rechts naar links: merge wat op _Approved_ staat, test wat in _Testing_ staat, review wat in _Code Review_ staat, ga verder met _In Progress_, en pak pas daarna iets nieuws uit _Ready for Development_ |
| **Refinement**, één keer per sprint | Loop alles op _Backlog_ door: geef story points, vul acceptatiecriteria aan, zet wat aan de Definition of Ready voldoet op _Ready for Development_ (geaccepteerd), sluit wat niet meer nodig is en zet de rest op volgorde |
| **Einde van de sprint**, vrijdag | Sprint review: bekijk wat naar _Done_ is gegaan en beslis of `develop` naar `main` gaat. Retrospective: spreek één ding af dat beter kan. Zet wat niet af is in de volgende sprint |
