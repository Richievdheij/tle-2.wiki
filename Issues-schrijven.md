# Issues schrijven

Een issue wordt veel vaker gelezen dan geschreven, meestal door iemand die er niet bij was. Opmaak is er om een issue **snel scanbaar** te maken: binnen drie seconden zie je waar het over gaat, wanneer het klaar is en waar je op moet letten. Issues in tle-2 schrijf je in het **Engels**, net als het platform en de issue forms.

## Kies het juiste formulier

| Formulier | Gebruik het voor | Stijl van de titel | Voorbeeld |
|:--|:--|:--|:--|
| 🧱 **Epic** | Een doel van een paar weken, opgedeeld in sub-issues | De uitkomst als zelfstandig naamwoord | _Event registration_ |
| ✨ **Feature** | Nieuwe functionaliteit, als user story | Wat de gebruiker kan doen | _Sign up for an event without an account_ |
| 🔧 **Task** | Concreet werk zonder directe waarde voor de gebruiker | Begint met een werkwoord | _Add the events migration_ |
| 🐞 **Bug** | Iets werkt anders dan bedoeld | Wat er misgaat, en waar | _Donation total counts pending payments_ |
| 🔍 **Research** | Een vraag die je binnen een vaste tijd beantwoordt | De vraag of het onderwerp | _Choose a payment provider for donations_ |
| 📝 **Docs** | Documentatie, verslag of handleiding | Wat er beschreven wordt | _Describe the roles in the ERD_ |

Geen `[BUG]` of `Feature:` voor de titel: het label zegt dat al.

## Opmaakregels

| Opmaak | Gebruik het voor | Voorbeeld |
|:--|:--|:--|
| **Vet** | Het ene ding dat niemand mag missen: een besluit of een harde eis | Must be live **before Friday** |
| _Cursief_ | Namen van knoppen en schermen, statussen en begrippen | Move it to _Code Review_ |
| `Code` | Alles wat je letterlijk typt of kopieert: commando's, bestandsnamen, waarden | Run `make test` |
| Codeblok | Meer dan één regel code, logs of config, **altijd** met de taal erbij | ` ```shell ` |
| <kbd>Toets</kbd> | Sneltoetsen | <kbd>Cmd</kbd> + <kbd>K</kbd> |

> [!TIP]
> Meer dan één vetgedrukt stuk per alinea betekent dat er niets meer opvalt.

### Meldingen

GitHub kent vijf gekleurde meldingen. Gebruik er **hooguit twee** per issue.

```markdown
> [!NOTE]
> Achtergrond die ook nuttig is als je snel leest.

> [!TIP]
> Een betere of snellere manier.

> [!IMPORTANT]
> Iets wat nodig is om te slagen, zoals een vaste tijd of een harde deadline.

> [!WARNING]
> Een risico waar je op moet letten.

> [!CAUTION]
> Een actie die schade kan doen of niet terug te draaien is.
```

### Lijsten

- **Checklists** (`- [ ]`) voor alles wat je afvinkt. GitHub laat de voortgang op de issue zien.
- **Genummerde lijsten** (`1.`) als de volgorde uitmaakt, zoals stappen om een bug na te doen.
- **Opsommingstekens** (`-`) voor de rest.

Schrijf acceptatiecriteria als _Given · When · Then_:

```markdown
- [ ] **Given** an event is full **when** I open it **then** I see _Full_ and cannot sign up
```

### Tabellen en inklapbare stukken

Gebruik een **tabel** om opties te vergelijken of eigenschappen op te sommen. Gebruik een inklapbaar stuk voor lange logs of specificaties die de meeste lezers niet nodig hebben:

```markdown
<details>
<summary><b>Full log</b> (240 lines)</summary>

…

</details>
```

### Diagrammen

Een `mermaid`-codeblok wordt een diagram:

```mermaid
flowchart LR
  Issue --> Branch --> PR --> Review --> Test --> develop
```

## Ontwerpen

Een issue over een pagina of component linkt naar het frame in Figma, niet naar een screenshot ervan: het frame blijft actueel, een screenshot niet. Noem de Blade component als die al bestaat (`<x-button>`, `<x-action-card>`), zodat niemand hem twee keer bouwt.

## Linken

| Schrijf | Effect |
|:--|:--|
| `#12` | Linkt naar issue of pull request 12 |
| `Closes #12` in een pull request | Koppelt de pull request aan issue 12, waardoor de issue op _In Progress_ komt. Bij een merge in `develop` sluit hij de issue níet, zie [[Werkwijze]] |
| `@login` | Stuurt die persoon een melding, dus alleen als het nodig is |
