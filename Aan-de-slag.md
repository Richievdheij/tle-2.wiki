# Aan de slag

Van een nieuwe laptop naar je eerste issue op het bord.

## 1. Zorg dat je toegang hebt

| Wat | Hoe |
|:--|:--|
| **Repository** | Collaborator op [Richievdheij/tle-2](https://github.com/Richievdheij/tle-2) |
| **Projectbord** | Collaborator met **Write**-rechten op het [TLE2-bord](https://github.com/users/Richievdheij/projects/6), zodat je kaarten kunt verschuiven |
| **Figma** | Toegang tot de TLE2 Styleguide en de paginaontwerpen |

## 2. Draai het lokaal

Clone de repository in je Herd-map en draai één commando:

```shell
git clone https://github.com/Richievdheij/tle-2.git
cd tle-2
composer run setup
```

Dat installeert alles, maakt `.env` en de MySQL-database `tle_2` aan, bouwt de CSS en zet de git hooks aan. Aan het eind staat de URL die je opent, meestal `https://tle-2.test`. Inloggen doe je met `test@example.com` / `password`.

In de [README](https://github.com/Richievdheij/tle-2/blob/develop/README.md) staan de eisen (PHP 8.4, Node 24, MySQL 8.4), de dagelijkse commando's en wat je doet als er iets raar uitziet. Op Windows heeft `make` WSL2 nodig; de commando's met `composer` en `php artisan` werken ook zonder.

## 3. Weet waar alles staat

| Je zoekt | Lees |
|:--|:--|
| Hoe werk over het bord gaat | [[Werkwijze]] |
| Wat een veld, view of label betekent | [[Bord en velden]] |
| Hoe je een issue schrijft | [[Issues schrijven]] |
| Branches, commits en pull requests | [[Afspraken voor Git]] |
| Het datamodel | [docs/erd.md](https://github.com/Richievdheij/tle-2/blob/develop/docs/erd.md) |
| Waarom de toolchain zo werkt | [docs/toolchain.md](https://github.com/Richievdheij/tle-2/blob/develop/docs/toolchain.md) (Engels) |
| Styling: tokens, SCSS-lagen, Blade components | [README › Styling](https://github.com/Richievdheij/tle-2/blob/develop/README.md#styling) (Engels) |

## 4. Je eerste issue

1. Open het _Sprint Board_ en pak een item uit _Ready for Development_. Staat daar niets? Dan is er voor deze sprint niets meer geaccepteerd: bespreek samen welk item uit _Backlog_ als volgende geaccepteerd en ingepland wordt.
2. Wijs het aan jezelf toe en zet het op _In Progress_.
3. `git switch develop && git pull`, daarna `git switch -c feature/<korte-naam>`.
4. Bouw het. Zichtbare tekst in het Engels via `__('…')`, styling met de tokens en Blade components van de TLE2 Styleguide.
5. `make verify`, pushen, een pull request naar `develop` openen en verder volgens [[Afspraken voor Git#pull-requests]].

## Checklist

- [ ] Toegang tot de repository, het bord en Figma
- [ ] `composer run setup` gedraaid en de site gaat open
- [ ] Ingelogd met het test-account
- [ ] [[Werkwijze]] en [[Afspraken voor Git]] gelezen
- [ ] Eerste issue van het bord opgepakt
