# Les tableaux

> Démo : [`demonstrations/03_tableaux`](../demonstrations/03_tableaux)

Un tableau HTML présente des **données** en lignes et en colonnes : un bon de commande, un horaire, une liste de produits. Il ne sert pas à mettre en page un site (c'est le rôle de Flexbox et de Grid).

## Tableau de base

**Définition** — `table` crée le tableau. Il contient des lignes `tr` (table row), qui contiennent des cellules `td` (table data).

**Syntaxe**

```html
<table>
  <tr>
    <td>Geerts</td>
    <td>Quentin</td>
    <td>30 ans</td>
  </tr>
  <tr>
    <td>Geerts</td>
    <td>William</td>
    <td>23 ans</td>
  </tr>
</table>
```

**À retenir**

- Le tableau se construit **ligne par ligne** : on n'écrit jamais de colonne.
- Chaque ligne doit avoir le même nombre de cellules (en comptant les fusions).

📚 [MDN – Les bases des tableaux HTML](https://developer.mozilla.org/fr/docs/Learn/HTML/Tables/Basics)

## Organisation d'un tableau

**Définition** — Un tableau bien organisé a une légende (`caption`) et trois parties : l'en-tête `thead`, le corps `tbody` et le pied `tfoot`. Les cellules d'en-tête sont des `th` (table heading) ; l'attribut `scope` précise si elles titrent une colonne (`col`) ou une ligne (`row`).

**Syntaxe**

```html
<table>
  <caption>Légende de mon tableau</caption>
  <thead>
    <tr>
      <th scope="col">Id</th>
      <th scope="col">Nom</th>
      <th scope="col">Prix</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">1</th>
      <td>Ordinateur portable</td>
      <td>599.99 €</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <td colspan="2">Total :</td>
      <td>1799.97 €</td>
    </tr>
  </tfoot>
</table>
```

**À retenir**

- `caption` est le **premier** enfant de `table`.
- `th` s'affiche en gras et centré par défaut, mais on le choisit pour son sens, pas pour son style.
- `scope` aide les lecteurs d'écran à associer chaque cellule à son en-tête.

📚 [MDN – `<table>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/table)

## Fusion de cellules : `colspan` et `rowspan`

**Définition** — `colspan` étend une cellule sur plusieurs colonnes (vers la droite) ; `rowspan` l'étend sur plusieurs lignes (vers le bas).

**Syntaxe**

```html
<tr>
  <td colspan="4">2.1</td>
</tr>
<tr>
  <td rowspan="2">3.1</td>
  <td>3.2</td>
  <td colspan="2" rowspan="2">3.3</td>
</tr>
<tr>
  <!-- 3.1 et 3.3 occupent déjà trois places de cette ligne -->
  <td>4.2</td>
</tr>
```

**À retenir**

- Une cellule fusionnée **prend la place** des cellules qu'elle recouvre : il faut les supprimer du code.
- Avec `rowspan`, la cellule supprimée est dans la **ligne suivante**.

**💡 Astuces** — Avant d'écrire le code, dessinez le tableau et comptez les cellules de chaque ligne. Garder les cellules supprimées en commentaire (`<!-- <td>3.4</td> -->`) aide à vérifier le compte.

📚 [MDN – `<td>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/td)

## Mise en forme d'un tableau

**Définition** — Quelques propriétés CSS sont propres aux tableaux : `border-collapse` fusionne les bordures des cellules, `border-spacing` règle l'espace entre les cellules, `caption-side` place la légende au-dessus ou en dessous.

**Syntaxe**

```css
table {
  border-collapse: collapse; /* défaut : separate */
}

td {
  border: 1px solid black;
  padding: 3px 5px;
}

caption {
  caption-side: bottom; /* défaut : top */
}

.table-spacing {
  border-collapse: separate;
  border-spacing: 5px;
}
```

**À retenir**

- Sans `border-collapse: collapse`, chaque cellule a sa propre bordure : on voit des doubles traits.
- `border-spacing` ne fonctionne qu'en `border-collapse: separate`.
- La bordure se pose sur les cellules (`th`, `td`), pas seulement sur `table`.

📚 [MDN – `border-collapse`](https://developer.mozilla.org/fr/docs/Web/CSS/border-collapse)
