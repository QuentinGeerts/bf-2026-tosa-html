# Les formulaires

> Démos : [`demonstrations/04_formulaire`](../demonstrations/04_formulaire), [`demonstrations/07_responsive_html_avance`](../demonstrations/07_responsive_html_avance)

Un formulaire permet à l'utilisateur d'**envoyer des données** : inscription, recherche, contact. Le HTML fournit les champs et une première validation, sans JavaScript.

## L'élément `form`

**Définition** — `form` regroupe les champs et les envoie quand on clique sur le bouton d'envoi. `action` indique la page qui reçoit les données, `method` la façon de les envoyer.

**Syntaxe**

```html
<form method="get" action="index.html">
  ...
  <button>Envoyer</button>
</form>

<!-- Pour envoyer des fichiers -->
<form method="post" action="upload.php" enctype="multipart/form-data">
```

**À retenir**

- `GET` (par défaut) : les données passent dans l'**URL** (`?prenom=Quentin`) ; pour une recherche.
- `POST` : les données passent dans le **corps de la requête** HTTP ; pour des données sensibles ou volumineuses.
- `enctype="multipart/form-data"` est obligatoire pour téléverser un fichier.
- Seuls les champs qui ont un attribut `name` sont envoyés.

📚 [MDN – `<form>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/form)

## `label`

**Définition** — `label` est le texte qui décrit un champ. Il est relié au champ par son attribut `for`, qui reprend l'`id` du champ.

**Syntaxe**

```html
<label for="prenom-id">Prénom:</label>
<input type="text" name="prenom" id="prenom-id" />

<!-- Ou le champ à l'intérieur du label -->
<label for="nom">
  Nom:
  <input type="text" name="nom" id="nom" />
</label>
```

**À retenir**

- Cliquer sur le `label` place le curseur dans le champ (ou coche la case).
- Les lecteurs d'écran lisent le `label` quand le champ reçoit le focus : chaque champ en a un.
- `id` sert au `label` (et au CSS), `name` sert à l'envoi des données.

📚 [MDN – `<label>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/label)

## Les types de champs `input`

**Définition** — `input` crée un champ de saisie. Son attribut `type` change son comportement et son clavier sur mobile : texte, e-mail, mot de passe, nombre, date, couleur, fichier…

**Syntaxe**

```html
<input type="text" name="prenom" />
<input type="email" name="email" />
<input type="password" name="password" />
<input type="number" name="age" />
<input type="range" name="range" min="0" max="5" step="1" />
<input type="date" name="date" />
<input type="time" name="heure" />
<input type="datetime-local" name="dateheure" />
<input type="color" name="couleur" />
<input type="file" name="file" />
<input type="hidden" name="id" value="0123456789" />
```

**À retenir**

- Le bon type donne une validation gratuite (`email` vérifie la présence d'un `@`) et un clavier adapté sur mobile.
- `password` masque la saisie, mais n'apporte aucune sécurité à l'envoi.
- `hidden` envoie une valeur que l'utilisateur ne voit pas (mais qu'il peut lire dans le code source).
- Autres types utiles : `tel`, `url`, `search`.

📚 [MDN – `<input>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/input)

## Boutons radio et cases à cocher

**Définition** — Les boutons radio (`type="radio"`) permettent **un seul** choix dans un groupe ; les cases à cocher (`type="checkbox"`) permettent **plusieurs** choix.

**Syntaxe**

```html
<label for="html">
  <input type="radio" name="demande" id="html" value="html" checked />
  HTML
</label>
<label for="css">
  <input type="radio" name="demande" id="css" value="css" />
  CSS
</label>

<label for="css-demandes">
  <input type="checkbox" name="css" id="css-demandes" checked />
  CSS
</label>
```

**À retenir**

- Les radios d'un même groupe ont **le même `name`** : c'est ce qui les rend exclusifs.
- `value` est la valeur envoyée ; sans elle, une case cochée envoie `on`.
- `checked` coche la case par défaut.

📚 [MDN – `<input type="radio">`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/input/radio)

## Listes déroulantes

**Définition** — `select` crée une liste déroulante ; chaque choix est une `option`. `optgroup` regroupe des options sous un titre.

**Syntaxe**

```html
<label for="countries">Pays:</label>
<select name="country" id="countries">
  <optgroup label="Europe">
    <option value="be">Belgique</option>
    <option value="fr">France</option>
  </optgroup>
  <optgroup label="Asie">
    <option value="jp" selected>Japon</option>
  </optgroup>
</select>
```

**À retenir**

- `selected` choisit l'option affichée par défaut.
- `multiple` sur le `select` autorise plusieurs choix (avec `Ctrl`).
- Une première option vide (`<option value="">--- Sélectionner ---</option>`) oblige l'utilisateur à faire un choix conscient.

📚 [MDN – `<select>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/select)

## Zone de texte : `textarea`

**Définition** — `textarea` est un champ de texte sur plusieurs lignes (message, description).

**Syntaxe**

```html
<textarea name="description" id="description" rows="4" cols="50"></textarea>
```

```css
textarea {
  resize: vertical; /* l'utilisateur ne peut l'agrandir qu'en hauteur */
}
```

**À retenir**

- Contrairement à `input`, `textarea` a une balise fermante ; son contenu par défaut s'écrit entre les deux.
- `rows` et `cols` donnent la taille de départ en lignes et en caractères.

📚 [MDN – `<textarea>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/textarea)

## Suggestions de saisie : `datalist`

**Définition** — `datalist` propose une liste de suggestions pour un champ texte, tout en laissant l'utilisateur écrire autre chose.

**Syntaxe**

```html
<input type="text" name="nav" id="nav" list="navigateurs" />

<datalist id="navigateurs">
  <option value="Chrome"></option>
  <option value="Firefox"></option>
  <option value="Edge"></option>
</datalist>
```

**À retenir**

- L'attribut `list` du champ reprend l'`id` de la `datalist`.
- Différence avec `select` : la saisie reste libre.

📚 [MDN – `<datalist>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/datalist)

## Boutons

**Définition** — `button` crée un bouton. Son `type` décide de son action : `submit` envoie le formulaire, `reset` le vide, `button` ne fait rien seul (il sert au JavaScript).

**Syntaxe**

```html
<button type="submit">Envoyer</button>
<button type="reset">Effacer</button>
<button type="button">Action JS</button>
```

**À retenir**

- Dans un `form`, un `button` sans `type` est un `submit`.
- `formmethod="post"` sur un bouton remplace la `method` du formulaire pour ce bouton.

📚 [MDN – `<button>`](https://developer.mozilla.org/fr/docs/Web/HTML/Element/button)

## Texte indicatif : `placeholder`

**Définition** — `placeholder` affiche un texte grisé dans un champ vide, pour donner un exemple de saisie.

**Syntaxe**

```html
<input type="text" name="text" id="text" placeholder="Texte informatif..." />
```

**À retenir**

- Le `placeholder` disparaît dès qu'on écrit : il ne remplace **pas** le `label`.
- `value` remplit réellement le champ (et est envoyé) ; `placeholder` n'est jamais envoyé.

📚 [MDN – `placeholder`](https://developer.mozilla.org/fr/docs/Web/HTML/Attributes/placeholder)

## Attributs de validation

**Définition** — Des attributs HTML empêchent l'envoi du formulaire tant que la saisie ne respecte pas une règle : champ obligatoire, longueur, valeur minimale et maximale, format.

**Syntaxe**

```html
<input type="text" name="pseudo" required minlength="3" maxlength="15" />
<input type="number" name="age" min="0" max="150" step="0.001" />
<input type="text" name="cp" pattern="[0-9]{4}" required />
```

**À retenir**

- `required` : champ obligatoire.
- `minlength` / `maxlength` : nombre de caractères ; `min` / `max` / `step` : valeurs d'un nombre ou d'une date.
- `pattern` : expression régulière que la saisie doit respecter (`[0-9]{4}` = 4 chiffres, code postal belge).
- Cette validation se fait dans le navigateur ; le serveur doit toujours revérifier les données.

📚 [MDN – Validation des données de formulaire](https://developer.mozilla.org/fr/docs/Learn/Forms/Form_validation)

## `readonly` et `disabled`

**Définition** — `readonly` rend un champ non modifiable mais il est **envoyé** ; `disabled` le grise, le rend inutilisable et il n'est **pas envoyé**.

**Syntaxe**

```html
<input type="text" name="id" id="id" value="42" readonly />
<input type="text" name="test" id="test" value="42" disabled />
<button disabled>Envoyer désactivé</button>
```

**À retenir**

- Ce sont des **attributs booléens** : leur simple présence les active, sans valeur (voir la fiche 07).
- `disabled` fonctionne aussi sur les boutons, les `select` et les `textarea`.

📚 [MDN – `disabled`](https://developer.mozilla.org/fr/docs/Web/HTML/Attributes/disabled)
