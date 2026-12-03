# Les bases du HTML

> Démo : [`demonstrations/01_base`](../demonstrations/01_base)

Le HTML décrit la **structure** et le **sens** du contenu d'une page : titres, paragraphes, listes, liens, images. C'est la première brique de tout site, avant le CSS (le style) et le JavaScript (le dynamisme).

## Squelette d'une page HTML

**Définition** — Toute page HTML suit le même squelette : une déclaration `doctype`, puis un élément `html` qui contient un `head` (les informations sur la page, invisibles) et un `body` (le contenu affiché).

**Syntaxe**

```html
<!doctype html>
<html lang="fr">
  <!-- En-tête du site : méta-données -->
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Titre de l'onglet</title>
    <link rel="stylesheet" href="css/style.css" />
  </head>

  <!-- Corps du site : contenu -->
  <body>
    ...
  </body>
</html>
```

**À retenir**

- `lang="fr"` indique la langue du contenu (lecteurs d'écran, traduction, correcteur).
- `<meta charset="UTF-8" />` permet d'afficher correctement les accents.
- Un commentaire s'écrit `<!-- ... -->`, sur une ou plusieurs lignes ; il n'est pas affiché.
- Les balises s'ouvrent et se ferment (`<p> ... </p>`) ; certaines sont autofermantes (`<br />`, `<img />`, `<meta />`).

**💡 Astuces** — Dans VS Code, tapez `!` puis `Tab` dans un fichier `.html` vide pour générer le squelette complet. `Ctrl + :` commente / décommente la ligne en cours.

📚 [MDN – Structure de base d'un document HTML](https://developer.mozilla.org/fr/docs/Learn/HTML/Introduction_to_HTML/Getting_started)

## Paragraphes et retours à la ligne

**Définition** — `<p>` crée un paragraphe : un bloc de texte qui commence sur une nouvelle ligne. `<br />` force un retour à la ligne **à l'intérieur** d'un paragraphe.

**Syntaxe**

```html
<p>Hello</p>
<p>tout le monde !</p>

<p>
  Bonjour, <br />
  tout le monde !
</p>
```

**À retenir**

- `p` est un élément de type **bloc** : il prend toute la largeur disponible.
- Les retours à la ligne et les espaces multiples du code ne sont **pas** affichés : le navigateur les réduit à un seul espace.
- `br` sert à couper une ligne dans un même texte (adresse, poème), pas à créer de l'espace entre deux blocs (c'est le rôle du CSS).

📚 [MDN – `<p>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/p)

## Titres

**Définition** — Les balises `h1` à `h6` créent des titres, du plus important (`h1`) au moins important (`h6`). Ils forment le plan de la page.

**Syntaxe**

```html
<h1>Titre de niveau 1</h1>
<h2>Titre de niveau 2</h2>
<h3>Titre de niveau 3</h3>
```

**À retenir**

- Il n'existe que six niveaux : `<h0>` et `<h7>` ne fonctionnent pas.
- On choisit le niveau selon la **hiérarchie** du contenu, pas selon la taille d'affichage (le CSS s'en charge).
- Un seul `h1` par page en général, puis on ne saute pas de niveau (`h2` → `h3`, pas `h2` → `h4`).

📚 [MDN – Les éléments de titre](https://developer.mozilla.org/fr/docs/Web/HTML/Element/Heading_Elements)

## Mise en forme du texte

**Définition** — Certaines balises donnent un **sens** à un morceau de texte : `strong` (important, affiché en gras), `em` (mis en emphase, affiché en italique), `mark` (surligné).

**Syntaxe**

```html
<p>Ceci est un <strong>texte</strong></p>
<p>Ceci est un <em>texte</em></p>
<p>Ceci est un <mark>texte</mark></p>
```

**À retenir**

- Ces balises sont **en ligne** (inline) : elles restent dans le texte.
- Elles portent une signification, utile aux lecteurs d'écran et aux moteurs de recherche ; pour un simple effet visuel, on utilise le CSS (`font-weight`, `font-style`).

📚 [MDN – `<strong>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/strong)

## Listes

**Définition** — Une liste regroupe des éléments liés. `ul` crée une liste à puces (non ordonnée), `ol` une liste numérotée (ordonnée) ; chaque élément est un `li`. `dl` crée une liste de définitions : des termes (`dt`) et leurs descriptions (`dd`).

**Syntaxe**

```html
<ul>
  <li>Chats</li>
  <li>Chiens</li>
</ul>

<ol>
  <li>Makis / Sushis</li>
  <li>Pâtes carbonara</li>
</ol>

<dl>
  <dt>HTML</dt>
  <dd>Structure d'un site internet</dd>
</dl>
```

**À retenir**

- Dans un `ul` ou un `ol`, seuls des `li` sont autorisés comme enfants directs.
- Une sous-liste se place **à l'intérieur** d'un `li`, après son texte.
- Une liste de liens est la base d'un menu de navigation.

📚 [MDN – `<ul>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/ul)

## Liens

**Définition** — `<a>` crée un lien hypertexte. L'attribut `href` indique la destination : une autre page, un autre site ou un endroit précis de la page (ancre).

**Syntaxe**

```html
<a href="page2.html">Page 2</a>
<a href="../../exercices/exercices.md">Énoncés</a>
<a href="#links">Aller à la section Liens</a>
<a href="./page1.html#links">Section Liens de la page 1</a>
```

**À retenir**

- **Chemin relatif** : depuis le fichier en cours (`./` = dossier courant, `../` = dossier parent).
- **Chemin absolu externe** : une adresse complète (`https://...`).
- `#id` renvoie à l'élément qui porte cet `id` ; on peut le combiner avec une page (`page1.html#links`).
- Évitez les chemins absolus internes (`C:/Users/...`) : ils ne fonctionnent que sur votre ordinateur.

**💡 Astuces** — `scroll-behavior: smooth` en CSS rend le défilement vers une ancre progressif.

📚 [MDN – `<a>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/a)

## Images

**Définition** — `<img />` affiche une image. `src` donne le chemin du fichier et `alt` un texte de remplacement. Pour légender une image, on l'entoure d'un `figure` avec un `figcaption`.

**Syntaxe**

```html
<img src="./images/bart-simpson.png" alt="Bart Simpson" />

<figure>
  <img src="./images/bart-simpson.png" alt="Bart Simpson" />
  <figcaption>Légende de l'image</figcaption>
</figure>
```

**À retenir**

- `alt` est obligatoire : il est lu par les lecteurs d'écran et affiché si l'image ne charge pas.
- Les mêmes règles de chemins que pour les liens s'appliquent (relatif ou absolu externe).
- Le nom du fichier doit être **exact**, majuscules et extension comprises.

**💡 Astuces** — Une image cassée ? Ouvrez les outils de développement (`F12`) → onglet Console ou Réseau : l'erreur 404 indique le chemin cherché par le navigateur.

📚 [MDN – `<img>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/img)
