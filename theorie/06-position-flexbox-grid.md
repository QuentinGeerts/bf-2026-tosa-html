# Position, Flexbox et Grid

> Démo : [`demonstrations/06_position_flex_grid`](../demonstrations/06_position_flex_grid)

Trois outils pour placer les éléments : `position` déplace un élément précis, **Flexbox** aligne des éléments sur **une dimension** (une ligne **ou** une colonne), **Grid** les organise sur **deux dimensions** (lignes **et** colonnes).

## `position: static` et `relative`

**Définition** — Par défaut, tout élément est en `position: static` : il suit le flux normal de la page. En `relative`, il est décalé avec `top` / `left` / `right` / `bottom` **par rapport à sa position d'origine**.

**Syntaxe**

```css
.relative {
  position: relative;
  top: 15px;
  left: 30px;
}
```

**À retenir**

- L'élément `relative` **garde sa place** dans le flux : les éléments voisins ne bougent pas.
- `top`, `left`… n'ont aucun effet sur un élément `static`.
- Son rôle le plus fréquent : servir de **repère** à un enfant en `absolute`.

📚 [MDN – `position`](https://developer.mozilla.org/fr/docs/Web/CSS/position)

## `position: absolute`

**Définition** — Un élément en `absolute` **sort du flux** (les autres prennent sa place) et se positionne par rapport au premier parent qui n'est pas `static`, en général un parent en `relative`.

**Syntaxe**

```css
.champ {
  position: relative; /* le repère */
}

.icone {
  position: absolute;
  top: 6px;
  left: 6px;
}

.champ input {
  width: 100%;
  padding-left: 25px; /* le texte ne passe pas sous l'icône */
}
```

**À retenir**

- Sans parent positionné, l'élément se place par rapport à toute la page.
- Le couple parent `relative` / enfant `absolute` sert à poser un élément **par-dessus** un autre : icône dans un champ, badge sur une image, coins d'une carte.
- Un élément `absolute` ne prend plus toute la largeur : il prend la taille de son contenu.

**💡 Astuces** — Dans la démo, `.champ:has(input:focus) .icone` met l'icône en gras quand le champ a le focus (voir `:has()` dans la fiche 08).

📚 [MDN – `position`](https://developer.mozilla.org/fr/docs/Web/CSS/position)

## `z-index`

**Définition** — `z-index` décide quel élément positionné passe **devant** l'autre quand ils se superposent : plus la valeur est grande, plus il est devant.

**Syntaxe**

```css
.devant {
  position: absolute;
  z-index: 2; /* auto (défaut) | nombre entier, même négatif */
}
```

**À retenir**

- Sans `z-index`, le dernier élément du HTML passe devant.
- `z-index` ne fonctionne que sur un élément positionné (`relative`, `absolute`, `fixed`, `sticky`) ou un enfant de flex / grid.

📚 [MDN – `z-index`](https://developer.mozilla.org/fr/docs/Web/CSS/z-index)

## `position: fixed`

**Définition** — Un élément en `fixed` est fixé par rapport à l'**écran** : il reste visible au même endroit pendant le défilement.

**Syntaxe**

```css
.retour-haut {
  position: fixed;
  bottom: 20px;
  right: 20px;
  z-index: 999;
}
```

**À retenir**

- Il sort du flux, comme `absolute`.
- Usages : bouton « Haut de la page », lien d'aide, bandeau de cookies.

📚 [MDN – `position`](https://developer.mozilla.org/fr/docs/Web/CSS/position)

## `position: sticky`

**Définition** — Un élément en `sticky` reste dans le flux, puis se « colle » à la position indiquée quand on fait défiler son conteneur.

**Syntaxe**

```css
.defilement {
  height: 120px;
  overflow: auto;
}

.collant {
  position: sticky;
  top: 0;
}
```

**À retenir**

- Il faut **toujours** une position (`top: 0`), sinon il ne colle pas.
- Il ne colle que tant que son conteneur est visible.
- Usages : en-tête de page ou de tableau qui reste en haut.

📚 [MDN – `position`](https://developer.mozilla.org/fr/docs/Web/CSS/position)

## `display: flex`

**Définition** — `display: flex`, placé sur le **parent**, aligne ses enfants côte à côte sur une ligne. Les propriétés de Flexbox se placent ensuite soit sur le parent (conteneur), soit sur les enfants.

**Syntaxe**

```css
.flex {
  display: flex;
}
```

**À retenir**

- `display: flex` se met sur le **parent**, pas sur les éléments à aligner.
- Seuls les enfants **directs** deviennent des éléments flex.

📚 [MDN – Flexbox](https://developer.mozilla.org/fr/docs/Learn/CSS/CSS_layout/Flexbox)

## `justify-content`

**Définition** — `justify-content` répartit l'espace entre les enfants sur l'**axe principal** (horizontal par défaut).

**Syntaxe**

```css
.between { justify-content: space-between; } /* collés aux bords, espace entre eux */
.around  { justify-content: space-around; }  /* espace autour de chacun */
.evenly  { justify-content: space-evenly; }  /* espaces tous égaux */
.centre  { justify-content: center; }
```

**À retenir**

- Valeurs utiles aussi : `flex-start` (défaut), `flex-end`.
- En `flex-direction: column`, l'axe principal devient vertical.

📚 [MDN – `justify-content`](https://developer.mozilla.org/fr/docs/Web/CSS/justify-content)

## `align-items`

**Définition** — `align-items` aligne les enfants sur l'**axe secondaire** (vertical par défaut).

**Syntaxe**

```css
.haut      { height: 100px; }
.start     { align-items: start; }
.ai-center { align-items: center; }
.end       { align-items: end; }
```

**À retenir**

- Le parent doit être plus haut que ses enfants pour voir l'effet.
- `justify-content: center` + `align-items: center` = un élément centré au milieu du parent.

📚 [MDN – `align-items`](https://developer.mozilla.org/fr/docs/Web/CSS/align-items)

## `flex-direction`

**Définition** — `flex-direction` choisit l'axe principal : en ligne (`row`, défaut) ou en colonne (`column`), dans l'ordre normal ou inversé (`-reverse`).

**Syntaxe**

```css
.row            { flex-direction: row; }
.column         { flex-direction: column; }
.row-reverse    { flex-direction: row-reverse; }
.column-reverse { flex-direction: column-reverse; }
```

**À retenir**

- En `column`, `justify-content` agit à la verticale et `align-items` à l'horizontale.
- `-reverse` inverse l'affichage, pas l'ordre dans le HTML.

📚 [MDN – `flex-direction`](https://developer.mozilla.org/fr/docs/Web/CSS/flex-direction)

## `flex-grow`

**Définition** — `flex-grow`, placé sur un **enfant**, indique quelle part de l'espace **restant** il prend.

**Syntaxe**

```css
.size-fixe { width: 250px; }
.grow-1    { flex-grow: 1; }
.grow-2    { flex-grow: 2; } /* reçoit deux fois plus d'espace restant que .grow-1 */
```

**À retenir**

- Valeur par défaut : `0` (l'enfant ne grandit pas).
- On partage l'espace **restant**, pas la largeur totale : `flex-grow: 2` ne veut pas dire « deux fois plus large ».

📚 [MDN – `flex-grow`](https://developer.mozilla.org/fr/docs/Web/CSS/flex-grow)

## `flex-shrink`

**Définition** — `flex-shrink` indique si un enfant peut **rétrécir** quand la place manque.

**Syntaxe**

```css
.ne-retrecit-pas {
  flex-shrink: 0;
}
```

**À retenir**

- Valeur par défaut : `1` (l'enfant rétrécit) ; avec `0`, il garde sa taille.
- Utile pour une carte ou une image qui doit garder sa largeur fixe.

📚 [MDN – `flex-shrink`](https://developer.mozilla.org/fr/docs/Web/CSS/flex-shrink)

## `flex-basis`

**Définition** — `flex-basis` est la taille de **départ** d'un enfant, avant que l'espace restant soit partagé : comme un `width`, mais pour Flexbox.

**Syntaxe**

```css
.base {
  flex-basis: 500px;
}
```

**À retenir**

- Dans un conteneur `row`, `flex-basis` l'emporte sur `width`.

📚 [MDN – `flex-basis`](https://developer.mozilla.org/fr/docs/Web/CSS/flex-basis)

## Le raccourci `flex`

**Définition** — `flex` regroupe les trois propriétés précédentes : `flex: grow shrink basis`.

**Syntaxe**

```css
.remplit { flex: 1; }          /* = flex: 1 1 0 : prend toute la place restante */
.fixe    { flex: 0 0 350px; }  /* ne grandit pas, ne rétrécit pas, 350px */
```

**À retenir**

- `flex: 1` est la valeur la plus courante : « prends tout l'espace disponible ».

📚 [MDN – `flex`](https://developer.mozilla.org/fr/docs/Web/CSS/flex)

## `flex-wrap` et `gap`

**Définition** — `flex-wrap: wrap` fait passer les enfants à la ligne quand il n'y a plus de place. `gap` ajoute un espace entre les enfants.

**Syntaxe**

```css
.wrap {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  justify-content: center;
}
```

**À retenir**

- Sans `flex-wrap`, les enfants rétrécissent tous pour tenir sur une seule ligne.
- `gap` remplace les marges entre éléments et fonctionne aussi en Grid.
- Exemple type : un menu (`nav` en flex, logo à gauche, liens à droite avec `justify-content: space-between`).

📚 [MDN – `flex-wrap`](https://developer.mozilla.org/fr/docs/Web/CSS/flex-wrap)

## `grid-template-columns`

**Définition** — `display: grid` découpe le parent en grille ; `grid-template-columns` définit le nombre et la largeur des colonnes. L'unité `fr` représente une part de l'espace disponible.

**Syntaxe**

```css
.grille {
  display: grid;
  grid-template-columns: repeat(3, 1fr); /* = 1fr 1fr 1fr */
  gap: 10px;
}

.unites {
  grid-template-columns: 150px 1fr 2fr;
}
```

**À retenir**

- Les enfants se rangent automatiquement, case par case, ligne par ligne.
- Les tailles fixes (`px`) sont calculées en premier ; les `fr` se partagent le reste.
- Règle simple : **flex pour une dimension** (une ligne ou une colonne), **grid pour deux dimensions** (lignes et colonnes : galerie, catalogue, mise en page complète).

📚 [MDN – Grilles CSS](https://developer.mozilla.org/fr/docs/Learn/CSS/CSS_layout/Grids)

## `grid-template-rows`

**Définition** — Même principe que `grid-template-columns`, pour la hauteur des lignes.

**Syntaxe**

```css
.rangees {
  grid-template-rows: repeat(2, 80px);
}
```

**À retenir**

- Les lignes qui dépassent celles définies sont créées automatiquement, à la hauteur de leur contenu.

📚 [MDN – `grid-template-rows`](https://developer.mozilla.org/fr/docs/Web/CSS/grid-template-rows)

## `grid-column`

**Définition** — `grid-column`, placé sur un enfant, indique les colonnes qu'il occupe : un nombre de colonnes (`span`) ou une ligne de début et de fin.

**Syntaxe**

```css
.double {
  grid-column: span 2; /* s'étend sur 2 colonnes */
}

.bloc-large {
  grid-column: 1 / 3;  /* de la ligne 1 à la ligne 3 */
}
```

**À retenir**

- Les numéros désignent les **lignes** qui séparent les colonnes : 3 colonnes = lignes 1 à 4.
- `1 / 3` occupe donc **deux** colonnes.

📚 [MDN – `grid-column`](https://developer.mozilla.org/fr/docs/Web/CSS/grid-column)

## `grid-row`

**Définition** — `grid-row` fait la même chose que `grid-column`, sur les lignes de la grille.

**Syntaxe**

```css
.double {
  grid-column: span 2;
  grid-row: span 2; /* s'étend aussi sur 2 lignes */
}
```

**À retenir**

- Combiné à `grid-column`, il crée un bloc qui couvre plusieurs cases dans les deux sens.

📚 [MDN – `grid-row`](https://developer.mozilla.org/fr/docs/Web/CSS/grid-row)

## `grid-template-areas`

**Définition** — `grid-template-areas` « dessine » la mise en page avec des noms de zones ; chaque élément est ensuite placé dans sa zone avec `grid-area`.

**Syntaxe**

```css
.page {
  display: grid;
  grid-template-areas:
    "h h"
    "a m"
    "f f";
  grid-template-columns: 200px 1fr;
}

.page header { grid-area: h; }
.page aside  { grid-area: a; }
.page main   { grid-area: m; }
.page footer { grid-area: f; }
```

**À retenir**

- Chaque chaîne de caractères est une ligne de la grille ; un même nom répété = zone étendue.
- Toutes les lignes doivent avoir le même nombre de cellules, et chaque zone doit former un rectangle.
- Idéal pour la mise en page générale d'un site : header / aside / main / footer.

📚 [MDN – `grid-template-areas`](https://developer.mozilla.org/fr/docs/Web/CSS/grid-template-areas)
