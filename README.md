# degolfnederlander-beelden

Openbare beelden en post-workflow voor Instagram **@degolfnederlander** (Nederlandse golfers). Zelfde werkwijze als
degolfbelg-beelden; de gedeelde regels staan in `CLAUDE.md` van de repo belgolf. Instagram haalt de afbeeldingen op
via een openbare link, daarom staat deze repo op openbaar. De sleutel staat als secret `INSTAGRAM_TOKEN` en is nooit
zichtbaar.

## Een post klaarzetten

Maak een map `posts/<datum>_<naam>/` met:

- `1_*.png`, `2_*.png`, ... de slides in volgorde (1 = gewone post, 2 tot 10 = carrousel), 1080x1350 (4:5)
- `bijschrift.txt` het bijschrift
- `tags.json` (optioneel) wie getagd wordt per slide

## Posten (ook vanaf je gsm)

GitHub-app → deze repo → **Actions** → **Instagram posten** → **Run workflow**:

- `map`: bv. `posts/2027-01-15_luiten`
- `publiceer` uit: proefdraai, controleert sleutel, beelden en bijschrift, post niets
- `publiceer` aan: zet de JPEG's online, post op Instagram en bewaart de link in `gepost.txt`
  (zo kan dezelfde post nooit twee keer online gaan)

## Sleutel en account koppelen

Zoals bij @degolfbelg (Instagram-login, zonder Facebook-pagina):

1. Instagram-account `degolfnederlander` professioneel maken (creator of bedrijf).
2. Meta App Dashboard → `degolfbelg-poster` → App-rollen: `degolfnederlander` als **Instagram Tester** toevoegen en
   de uitnodiging aanvaarden in Instagram (Instellingen → Apps en websites → Uitnodigingen voor testers).
3. In de app bij de Instagram-API-instellingen **Generate token** voor `degolfnederlander` en die sleutel als secret
   `INSTAGRAM_TOKEN` in deze repo zetten (Settings → Secrets and variables → Actions).
4. **Instagram-sleutel controleren** draaien: toont `@degolfnederlander` en zijn id.

Met een Instagram-sleutel (IG...) is geen account-id nodig. Alleen bij een Facebook-sleutel (EAA...) ook de
repo-variabele `IG_USER_ID`.

**Instagram-sleutel controleren** draait elke maandag en bij elke push en post niets.

`instagram_post.py` is een kopie van die in degolfbelg-beelden: een verbetering daar komt ook hier.
