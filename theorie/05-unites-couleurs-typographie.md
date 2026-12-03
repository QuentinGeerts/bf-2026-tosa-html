# Unités, couleurs et typographie

> Démos : [`demonstrations/05_unites_selecteurs`](../demonstrations/05_unites_selecteurs), [`demonstrations/01_base`](../demonstrations/01_base), [`demonstrations/07_responsive_html_avance`](../demonstrations/07_responsive_html_avance)

En CSS, chaque taille a une unité et chaque couleur une notation. Bien les choisir rend la page lisible, cohérente et adaptée à toutes les tailles d'écran.

## L'unité absolue `px`

**Définition** — Le pixel (`px`) est une unité **absolue** : sa taille ne dépend d'aucun autre élément.

**Syntaxe**

```css
.px {
  width: 200px;
}
```

**À retenir**

- Pratique pour les bordures et les petits détails précis.
- Pour les tailles de texte, préférez `rem` : un texte en `px` ne suit pas la taille de police choisie par l'utilisateur dans son navigateur.

📚 [MDN – Valeurs et unités CSS](https://developer.mozilla.org/fr/docs/Learn/CSS/Building_blocks/Values_and_units)

## Les unités `em` et `rem`

**Définition** — `em` est relatif à la taille de police du **parent** ; `rem` est relatif à la taille de police de la **racine** `html` (16px par défaut).

**Syntaxe**

```css
html { font-size: 16px; }

.parent { font-size: 20px; }

.em  { font-size: 1.5em; }  /* 1.5 × 20px (parent) = 30px */
.rem { font-size: 1.5rem; } /* 1.5 × 16px (racine) = 24px */
```

**À retenir**

- `em` se cumule : un `em` dans un `em` dans un `em`… grossit à chaque niveau.
- `rem` donne le même résultat partout dans la page : c'est l'unité conseillée pour les tailles de texte.
- `em` reste utile pour un `padding` proportionnel à la taille du texte d'un bouton.

📚 [MDN – `font-size`](https://developer.mozilla.org/fr/docs/Web/CSS/font-size)

## Les unités `%`, `vw` et `vh`

**Définition** — `%` est relatif à la taille du **parent**. `vw` et `vh` sont relatifs à l'**écran** (viewport) : `1vw` = 1 % de sa largeur, `1vh` = 1 % de sa hauteur.

**Syntaxe**

```css
.conteneur { width: 400px; }
.pourcentage { width: 50%; }   /* 50 % de 400px = 200px */

.viewport {
  width: 50vw;   /* la moitié de la largeur de l'écran */
  height: 15vh;  /* 15 % de la hauteur de l'écran */
}
```

**À retenir**

- `width: 100%` = toute la largeur du parent ; `width: 100vw` = toute la largeur de l'écran.
- `100vh` est pratique pour une zone qui occupe tout l'écran (voir `calc()` dans la fiche 02).

📚 [MDN – Valeurs et unités CSS](https://developer.mozilla.org/fr/docs/Learn/CSS/Building_blocks/Values_and_units)

## Les notations de couleurs

**Définition** — Une couleur CSS s'écrit par son **nom**, en **hexadécimal**, avec `rgb()` (rouge, vert, bleu) ou avec `hsl()` (teinte, saturation, luminosité). Les versions `rgba()` et `hsla()` ajoutent la transparence.

**Syntaxe**

```css
.nom       { background-color: tomato; }
.hex       { background-color: #3498db; }           /* #RRGGBB, de 00 à ff */
.hex-court { background-color: #f80; }              /* = #ff8800 */
.rgb       { background-color: rgb(46, 204, 113); } /* de 0 à 255 */
.rgba      { background-color: rgba(46, 204, 113, 0.4); }
.hsl       { background-color: hsl(280, 100%, 50%); }
.hsla      { background-color: hsla(280, 100%, 50%, 0.4); }
```

**À retenir**

- L'alpha va de `0` (invisible) à `1` (opaque).
- `hsl()` facilite les variantes d'une même couleur : on garde la teinte et on change la luminosité.
- Il existe environ 140 noms de couleurs (`tomato`, `steelblue`, `crimson`…).

**💡 Astuces** — Dans les outils de développement (`F12`), cliquez sur le petit carré de couleur à côté d'une valeur : un sélecteur s'ouvre et `Maj + clic` fait défiler les notations.

📚 [MDN – `<color>`](https://developer.mozilla.org/fr/docs/Web/CSS/color_value)

## Style, poids et casse du texte

**Définition** — `font-weight` règle l'épaisseur du texte, `font-style` le met en italique, `text-transform` change la casse à l'affichage (majuscules, minuscules, initiales).

**Syntaxe**

```css
.leger      { font-weight: 200; }
.gras       { font-weight: bold; }        /* = 700 */
.italique   { font-style: italic; }
.majuscule  { text-transform: uppercase; }
.minuscule  { text-transform: lowercase; }
.capitalize { text-transform: capitalize; } /* initiale de chaque mot */
```

**À retenir**

- `font-weight` va de `100` (fin) à `900` (très gras) ; `normal` = `400`, `bold` = `700`.
- Une graisse n'est affichée que si la police la possède (sinon le navigateur l'imite).
- `text-transform` ne change **pas** le texte du HTML, seulement son affichage.

📚 [MDN – `text-transform`](https://developer.mozilla.org/fr/docs/Web/CSS/text-transform)

## Polices personnalisées : `@font-face`

**Définition** — `@font-face` déclare une police à partir d'un fichier (`.ttf`, `.woff2`) placé dans le projet. On peut déclarer plusieurs fichiers sous le même nom, un par graisse.

**Syntaxe**

```css
@font-face {
  font-family: 'Dosis';
  font-weight: 400;
  src: url("../fonts/Dosis-Regular.ttf");
}

@font-face {
  font-family: 'Dosis';
  font-weight: 700;
  src: url("../fonts/Dosis-Bold.ttf");
}

body {
  font-family: 'Dosis';
}
```

**À retenir**

- Le chemin de `url()` est relatif au fichier **CSS**, pas à la page HTML.
- Même `font-family` + `font-weight` différent = le navigateur choisit le bon fichier selon le `font-weight` demandé.
- Prévoyez une police de secours : `font-family: "Google Sans", sans-serif;`.

**💡 Astuces** — Google Fonts propose deux méthodes : télécharger les fichiers (bouton « Get font » → « Download all ») pour `@font-face`, ou copier un `<link>` / `@import url('https://fonts.googleapis.com/...')` qui charge la police depuis internet.

📚 [MDN – `@font-face`](https://developer.mozilla.org/fr/docs/Web/CSS/@font-face)

## Thème clair et sombre : `prefers-color-scheme`

**Définition** — La media query `prefers-color-scheme` détecte si le système de l'utilisateur est réglé en mode clair (`light`) ou sombre (`dark`) et applique les règles correspondantes.

**Syntaxe**

```css
@media (prefers-color-scheme: light) {
  body {
    background-color: var(--main-light-bg-color);
    color: var(--main-light-color);
  }
}

@media (prefers-color-scheme: dark) {
  body {
    background-color: var(--main-dark-bg-color);
    color: var(--main-dark-color);
  }
}
```

**À retenir**

- Combinée aux variables CSS, elle permet de changer tout le thème en quelques lignes.
- Le choix vient du système d'exploitation ou du navigateur, pas d'un bouton de la page.

**💡 Astuces** — Pour tester sans changer le réglage de Windows : `F12` → `Ctrl + Maj + P` → tapez « dark » → « Emulate CSS prefers-color-scheme: dark ».

📚 [MDN – `prefers-color-scheme`](https://developer.mozilla.org/fr/docs/Web/CSS/@media/prefers-color-scheme)
