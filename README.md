<!-- auto:entete -->
# HTML – Formation TOSA 2026

> Démonstrations commentées, énoncés et corrections d'exercices du module **HTML** de la formation **TOSA 2026** chez **Bruxelles Formation** (septembre – octobre 2026).

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
<!-- /auto:entete -->

---

<!-- auto:objectifs -->
## 🎯 Objectifs

À la fin de ce module, l'apprenant est capable de :

- **structurer une page HTML** : squelette, titres, paragraphes, listes, liens et images ;
- **organiser un site multipage** avec les balises de structure (`header`, `nav`, `main`, `footer`) et **lui appliquer une feuille CSS** (sélecteurs, `margin` / `padding`, variables) ;
- **construire des tableaux** organisés (`caption`, `thead`, `tbody`, `tfoot`, `scope`) et fusionner des cellules ;
- **créer des formulaires** avec les bons types de champs et les attributs de validation ;
- **choisir les unités, les couleurs et la typographie** (`em`, `rem`, `vw`, `hsl()`, `@font-face`, thème clair / sombre) ;
- **mettre en page** avec `position`, **Flexbox** et **Grid** ;
- **rendre une page responsive** (media queries, mobile first) et utiliser le HTML avancé (`data-*`, vidéo, SVG) ;
- **cibler des états et des parties d'éléments** avec les **pseudo-classes** et les **pseudo-éléments**.
<!-- /auto:objectifs -->

<!-- auto:prerequis -->
## 📋 Prérequis

- Aucune connaissance préalable en développement web : le module part de zéro.
- Un navigateur récent (Chrome, Firefox ou Edge) et ses outils de développement (`F12`).
- [Visual Studio Code](https://code.visualstudio.com/) avec l'extension [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) (recommandée).
<!-- /auto:prerequis -->

<!-- auto:contenu -->
## 📂 Contenu

```text
BF_Tosa2026__HTML/
├── demonstrations/   → démos commentées (7 démos)
├── exercices/        → énoncés (exercices.md) et corrections (exo01 à exo06)
└── self study/       → CV en HTML puis en CSS (énoncé en commentaire et correction)
```

### Démonstrations

| Dossier | Notions abordées |
|---|---|
| [`demonstrations/01_base`](./demonstrations/01_base) | Squelette HTML, commentaires, paragraphes, titres `h1`–`h6`, `strong` / `em` / `mark`, listes `ul` / `ol` / `dl`, liens et ancres, images et `figure` ; premières règles CSS : `margin`, `padding`, variables, `@import`, `@font-face` |
| [`demonstrations/02_stucture`](./demonstrations/02_stucture) | Site multipage, balises `header` / `nav` / `main` / `footer`, mise en page avec Flexbox, `calc()`, `vw` / `vh` |
| [`demonstrations/03_tableaux`](./demonstrations/03_tableaux) | `table`, `tr`, `td`, `th` + `scope`, `caption`, `thead` / `tbody` / `tfoot`, `colspan` / `rowspan`, `border-collapse`, `caption-side` |
| [`demonstrations/04_formulaire`](./demonstrations/04_formulaire) | `form` (`method`, `action`, `enctype`), `label`, types d'`input`, radios et cases à cocher, `select` / `optgroup`, `textarea`, `datalist`, boutons, `placeholder`, attributs de validation, `readonly` / `disabled` |
| [`demonstrations/05_unites_selecteurs`](./demonstrations/05_unites_selecteurs) | Unités `px`, `em`, `rem`, `%`, `vw` / `vh`, notations de couleurs, `font-weight` / `font-style` / `text-transform`, `prefers-color-scheme`, pseudo-classes (`:nth-child()`, `:hover`, `:focus`…) et pseudo-éléments (`::before`, `::first-letter`…) |
| [`demonstrations/06_position_flex_grid`](./demonstrations/06_position_flex_grid) | `position` (`relative`, `absolute`, `fixed`, `sticky`), `z-index`, Flexbox (`justify-content`, `align-items`, `flex-direction`, `flex-grow` / `flex-shrink` / `flex-basis`, `flex-wrap`, `gap`), Grid (`grid-template-columns` / `rows`, `fr`, `grid-column`, `grid-template-areas`), `:has()` |
| [`demonstrations/07_responsive_html_avance`](./demonstrations/07_responsive_html_avance) | `meta viewport`, media queries en mobile first, images fluides, `display` `block` / `inline` / `inline-block`, attributs booléens, `data-*` et `attr()`, `video`, SVG, `@font-face` et Google Fonts |
<!-- /auto:contenu -->

<!-- auto:theorie -->
## 📖 Théorie

| Fiche | Thème |
|---|---|
| [`theorie/01-bases-html.md`](./theorie/01-bases-html.md) | Les bases du HTML |
| [`theorie/02-structure-et-bases-css.md`](./theorie/02-structure-et-bases-css.md) | Structure d'un site et bases du CSS |
| [`theorie/03-tableaux.md`](./theorie/03-tableaux.md) | Les tableaux |
| [`theorie/04-formulaires.md`](./theorie/04-formulaires.md) | Les formulaires |
| [`theorie/05-unites-couleurs-typographie.md`](./theorie/05-unites-couleurs-typographie.md) | Unités, couleurs et typographie |
| [`theorie/06-position-flexbox-grid.md`](./theorie/06-position-flexbox-grid.md) | Position, Flexbox et Grid |
| [`theorie/07-responsive-et-html-avance.md`](./theorie/07-responsive-et-html-avance.md) | Responsive et HTML avancé |
| [`theorie/08-pseudo-classes-et-pseudo-elements.md`](./theorie/08-pseudo-classes-et-pseudo-elements.md) | Pseudo-classes et pseudo-éléments |
<!-- /auto:theorie -->

<!-- auto:exercices -->
## 📝 Exercices

Tous les énoncés sont dans [`exercices/exercices.md`](./exercices/exercices.md).

| Énoncé | Thème |
|---|---|
| [1. Les éléments de base](./exercices/exercices.md#1-les-éléments-de-base) | Page de présentation : titres, paragraphes |
| [2. Les tableaux](./exercices/exercices.md#2-les-tableaux) | Bon de commande, horaire avec cellules fusionnées, mise en forme CSS |
| [3. Menu de navigation et carte du café](./exercices/exercices.md#3-menu-de-navigation-et-carte-du-café) | Menu Flexbox, pseudo-classes et pseudo-éléments, unités et couleurs |
| [4. Formulaire d'inscription avec icônes](./exercices/exercices.md#4-formulaire-dinscription-avec-icônes) | Formulaire, icônes positionnées en `relative` / `absolute`, `fixed` |
| [5. Mise en page d'un jeu de cartes](./exercices/exercices.md#5-mise-en-page-dun-jeu-de-cartes) | Grid avec `grid-template-areas`, Flexbox, `position` |
| [6. Le refuge "Les Pattes Libres"](./exercices/exercices.md#6-le-refuge-les-pattes-libres) | Site responsive mobile first, SVG, `data-*`, vidéo, formulaire |
| [`self study/cv-html/index.html`](./self%20study/cv-html/index.html) | Self study : CV en HTML (énoncé en commentaire en haut du fichier) |
| [`self study/cv-css/index.html`](./self%20study/cv-css/index.html) | Self study : CV mis en forme en CSS (énoncé en commentaire en haut du fichier) |
<!-- /auto:exercices -->

<!-- auto:corrections -->
## ✅ Corrections

| Correction | Exercice |
|---|---|
| [`exercices/exo01`](./exercices/exo01) | 1. Les éléments de base |
| [`exercices/exo02`](./exercices/exo02) | 2. Les tableaux |
| [`exercices/exo03`](./exercices/exo03) | 3. Menu de navigation et carte du café |
| [`exercices/exo04`](./exercices/exo04) | 4. Formulaire d'inscription avec icônes |
| [`exercices/exo05`](./exercices/exo05) | 5. Mise en page d'un jeu de cartes (bonus compris) |
| [`exercices/exo06`](./exercices/exo06) | 6. Le refuge "Les Pattes Libres" |
| [`self study/cv-html`](./self%20study/cv-html) | Self study : CV en HTML |
| [`self study/cv-css`](./self%20study/cv-css) | Self study : CV en CSS |
<!-- /auto:corrections -->

<!-- auto:lancer -->
## ▶️ Lancer le code

```bash
git clone https://github.com/QuentinGeerts/BF_Tosa2026__HTML.git
cd BF_Tosa2026__HTML
code .
```

- Aucune installation ni compilation : chaque démo et chaque correction est une page HTML statique.
- Ouvrez le fichier `index.html` (ou `page1.html` pour la démo 01) dans le navigateur, ou faites un clic droit → **Open with Live Server** dans VS Code pour un rechargement automatique à chaque sauvegarde.
- Démos 06 et 07 : une connexion internet est nécessaire pour les icônes Font Awesome, les polices Google Fonts et les images d'exemple.
<!-- /auto:lancer -->

<!-- auto:journal -->
## 🗓️ Journal des séances

| Date | Vu en séance |
|---|---|
| 28 septembre 2026 | Squelette d'une page HTML, paragraphes, titres, mise en forme du texte, listes, liens et images ; énoncé : les éléments de base ; correction : exercice 1 |
| 1 octobre 2026 | Premières règles CSS (`margin`, `padding`, variables, `@import`, `@font-face`), site multipage avec `header` / `nav` / `main` / `footer` ; correction : self study CV HTML et CV CSS |
| 5 octobre 2026 | Tableaux (`thead` / `tbody` / `tfoot`, `colspan` / `rowspan`), formulaires (types de champs, choix, validation) ; énoncé : les tableaux ; correction : exercice 2 |
| 7 octobre 2026 | Unités, couleurs, typographie, thème clair / sombre, pseudo-classes et pseudo-éléments ; énoncé : menu de navigation et carte du café |
| 12 octobre 2026 | `position`, `z-index`, Flexbox et Grid ; énoncés : formulaire d'inscription avec icônes, jeu de cartes ; correction : exercice 3 |
| 15 octobre 2026 | Responsive (media queries, mobile first), `display` block / inline, attributs booléens, `data-*`, vidéo, SVG ; énoncé : le refuge "Les Pattes Libres" ; corrections : exercices 4, 5 et 6 |
<!-- /auto:journal -->

<!-- auto:ressources -->
## 📚 Ressources

- [MDN – Structure de base d'un document HTML](https://developer.mozilla.org/fr/docs/Learn/HTML/Introduction_to_HTML/Getting_started)
- [MDN – Référence des éléments HTML](https://developer.mozilla.org/fr/docs/Web/HTML/Element)
- [MDN – Les tableaux HTML](https://developer.mozilla.org/fr/docs/Learn/HTML/Tables)
- [MDN – Formulaires web](https://developer.mozilla.org/fr/docs/Learn/Forms)
- [MDN – Sélecteurs CSS](https://developer.mozilla.org/fr/docs/Web/CSS/CSS_selectors)
- [MDN – Le modèle de boîte](https://developer.mozilla.org/fr/docs/Learn/CSS/Building_blocks/The_box_model)
- [MDN – Valeurs et unités CSS](https://developer.mozilla.org/fr/docs/Learn/CSS/Building_blocks/Values_and_units)
- [MDN – Pseudo-classes](https://developer.mozilla.org/fr/docs/Web/CSS/Pseudo-classes)
- [MDN – Pseudo-éléments](https://developer.mozilla.org/fr/docs/Web/CSS/Pseudo-elements)
- [MDN – position](https://developer.mozilla.org/fr/docs/Web/CSS/position)
- [MDN – Flexbox](https://developer.mozilla.org/fr/docs/Learn/CSS/CSS_layout/Flexbox)
- [MDN – Grilles CSS](https://developer.mozilla.org/fr/docs/Learn/CSS/CSS_layout/Grids)
- [MDN – Media queries](https://developer.mozilla.org/fr/docs/Web/CSS/CSS_media_queries/Using_media_queries)
- [W3C – Markup Validation Service](https://validator.w3.org/)
<!-- /auto:ressources -->

<!-- auto:contexte -->
## 🏫 Contexte

| | |
|---|---|
| **Organisme** | Bruxelles Formation |
| **Formation** | TOSA 2026 |
| **Module** | HTML |
| **Session** | septembre – octobre 2026 |
| **Formateur** | Quentin Geerts |
<!-- /auto:contexte -->
