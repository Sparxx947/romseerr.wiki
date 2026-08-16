# Designs / Themes

Romseerr bringt drei wählbare Oberflächen-Designs mit. Der Admin legt unter
**Einstellungen → Allgemein → Standard-Design** den Vorgabewert fest; jeder Nutzer
kann im **Profil** ein persönliches Design wählen. Diese Seite erklärt das System und
wie man **ein eigenes Design hinzufügt**.

*Romseerr ships with three selectable UI designs. The admin sets the default under
**Settings → General → Default design**; each user can pick a personal one in their
**Profile**. This page explains the system and how to **add your own design**.*

## Die vier mitgelieferten Designs / The four built-in designs

| | |
|---|---|
| **Seerr** — dunkel & poliert, lila Akzent (Standard) | **Glas** — transluzente Flächen mit Blur, Cyan-Akzent |
| ![Seerr](https://raw.githubusercontent.com/Sparxx947/romseerr/main/docs/img/09-design-seerr.webp) | ![Glas](https://raw.githubusercontent.com/Sparxx947/romseerr/main/docs/img/09-design-glas.webp) |
| **Klar** — flach & minimal, Haarlinien, blauer Akzent | **Aurora** — Navigation oben, warmer Akzent |
| ![Klar](https://raw.githubusercontent.com/Sparxx947/romseerr/main/docs/img/09-design-klar.webp) | ![Aurora](https://raw.githubusercontent.com/Sparxx947/romseerr/main/docs/img/09-design-aurora.webp) |

| Schlüssel / key | Name | Look |
|---|---|---|
| `seerr` | Seerr | dunkel & poliert, lila Akzent (Standard) / dark & polished, purple accent (default) |
| `glass` | Glas / Glass | Glassmorphism: Farbverlauf-Hintergrund, transluzente Panels mit Blur, Cyan-Akzent / gradient backdrop, translucent blurred panels, cyan accent |
| `clean` | Klar / Clean | flach & minimal, Haarlinien, blauer Akzent, Rand-Markierung statt gefüllter Navigation / flat & minimal, hairlines, blue accent, edge-marked nav |
| `aurora` | Aurora | **Navigation waagerecht oben** statt links, warmer Rot-Orange-Akzent, Hero-Fläche auf der Startseite / horizontal top navigation, warm accent, hero area |

**Aurora ist der Sonderfall, an dem sich zeigt, ob eine Farbe wirklich eine Variable ist.**
Es ist das einzige Design, das die Navigation von links nach oben legt, und das einzige mit
einem warmen Akzent — ein fest eingetragenes Violett steht dort falsch, ohne dass irgendwo
etwas kaputtgeht. Wer ein Design ergänzt, prüft neue Farben deshalb zuerst gegen Aurora.

*Aurora is the case that shows whether a colour is really a variable: the only theme with
the navigation on top and a warm accent, so a hard-coded violet sits wrong there without
anything visibly breaking. Check new colours against Aurora first.*

## Wie es funktioniert / How it works

Das Design steckt **ausschließlich im CSS** — seit #73 in `static/css/index.css`, nicht
mehr im `<style>`-Block von `app.py`. Es gibt keinen Build-Schritt. Die großen Flächen sind über **CSS-Variablen**
gesteuert:

*The design lives **entirely in CSS** — in `static/css/index.css` since #73, no longer
inside a `<style>` block in `app.py`. There is no build step. The main surfaces are driven by **CSS variables**:*

```css
:root{
 --bg; --card; --acc; --acc2; --ok; --txt; --mut;   /* Grundfarben / base colours */
 --side; --topbar; --border; --hover; --input;       /* Flächen / surfaces */
 --radius; --shadow; --blur;                          /* Form / shape */
 --navon; --navtxt;                                   /* aktive Navigation / active nav */
}
```

Ein Design überschreibt nur diese Variablen (plus einige wenige strukturelle Regeln, etwa
für den Verlauf-Hintergrund oder den Blur). Ausgewählt wird per Attribut am Wurzelelement:

*A design overrides only these variables (plus a few structural rules, e.g. for the gradient
backdrop or the blur). It is selected via an attribute on the root element:*

```html
<html data-design="glass">
```

Die JS-Funktion `applyDesign(name)` setzt `document.documentElement.dataset.design`, merkt
sich die Wahl im `localStorage` und hebt den passenden Knopf hervor. Die Auflösung beim Laden
entspricht der Sprache: **Nutzer-Einstellung → localStorage → Admin-Standard → `seerr`**.

*The JS function `applyDesign(name)` sets `document.documentElement.dataset.design`, remembers
the choice in `localStorage` and highlights the matching button. On load the design resolves
like the language: **user setting → localStorage → admin default → `seerr`**.*

## Ein neues Design hinzufügen / Adding a new design

Am Beispiel eines Designs `nord`:

*Using a `nord` design as example:*

**1. Schlüssel registrieren / register the key** — in `app.py` die Python-Konstante und die
JS-Liste ergänzen. **Beide müssen übereinstimmen, und das ist kein Formalismus:** Genau hier
ist Aurora einmal durchgefallen (#750). Es stand nur in der JS-Liste, also ließ es sich
wählen, aber nicht speichern — die Server-Validierung verwarf den unbekannten Wert still zu
`""` und antwortete trotzdem mit `200`. Aufgefallen ist es lange nicht, weil das Design
zusätzlich in `localStorage` steht und im wählenden Browser deshalb stehen blieb.
`test_the_theme_list_matches_the_frontend` vergleicht die Listen seither in beide
Richtungen.

```python
DESIGNS = ("seerr", "glass", "clean", "nord")   # Python (Server-Validierung)
```
```js
const DESIGNS=['seerr','glass','clean','nord']; // JS (Frontend)
```

**2. CSS-Block anlegen / add the CSS block** — direkt bei den anderen `[data-design=…]`-Blöcken:

```css
[data-design=nord]{
 --bg:#2e3440; --card:#3b4252; --acc:#88c0d0; --acc2:#5e81ac;
 --txt:#eceff4; --mut:#9aa5b1; --side:#2e3440; --topbar:#2e3440;
 --border:#434c5e; --hover:#3b4252; --input:#292e39;
 --radius:10px; --shadow:0 1px 2px rgba(0,0,0,.3); --blur:0px;
 --navon:var(--acc); --navtxt:#1b2530;
}
/* optionale Sonderregeln / optional extras, z. B.: */
[data-design=nord] #side .logo{background:none;-webkit-text-fill-color:var(--txt);color:var(--txt)}
```

Nur Variablen zu setzen genügt für ein vollständiges Design — Sidebar, Topbar, Karten,
Inputs, Modal, Buttons und Discover-Reihen ziehen automatisch nach.

*Setting variables alone is enough for a complete design — sidebar, topbar, cards, inputs,
modal, buttons and discover rows follow automatically.*

**3. Anzeigenamen übersetzen / translate the display name** — in jedem Sprachblock (`de/en/fr/es/it`)
einen Schlüssel `d_nord` ergänzen; die Auswahl-Knöpfe lesen `t('d_'+key)`:

```js
d_seerr:'Seerr', d_glass:'Glas', d_clean:'Klar', d_nord:'Nord',
```

Damit taucht das Design automatisch in beiden Auswahllisten auf (Profil des Nutzers und
Admin-Standard) — beide rendern über `DESIGNS.map(...)`.

*The design then appears automatically in both pickers (user profile and admin default) —
both render via `DESIGNS.map(...)`.*

## Tipps / Tips

- **Glasige Designs** (transluzente `--card`/`--side` mit `rgba(...)`) brauchen `--blur > 0`
  und einen Eintrag im `backdrop-filter`-Sammelselektor des `glass`-Blocks; als Vorlage den
  `[data-design=glass]`-Block kopieren. *Glassy designs need `--blur > 0` and an entry in the
  `backdrop-filter` selector list — copy the `glass` block as a template.*
- **Kontrast prüfen**: `--txt`/`--mut` gegen `--bg`/`--card`, und `--navtxt` gegen `--navon`.
  *Check contrast of text vs. surfaces and of `--navtxt` vs. `--navon`.*
- Nach jeder Änderung am Frontend die **Inline-JS-Prüfung** laufen lassen (siehe
  [Development](Development)); ungültiges CSS bricht die Seite nicht, ungültiges JS schon.
  *After any frontend change run the inline-JS check; broken CSS won't crash the page, broken JS will.*
- Die Login- und Reset-Seiten sind eigenständige kleine Seiten und übernehmen das Design
  **nicht** — sie haben ihr eigenes minimales CSS. *The login and reset pages are standalone
  and do **not** inherit the design.*
