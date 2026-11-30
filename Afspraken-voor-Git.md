# Afspraken voor Git

De afspraken voor branches, commits en pull requests in tle-2. Het branchmodel zelf, en waarom het zo is, staat in [docs/branching.md](https://github.com/Richievdheij/tle-2/blob/develop/docs/branching.md) (Engels). Deze pagina is de korte versie, plus hoe het samenhangt met het bord.

## Branches

**Niemand commit op `main`.** `main` is de laatste release en werkt altijd, in `develop` komt het afgemaakte werk samen, en elke issue krijgt een eigen branch vanaf `develop`.

| Branch | Gemaakt vanaf | Gemerged in | Voorbeeld |
|:--|:--|:--|:--|
| `feature/<issue>` | `develop` | `develop` | `feature/12` |
| `fix/<issue>` | `develop` | `develop` | `fix/27` |
| `hotfix/<issue>` | `main` | `main` **en** `develop` | `hotfix/31` |

Na de slash komt het nummer van de issue, zonder `#`. Zo zie je aan elke branch meteen bij welke kaart hij hoort. Houd een branch zo klein dat hij binnen een paar dagen gemerged kan worden.

```shell
git switch develop && git pull
git switch -c feature/12
```

## Commits

`type(scope): subject`, in het Engels: kleine letters, gebiedende wijs, geen punt aan het eind, hooguit 90 tekens. Daarna een lege regel en **waarom**, want wat er veranderd is zie je al in de code. De template in [.gitmessage](https://github.com/Richievdheij/tle-2/blob/develop/.gitmessage) laat dit in je editor zien.

```text
feat(events): let guests sign up without an account
fix(donations): count only paid donations in the total
docs(erd): add the role column to the planned model
chore(deps): update vite to patch a security advisory
```

| Type | Wanneer |
|:--|:--|
| `feat` | Nieuwe functionaliteit |
| `fix` | Een bug oplossen |
| `docs` | Alleen documentatie |
| `style` | Opmaak, de code doet niets anders |
| `refactor` | Code anders opzetten zonder dat het gedrag verandert |
| `perf` | Sneller, zelfde gedrag |
| `test` | Tests toevoegen of repareren |
| `build` / `ci` | De build of de CI-workflow |
| `chore` | Tools, dependencies, configuratie |
| `revert` | Een eerdere commit terugdraaien |

> [!NOTE]
> De commit-msg hook en `composer commit-messages` **waarschuwen** bij een bericht dat anders geschreven is, maar blokkeren het nooit. Er komt geen `Co-authored-by`-regel van een AI-tool in: de ontwikkelaar is altijd de auteur van elke commit.

## Voordat je pusht

```shell
composer verify
```

De pre-push hook draait dit ook automatisch. Een rode check noemt het commando dat het oplost, meestal `composer format`. Zet een check nooit uit; los het op in de code of in de regel. De checks en de redenen erachter staan in [docs/toolchain.md](https://github.com/Richievdheij/tle-2/blob/develop/docs/toolchain.md) (Engels).

## Pull requests

1. Push de branch en open een pull request naar **`develop`**, nooit naar `main`. Open hem vroeg als **draft** als je feedback wilt.
2. Vul de template in, ook de **stappen voor de tester** en **AI usage** (welke tool en waarvoor, of _None_), en schrijf het issuenummer erbij (`#<issue>`). Koppel de pull request daarna **met de hand** aan de issue: rechts in de pull request, onder **Development**, kies je de issue. `Closes #` doet dat niet, omdat de pull request naar `develop` gaat en niet naar `main`.
3. Houd hem klein: één issue, één pull request.
4. Klaar? Zet hem op **Ready for review** en zet de issue op _Code Review_.
5. **@CaspervGameren** staat er standaard op als reviewer. Minstens één teamgenoot moet de pull request goedkeuren, anders kan hij niet gemerged worden. Wie goedkeurt, zet de issue op _Testing_. Wijzigingen nodig? Dan gaat hij terug naar _In Progress_.
6. De tester schakelt over naar de branch, opent de site via Herd en volgt de stappen. Werkt alles? Dan gaat de issue naar _Approved_.
7. Merge pas als de issue op _Approved_ staat. Houd de merge commit.
8. Zet de issue zelf op **_Done_**, want een merge in `develop` sluit hem niet.
9. Verwijder de branch.

> [!IMPORTANT]
> Niets komt in `develop` zonder review **en** test, en niets komt in `main` zonder eerst door `develop` te gaan.

## Releasen naar main

Is `develop` het waard om uit te brengen, bijvoorbeeld voor een demo of een inlevermoment, open dan één pull request van `develop` naar `main` en merge die als CI groen is. Alleen deze pull request draait de checks van CI; naar `develop` doet de pre-push hook dat met `composer verify`. GitHub leest de issue forms en de pull request template uit `main`, dus wijzigingen in `.github/` zie je pas na een release.

## Samen op één branch

Pull met `git pull --rebase` voordat je pusht, push vaak, en force-push nooit op een branch die je deelt. De details staan in [docs/branching.md](https://github.com/Richievdheij/tle-2/blob/develop/docs/branching.md#working-together-on-one-branch).
