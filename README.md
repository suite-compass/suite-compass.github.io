# Com'Pass

[Com'Pass](https://suite-compass.github.io/) réunit cinq outils et deux jeux
gratuits. Un navigateur suffit, sans compte ni installation.

> on se comprend

## Les sept applications

Chaque carte est un lien unique. Le logo, le nom et une action courte permettent
de choisir une application. La taille des cartes suit trois niveaux : Com'On en
grand, puis Meet'On, Pictool, Read'On et Time'On, puis les deux jeux, plus discrets.
Sur chaque ligne, les applications sont rangées par ordre alphabétique. Les quatre
outils tiennent sur une ligne, ou sur deux lignes de deux quand la place manque. Sur
téléphone, les sept cartes se suivent dans le même ordre, en une colonne.

### Les outils

**[Com'On](https://suite-compass.github.io/comon/)** permet de parler avec
des pictogrammes ou des photos. L'application lit le message à voix haute.
([dépôt](https://github.com/suite-compass/comon))

**[Meet'On](https://suite-compass.github.io/meeton/)** aide à mieux se comprendre au
quotidien, avec des scènes dessinées. Dans Scènes, on choisit quoi faire et on voit
la suite. Dans Histoires, on remet les cartes dans l'ordre. Dans Indices, on cherche
ce qu'un signe peut vouloir dire. Il y a quatre niveaux, et chacun peut créer ses
propres scènes et histoires.
([dépôt](https://github.com/suite-compass/meeton))

**[Pictool](https://suite-compass.github.io/pictool/)** permet de créer et
d'imprimer des séquentiels, des cartes à découper, des tableaux de langage
assisté, des plannings et des calendriers avec des pictogrammes ARASAAC ou
des photos. Les supports s'exportent en PDF au format A4 ou A3.
([dépôt](https://github.com/suite-compass/pictool))

**[Read'On](https://suite-compass.github.io/readon/)** permet de lire et de
compter avec des images. Quatre petits jeux reprennent les mots du quotidien, à
quatre niveaux choisis librement, et chacun peut ajouter ses propres mots.
([dépôt](https://github.com/suite-compass/readon))

**[Time'On](https://suite-compass.github.io/timeon/)** montre le temps qui
reste, l'activité suivante et le déroulement de la journée.
([dépôt](https://github.com/suite-compass/timeon))

### Les jeux

Chacun joue à son rythme, sans score ni limite de temps.

**[Calm'On](https://suite-compass.github.io/calmon/)** propose cinq jeux à
toucher. On peut notamment faire couler du sable, éclater des bulles ou mélanger
des couleurs. ([dépôt](https://github.com/suite-compass/calmon))

**[Fun'On](https://suite-compass.github.io/funon/)** réunit cinq jeux.
Briques permet de construire. Dessin propose des feuilles libres, des coloriages
et des tracés. Échelles est le jeu des serpents et des échelles, seul ou jusqu'à
quatre, pour jouer ensemble et attendre son tour. Métro permet de conduire une
rame ou de la laisser avancer. Paires fait retrouver des images identiques, en
paires, au loto ou parmi beaucoup d'autres, avec des pictogrammes ARASAAC ou des
photos.
([dépôt](https://github.com/suite-compass/funon))

## Les deux volets et la fenêtre À propos

Sous les cartes, deux volets indépendants sont fermés au départ.

- **Vie privée** explique ce que reçoivent ARASAAC et les fournisseurs de voix,
  comment les photos sont conservées et ce que journalise GitHub Pages.
- **La clé de Fitzgerald** présente les huit couleurs des tableaux de langage
  assisté de Pictool. Com'On reprend ce principe avec quelques couleurs différentes.

Le bouton **À propos**, en haut de la page, ouvre une fenêtre qui présente le
public de la suite et les crédits.

## Le dépôt

| Fichier | Rôle |
|---|---|
| `index.html` | La page : contenu, styles propres à l'accueil et script. **Aucune dépendance externe.** |
| `suite.css` | Le logo, la barre et la fenêtre À propos, communs aux huit dépôts de la suite. Une modification se recopie dans les sept autres. |
| `compass-logo.svg` | La marque Com'Pass, en fichier autonome. La page embarque la même image en SVG en ligne, pour l'en-tête et le favicon. |

Le dépôt ne contient que ce qui est publié : les brouillons et les documents de
travail restent en local, écartés par le `.gitignore`.

Ouvrez `index.html` dans un navigateur. Il n'y a rien à installer ni à compiler.
Les liens des cartes ouvrent les applications publiées, même depuis le fichier
local.

Les couleurs des cartes et les deux thèmes sont définis au début du CSS.
La page suit le thème du système jusqu'à ce qu'on choisisse le thème clair
ou sombre. Le navigateur mémorise ce choix sous la clé `theme`.

Les cartes sont des liens HTML et les volets utilisent `details` et `summary`.
La touche Tab parcourt les boutons de l'en-tête, les sept applications puis les
volets. Entrée ouvre un lien. Entrée ou Espace ouvre et referme un volet.
Sur écran tactile, `touch-action: manipulation` conserve le zoom à deux doigts
et évite le zoom accidentel par double appui.

## Mise en ligne

Le dépôt s'appelle `suite-compass.github.io`, donc GitHub Pages le publie
automatiquement à la racine du domaine depuis la branche `main`. Un `git push`
suffit ; la mise à jour est visible au bout d'une minute environ.

## Crédits

Les symboles pictographiques utilisés sont la propriété du Gouvernement d'Aragon
et ont été créés par Sergio Palao pour [ARASAAC](https://arasaac.org), qui les
distribue sous licence Creative Commons (BY-NC-SA).

La page utilise la police du système et ne fait aucune requête extérieure.

Conçu par Julien, éducateur spécialisé — développé avec l'assistance de Claude
(Anthropic) et de ChatGPT (OpenAI).

## Licence

Le code de ce dépôt est sous licence **MIT**, au nom de Julien Verstraet — voir
[LICENSE](LICENSE). N'importe qui peut l'utiliser, l'héberger, le modifier et le
redistribuer, sans rien demander ni rien devoir ; en contrepartie il est fourni
sans garantie.

Com'Pass n'affiche aucun pictogramme : c'est une page de présentation. Ceux
qu'utilisent Pictool, Com'On, Time'On, Read'On, Meet'On et le jeu Paires de Fun'On
proviennent d'ARASAAC et restent sous CC BY-NC-SA, comme indiqué dans les crédits
ci-dessus. Calm'On, les autres jeux de Fun'On et les scènes de Meet'On n'en emploient
aucun : tout y est dessiné par le code.
