# Structure d'un site et bases du CSS

> Démos : [`demonstrations/01_base`](../demonstrations/01_base), [`demonstrations/02_stucture`](../demonstrations/02_stucture)

Le CSS gère l'apparence d'une page : couleurs, espacements, mise en page. Cette fiche couvre les premières règles CSS et l'organisation d'un petit site de plusieurs pages autour des balises de structure.

## Lier une feuille de style

**Définition** — Une feuille de style est un fichier `.css` relié à la page par une balise `<link>` dans le `head`. Elle contient des **règles** : un sélecteur, puis des propriétés et leurs valeurs entre accolades.

**Syntaxe**

```html
<link rel="stylesheet" href="css/style.css" />
```

```css
selecteur, selecteur {
  propriete: valeur;
  propriete: valeur;
}

a {
  color: var(--main-color);
}
```

**À retenir**

- Chaque déclaration se termine par un `;`.
- Le chemin de `href` est relatif à la page HTML.
- Quand deux règles se contredisent avec la même priorité, la **dernière** l'emporte.

📚 [MDN – Commencer avec CSS](https://developer.mozilla.org/fr/docs/Learn/CSS/First_steps/Getting_started)

## Sélecteurs de base

**Définition** — Le sélecteur désigne les éléments à styliser : par balise (`a`), par classe (`.text-blue`, attribut `class`), par identifiant (`#p01`, attribut `id`), ou par position dans la page (`div h2` : les `h2` situés dans une `div`).

**Syntaxe**

```css
a { color: var(--main-color); }            /* balise */
.text-blue { color: var(--main-color); }   /* classe */
p#p01 { font-weight: 400; }                /* balise + identifiant */
div.container { width: 80vw; }            /* balise + classe */
div h2 { color: var(--main-color); }       /* descendant */
```

**À retenir**

- Une classe peut être utilisée sur plusieurs éléments ; un `id` est **unique** dans la page.
- Un `id` est plus prioritaire qu'une classe, elle-même plus prioritaire qu'une balise.
- Séparer des sélecteurs par une virgule applique la même règle à chacun.

📚 [MDN – Sélecteurs CSS](https://developer.mozilla.org/fr/docs/Web/CSS/CSS_selectors)

## Marges : `margin` et `padding`

**Définition** — `margin` est l'espace **à l'extérieur** de la bordure d'un élément ; `padding` l'espace **à l'intérieur**, entre la bordure et le contenu.

**Syntaxe**

```css
div {
  margin: 10px;                /* 10px tout autour */
  margin: 10px 20px;           /* vertical | horizontal */
  margin: 10px 30px 50px;      /* haut | horizontal | bas */
  margin: 10px 20px 30px 40px; /* haut | droite | bas | gauche */

  padding: 30px 50px;
}

div.container {
  margin: 30px auto 50px;      /* auto à gauche et à droite : bloc centré */
}
```

**À retenir**

- Avec 4 valeurs, l'ordre suit les aiguilles d'une montre en partant du haut.
- `margin: 0 auto` centre horizontalement un bloc qui a une largeur.
- Chaque côté existe aussi séparément : `margin-top`, `padding-left`…

📚 [MDN – Le modèle de boîte](https://developer.mozilla.org/fr/docs/Learn/CSS/Building_blocks/The_box_model)

## `box-sizing`

**Définition** — `box-sizing` décide de ce que comprend la largeur (`width`) d'un élément. Avec `border-box`, la largeur inclut le `padding` et la bordure.

**Syntaxe**

```css
* {
  box-sizing: border-box;
}
```

**À retenir**

- Par défaut (`content-box`), `padding` et bordure **s'ajoutent** à la largeur : un bloc de `width: 100%` avec du `padding` déborde.
- On le place presque toujours sur `*` en début de feuille (le « reset »).

📚 [MDN – `box-sizing`](https://developer.mozilla.org/fr/docs/Web/CSS/box-sizing)

## Variables CSS

**Définition** — Une variable CSS (propriété personnalisée) stocke une valeur réutilisable : une couleur, une taille. On la déclare avec `--nom`, on la lit avec `var(--nom)`.

**Syntaxe**

```css
:root {
  --main-color: #de8935;
  --header-height: 80px;
}

.text-blue {
  color: var(--main-color);
}
```

**À retenir**

- Déclarées dans `:root`, elles sont disponibles dans toute la page.
- Changer la valeur à un seul endroit met à jour tout le site (thème, charte graphique).

📚 [MDN – Propriétés personnalisées](https://developer.mozilla.org/fr/docs/Web/CSS/Using_CSS_custom_properties)

## `@import`

**Définition** — `@import` charge une autre feuille de style depuis un fichier CSS. Il permet de découper le style en plusieurs fichiers (variables, polices, style).

**Syntaxe**

```css
@import "./variables.css";
@import url("./fonts.css");
```

**À retenir**

- `@import` doit être placé **tout en haut** du fichier, avant toutes les autres règles ; sinon il est ignoré.
- Le chemin est relatif au fichier CSS qui importe.

📚 [MDN – `@import`](https://developer.mozilla.org/fr/docs/Web/CSS/@import)

## Balises de structure

**Définition** — Les balises sémantiques découpent la page en zones qui ont un sens : `header` (en-tête), `nav` (navigation), `main` (contenu principal), `footer` (pied de page).

**Syntaxe**

```html
<header>
  <h1>Elearning - Certification Tosa 2026</h1>
</header>
<nav>
  <ul>
    <li><a href="index.html">Accueil</a></li>
    <li><a href="contact.html">Contact</a></li>
  </ul>
</nav>
<main>
  <h2>Accueil</h2>
</main>
<footer>
  <p>Made with ♥</p>
</footer>
```

**À retenir**

- Elles s'affichent comme des `div`, mais disent **ce que contient** chaque zone (lecteurs d'écran, référencement).
- Un seul `main` par page.
- Dans un site multipage, chaque page reprend le même `header`, `nav` et `footer` ; seul le `main` change.

📚 [MDN – Structure de document et de site web](https://developer.mozilla.org/fr/docs/Learn/HTML/Introduction_to_HTML/Document_and_website_structure)

## `calc()`

**Définition** — `calc()` calcule une valeur à partir de plusieurs autres, même dans des unités différentes.

**Syntaxe**

```css
.wrapper {
  height: calc(100vh - var(--header-height) - var(--footer-height));
}
```

**À retenir**

- Les opérateurs `+` et `-` doivent être entourés d'espaces.
- Idéal pour « tout l'écran moins l'en-tête et le pied de page ».

📚 [MDN – `calc()`](https://developer.mozilla.org/fr/docs/Web/CSS/calc)
