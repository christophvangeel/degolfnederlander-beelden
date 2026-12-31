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

## Verhaal (story)

Alleen als Christoph erom vraagt, komt er bij een post ook een verhaal van 1080x1920: slide 1 op een effen achtergrond, zonder extra tekst, met alle
spelers uit `tags.json` vermeld (max. 20). Een verhaal kan via de API geen link, poll of locatie krijgen.

- Input `verhaal`: `nee` (standaard), `ja` (meteen na de post), of `alleen` (enkel het verhaal, bij een post die al online staat).
- Met `ja` of `alleen` tekent de proefdraai `jpg/verhaal.jpg` mee. Zelf bekijken: `python3 verhaal.py <postmap> /tmp/verhaal.jpg`.
- Weigert Instagram de tags, dan komt het verhaal er zonder. Lukt het verhaal niet, dan blijft de post staan en geeft de
  run een waarschuwing. Geplaatst = link in `verhaal.txt`, zo komt hetzelfde verhaal nooit twee keer online.
- Eigen beeld: zet `verhaal.png` (1080x1920) in de postmap. Kleuren staan in `verhaal.json`.

## Sleutel en account koppelen

Zoals bij @degolfbelg (Meta-app `degolfbelg-poster`, API setup with Unified login, geen Facebook-pagina):

1. Instagram-account `degolfnederlander` professioneel maken (creator of bedrijf).
2. Meta-app → App-rollen: `degolfnederlander` als **Instagram Tester** toevoegen en de uitnodiging aanvaarden op
   instagram.com/accounts/manage_access (tabblad Uitnodigingen voor testers; lukte op 20 dec 2026 via de gsm-browser).
3. Meta-app → Use cases → Instagram API → **API setup with Unified login** → Generate access tokens →
   **Generate token** naast degolfnederlander, als secret `INSTAGRAM_TOKEN` in deze repo zetten.
   Die sleutel begint met `EAA`.
4. Het account-id van @degolfnederlander is **17841444652889578** (staat in dezelfde lijst) en zit al in de
   workflows; de repo-variabele `IG_USER_ID` kan het overschrijven.

**Instagram-sleutel controleren** draait elke maandag en bij elke push en post niets.

`instagram_post.py`, `verhaal.py` en `tests/` zijn een kopie van die in degolfbelg-beelden: een verbetering daar komt ook hier.
