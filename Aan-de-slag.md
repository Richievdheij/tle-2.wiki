# Aan de slag

Van een nieuwe laptop naar je eerste issue op het bord.

## 1. Zorg dat je toegang hebt

| Wat | Hoe |
|:--|:--|
| **Repository** | Collaborator op [Richievdheij/tle-2](https://github.com/Richievdheij/tle-2) |
| **Projectbord** | Collaborator met **Write**-rechten op het [OceanCleanse-bord](https://github.com/users/Richievdheij/projects/6), zodat je kaarten kunt verschuiven |
| **Figma** | Toegang tot de OceanCleanse Styleguide en de paginaontwerpen |

## 2. Draai het lokaal

Clone de repository in je Herd-map en draai één commando:

```shell
git clone https://github.com/Richievdheij/tle-2.git
cd tle-2
composer run setup
```

Dat installeert alles, maakt `.env` en de MySQL-database `tle_2` aan, bouwt de CSS en zet de git hooks aan. Aan het eind staat de URL die je opent, meestal `https://tle-2.test`. Inloggen doe je met `test@example.com` / `password`.

Je hebt PHP 8.4, Node 24 en MySQL 8.4 nodig. De dagelijkse commando's en wat je doet als er iets raar uitziet, staan in de [README](https://github.com/Richievdheij/tle-2/blob/develop/README.md).

## 3. Je eerste issue

1. Open het _Sprint Board_ en pak een item uit _Ready for Development_. Staat daar niets? Dan is er voor deze sprint niets meer geaccepteerd: bespreek samen welk item uit _Backlog_ als volgende geaccepteerd en ingepland wordt.
2. Wijs het aan jezelf toe en zet het op _In Progress_.
3. `git switch develop && git pull`, daarna `git switch -c feature/<issue>`, met het nummer van je issue, bijvoorbeeld `feature/12`.
4. Bouw het. Zichtbare tekst schrijf je gewoon in het Engels, styling met de tokens en Blade components van de OceanCleanse Styleguide.
5. Push je branch, open een pull request naar `develop` en ga verder volgens [[Afspraken voor Git#pull-requests]].

