# Responsive et HTML avancé

> Démo : [`demonstrations/07_responsive_html_avance`](../demonstrations/07_responsive_html_avance)

Un site responsive s'adapte à la taille de l'écran : téléphone, tablette, ordinateur. Cette fiche couvre aussi plusieurs éléments et attributs HTML plus avancés : `display`, attributs booléens, `data-*`, vidéo et SVG.

## La balise `meta viewport`

**Définition** — `<meta name="viewport">` indique au navigateur mobile d'utiliser la largeur réelle de l'écran au lieu de simuler un écran d'ordinateur.

**Syntaxe**

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
```

**À retenir**

- Indispensable pour le responsive : sans elle, le mobile affiche la version ordinateur dézoomée et les media queries ne se déclenchent pas comme prévu.
- Elle fait partie du squelette généré par `!` + `Tab` dans VS Code.

📚 [MDN – `<meta name="viewport">`](https://developer.mozilla.org/fr/docs/Web/HTML/Viewport_meta_tag)

## Media queries et mobile first

**Définition** — Une media query applique des règles CSS seulement si une condition est vraie, par exemple une largeur d'écran minimale. En **mobile first**, on écrit d'abord le style du mobile, puis on ajoute des règles pour les écrans plus grands avec `min-width`.

**Syntaxe**

```css
/* Mobile : 1 colonne */
.cartes {
  display: grid;
  grid-template-columns: 1fr;
  gap: 10px;
}

/* À partir de 600px (tablette) : 2 colonnes */
@media (min-width: 600px) {
  .cartes {
    grid-template-columns: repeat(2, 1fr);
  }
}

/* À partir de 1000px (ordinateur) : 4 colonnes */
@media (min-width: 1000px) {
  .cartes {
    grid-template-columns: repeat(4, 1fr);
  }
}
```

**À retenir**

- Les media queries se placent **après** les règles du mobile.
- Leur ordre compte : la dernière qui s'applique écrase les précédentes, donc on les range de la plus petite à la plus grande largeur.
- Dans une media query, on ne réécrit que ce qui **change**.

**💡 Astuces** — `F12` → icône téléphone / tablette (`Ctrl + Maj + M`) pour tester les différentes largeurs sans redimensionner la fenêtre.

📚 [MDN – Utiliser les media queries](https://developer.mozilla.org/fr/docs/Web/CSS/CSS_media_queries/Using_media_queries)

## Images fluides

**Définition** — Une image fluide ne dépasse jamais de son conteneur : elle rétrécit avec lui et garde ses proportions.

**Syntaxe**

```css
.banniere {
  display: block;
  max-width: 100%;
  height: auto;
}
```

**À retenir**

- `max-width: 100%` (et non `width`) : l'image rétrécit si besoin mais n'est jamais agrandie au-delà de sa taille réelle.
- `height: auto` conserve les proportions.

📚 [MDN – Images responsives](https://developer.mozilla.org/fr/docs/Learn/HTML/Multimedia_and_embedding/Responsive_images)

## `display` : block, inline et inline-block

**Définition** — Chaque élément a un type d'affichage. **Bloc** : prend toute la largeur et commence sur une nouvelle ligne (`div`, `p`, `h1`). **En ligne** : prend la largeur de son contenu et reste dans le texte (`span`, `a`, `strong`). **inline-block** : reste en ligne mais accepte `width` et `height`.

**Syntaxe**

```css
.inline-block {
  display: inline-block;
  width: 200px;
}

.inline { display: inline; }
.block  { display: block; }
```

**À retenir**

- Un élément `inline` **ignore** `width`, `height` et les marges verticales.
- `display` change l'affichage, pas le sens de la balise : un `p` en `inline` reste un paragraphe.
- Deux classes qui modifient la même propriété : c'est la dernière **dans le CSS** qui gagne, pas l'ordre des classes dans l'attribut `class`.

📚 [MDN – `display`](https://developer.mozilla.org/fr/docs/Web/CSS/display)

## Attributs booléens

**Définition** — Un attribut booléen est vrai par sa **simple présence** : on n'écrit pas de valeur. Exemples : `required`, `checked`, `selected`, `readonly`, `disabled`.

**Syntaxe**

```html
<input type="number" name="id" id="id" readonly value="1" />
<input type="text" name="pseudo" id="pseudo" required />
<input type="checkbox" name="css" id="css" checked />
<option value="BE" selected>Belgique</option>
<button disabled>Envoyer désactivé</button>
```

**À retenir**

- `disabled="false"` désactive quand même le champ : l'attribut est présent. Pour le réactiver, il faut le **retirer**.
- Voir la fiche 04 pour la différence entre `readonly` et `disabled`.

📚 [MDN – Attributs booléens](https://developer.mozilla.org/fr/docs/Glossary/Boolean/HTML)

## Attributs `data-*`

**Définition** — Les attributs `data-*` stockent des informations personnalisées sur un élément (`data-category`, `data-price`). Le CSS peut les cibler avec un **sélecteur d'attribut** et afficher leur valeur avec `attr()`.

**Syntaxe**

```html
<ul class="products">
  <li data-category="fruit" data-price="2.50">Pommes</li>
  <li data-category="legume" data-price="1.80">Carottes</li>
</ul>
```

```css
.products li[data-category="fruit"] {
  color: seagreen;
}

.products li::after {
  content: ' - ' attr(data-price) ' €';
}
```

**À retenir**

- Le nom après `data-` est libre, en minuscules, avec des tirets.
- Le sélecteur d'attribut `[attribut="valeur"]` fonctionne avec n'importe quel attribut (`input[type="checkbox"]`).
- Ces attributs sont aussi lisibles en JavaScript (`element.dataset.price`).

📚 [MDN – Utiliser les attributs de données](https://developer.mozilla.org/fr/docs/Learn/HTML/Howto/Use_data_attributes)

## Vidéo

**Définition** — `video` intègre une vidéo dans la page. `controls` affiche les boutons de lecture, `poster` l'image affichée avant la lecture ; une ou plusieurs `source` donnent le fichier.

**Syntaxe**

```html
<video controls poster="images/poster.jpg">
  <source src="video/refuge.mp4" type="video/mp4" />
  Votre navigateur ne peut pas lire cette vidéo.
</video>
```

**À retenir**

- Le texte placé dans `video` n'est affiché que si le navigateur ne sait pas lire la vidéo (texte de secours).
- Sans `controls`, l'utilisateur ne peut ni lancer ni arrêter la vidéo.
- Choisissez des fichiers légers : une vidéo lourde ralentit la page (et GitHub refuse les fichiers de plus de 100 Mo).

📚 [MDN – `<video>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/video)

## SVG

**Définition** — Le SVG est un format d'image **vectorielle** écrit en balises, directement dans le HTML. Les formes (`rect`, `circle`, `text`…) sont placées par coordonnées dans la zone du `svg`.

**Syntaxe**

```html
<svg width="200" height="120">
  <rect x="10" y="10" width="90" height="90" fill="steelblue" />
  <circle cx="150" cy="55" r="45" fill="orange" stroke="black" stroke-width="3" />
  <text x="40" y="60" font-size="16">SVG</text>
</svg>
```

**À retenir**

- L'origine `(0, 0)` est le coin **supérieur gauche** ; `y` augmente vers le bas.
- `fill` = couleur de remplissage, `stroke` = couleur du contour.
- Une image vectorielle reste nette à toutes les tailles : idéal pour les logos et les icônes.

📚 [MDN – Introduction à SVG](https://developer.mozilla.org/fr/docs/Web/SVG/Tutorial/Introduction)
