# reklamabanner
# MOONBREW – MKT 1: Tvorba reklamních bannerů

## Reklamní kampaň

- **Značka:** MOONBREW (fiktivní značka)
- **Produkt:** Ledová káva
- **Sdělení:** Fresh taste. Cool summer.
- **CTA:** Objevit

### Cílová skupina

Studenti a mladí dospělí, kteří mají rádi kávu,
moderní vizuální styl a hledají osvěžení během
teplých dnů.

### Vizuální styl

Teplé béžové, karamelové a hnědé odstíny.
Jednoduchá typografie a fotografie ledové kávy.

## Soubory a velikosti

- `banner-static.jpg` – 728 × 90 px, JPG, 16 130 B.
- `banner-animated.html` – 300 × 250 px, HTML/CSS animace, 3 508 B.

## Funkčnost

- Statický banner je vložen pomocí `<a>` a `<img>`.
- Animovaný banner je vložen pomocí `<iframe>`.
- Obě varianty vedou na stejnou cílovou stránku `landing.html`.
- UTM parametry odlišují obě varianty pomocí `utm_content`.

### UTM parametry

- `static_728x90`
- `animated_300x250`

### Animace

Animovaný banner používá CSS animace:

- Nájezd textu.
- Pohyb sklenice s kávou.
- Pohyb dekorativních prvků.
- Pulzování tlačítka CTA.

## Krátké porovnání

### Statický banner

Statický banner bych zvolila, když je důležitá
jednoduchost, rychlé načtení a nízká datová velikost.

Hodí se také tam, kde reklamní systém nepodporuje
HTML5 animace.

### Animovaný banner

Animovaný banner bych zvolila, když chci více
upoutat pozornost a postupně představit reklamní
sdělení.

Animace může zvýšit viditelnost reklamy, ale je
technicky náročnější a musí být přiměřená.

## Spuštění

Otevři `index.html` v prohlížeči.

Všechny soubory musí zůstat ve stejné složce,
aby fungovaly relativní cesty.
