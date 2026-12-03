# Pseudo-classes et pseudo-éléments

> Démos : [`demonstrations/05_unites_selecteurs`](../demonstrations/05_unites_selecteurs), [`demonstrations/06_position_flex_grid`](../demonstrations/06_position_flex_grid)

Une **pseudo-classe** cible un élément selon son **état** ou sa **position** (survolé, premier enfant…) ; elle s'écrit avec **un** deux-points (`:hover`). Un **pseudo-élément** cible une **partie** d'un élément (sa première lettre, un contenu ajouté avant…) ; il s'écrit avec **deux** deux-points (`::before`).

## `:first-child`

**Définition** — `:first-child` cible un élément quand il est le **premier enfant** de son parent.

**Syntaxe**

```css
.liste li:first-child {
  color: greenyellow;
  font-weight: bold;
}
```

**À retenir**

- La pseudo-classe se colle à l'élément ciblé (`li:first-child`), pas au parent : `.liste li:first-child` = le premier `li` de `.liste`.

📚 [MDN – `:first-child`](https://developer.mozilla.org/fr/docs/Web/CSS/:first-child)

## `:last-child`

**Définition** — `:last-child` cible un élément quand il est le **dernier enfant** de son parent.

**Syntaxe**

```css
.liste li:last-child {
  color: crimson;
}
```

**À retenir**

- Utile pour retirer la bordure ou la marge du dernier élément d'une liste, ou pour styliser le dernier lien d'un menu comme un bouton.

📚 [MDN – `:last-child`](https://developer.mozilla.org/fr/docs/Web/CSS/:last-child)

## `:nth-child()`

**Définition** — `:nth-child()` cible les enfants selon leur **position** : un numéro, `odd` (impairs), `even` (pairs) ou une formule `an+b`.

**Syntaxe**

```css
/* Toutes les 4 lignes, à partir de la 1re : 1, 5, 9, 13 */
.liste li:nth-child(4n+1) {
  background-color: cadetblue;
}

/* Une ligne sur deux du tableau */
.tab tbody tr:nth-child(odd) {
  background-color: #f0f0f0;
}
```

**À retenir**

- La numérotation commence à **1**.
- `odd` = `2n+1` (1, 3, 5…), `even` = `2n` (2, 4, 6…).
- Classique : des lignes de tableau alternées (« zébrées »).

📚 [MDN – `:nth-child()`](https://developer.mozilla.org/fr/docs/Web/CSS/:nth-child)

## `:hover`

**Définition** — `:hover` applique des règles quand la souris **survole** l'élément.

**Syntaxe**

```css
.bouton:hover {
  background: #2980b9;
}
```

**À retenir**

- Sur mobile, il n'y a pas de survol : une information importante ne doit pas apparaître **seulement** au `:hover`.

**💡 Astuces** — `F12` → onglet Éléments → bouton `:hov` : on peut forcer l'état `:hover`, `:active` ou `:focus` pour régler son style sans garder la souris dessus.

📚 [MDN – `:hover`](https://developer.mozilla.org/fr/docs/Web/CSS/:hover)

## `:active`

**Définition** — `:active` s'applique **pendant le clic**, tant que le bouton de la souris est enfoncé.

**Syntaxe**

```css
.bouton:active {
  background: crimson;
}
```

**À retenir**

- L'état ne dure qu'un instant : il donne un retour visuel au clic.

📚 [MDN – `:active`](https://developer.mozilla.org/fr/docs/Web/CSS/:active)

## `:focus`

**Définition** — `:focus` s'applique quand l'élément est **sélectionné**, par un clic ou avec la touche `Tab` : un champ où l'on écrit, un lien, un bouton.

**Syntaxe**

```css
input:focus {
  outline: 3px solid orange;
}
```

**À retenir**

- Ne supprimez jamais le contour de focus sans le remplacer : c'est le seul repère des personnes qui naviguent au clavier.

📚 [MDN – `:focus`](https://developer.mozilla.org/fr/docs/Web/CSS/:focus)

## `:link`

**Définition** — `:link` cible les liens **pas encore visités**.

**Syntaxe**

```css
a:link, a:visited {
  color: rgb(104, 104, 104);
}
```

**À retenir**

- Ordre à respecter pour les liens : **LoVe HAte** → `:link`, `:visited`, `:hover`, `:active`. Sinon, une règle placée plus bas écrase la précédente.

📚 [MDN – `:link`](https://developer.mozilla.org/fr/docs/Web/CSS/:link)

## `:visited`

**Définition** — `:visited` cible les liens **déjà visités** par l'utilisateur.

**Syntaxe**

```css
/* Dans la démo, liens visités et non visités ont la même couleur */
a:link, a:visited {
  color: rgb(104, 104, 104);
}
```

**À retenir**

- Pour protéger la vie privée, le navigateur n'autorise que quelques propriétés sur `:visited` (principalement les couleurs).

📚 [MDN – `:visited`](https://developer.mozilla.org/fr/docs/Web/CSS/:visited)

## `:has()`

**Définition** — `:has()` cible un élément selon ce qu'il **contient** : « le parent qui a un enfant dans tel état ».

**Syntaxe**

```css
/* L'icône passe en gras quand le champ du même bloc a le focus */
.champ:has(input:focus) .icone {
  font-weight: bold;
}

/* Autre façon de faire */
.champ:focus-within .icone {
  font-weight: bold;
}
```

**À retenir**

- C'est le seul moyen en CSS de styliser un parent (ou un voisin) selon l'état d'un enfant.
- `:focus-within` est un raccourci pour « un de mes descendants a le focus ».

📚 [MDN – `:has()`](https://developer.mozilla.org/fr/docs/Web/CSS/:has)

## `::before`

**Définition** — `::before` ajoute un contenu **au début** de l'élément, depuis le CSS, avec la propriété `content`.

**Syntaxe**

```css
.note::before {
  content: "Note : ";
  font-weight: bold;
  color: #e67e22;
}
```

**À retenir**

- `content` est **obligatoire**, même vide (`content: ""`), sinon rien ne s'affiche.
- Le contenu ajouté n'est pas dans le HTML : on ne peut pas le sélectionner à la souris. Réservez-le à la décoration (puces, guillemets, icônes).

📚 [MDN – `::before`](https://developer.mozilla.org/fr/docs/Web/CSS/::before)

## `::after`

**Définition** — `::after` ajoute un contenu **à la fin** de l'élément, avec `content`.

**Syntaxe**

```css
.citation::before { content: "« "; }
.citation::after  { content: " »"; }
```

**À retenir**

- Mêmes règles que `::before`.
- Exemple de l'exercice 3 : ajouter `€` après chaque prix (`.prix::after { content: " €"; }`).

📚 [MDN – `::after`](https://developer.mozilla.org/fr/docs/Web/CSS/::after)

## `::first-letter`

**Définition** — `::first-letter` cible la **première lettre** d'un bloc de texte, pour créer une lettrine.

**Syntaxe**

```css
.lettrine::first-letter {
  font-size: 3rem;
  font-weight: bold;
  color: #2c3e50;
}
```

**À retenir**

- Ne fonctionne que sur un élément de type bloc (`p`, `div`…).

📚 [MDN – `::first-letter`](https://developer.mozilla.org/fr/docs/Web/CSS/::first-letter)

## `::selection`

**Définition** — `::selection` change l'apparence du texte **sélectionné à la souris**.

**Syntaxe**

```css
.lettrine::selection {
  background: #e67e22;
  color: white;
}
```

**À retenir**

- Seules quelques propriétés sont autorisées (couleur, fond, soulignement).

📚 [MDN – `::selection`](https://developer.mozilla.org/fr/docs/Web/CSS/::selection)
