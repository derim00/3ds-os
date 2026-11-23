# 3DS-OS : ta NumWorks en console portable à double écran

**3DS-OS transforme l'écran d'accueil de la NumWorks (n0110, n0115 ou n0120)
en console portable à deux écrans, façon 3DS** : un écran du haut avec la
bannière de l'appli choisie et des bulles en 3D qui flottent, une charnière
avec son voyant qui respire, et un écran du bas avec la barre de raccourcis,
le carrousel d'applis et le bouton **Démarrer**. Autour, la console : stick,
croix directionnelle et boutons A B X Y qui **s'allument quand tu appuies sur
les touches**. Toutes les applis de la calculatrice passent au bleu et gris.

![Aperçu de 3DS-OS](docs/apercu.png)

<p align="center"><img src="docs/accueil.gif" alt="Démarrage, carrousel et ouverture d'une appli" width="480"></p>

> Captures prises dans le simulateur (batterie affichée à 82 %). Sur la
> calculatrice, tes jeux `.nwa` gardent leur propre icône.

## L'écran d'accueil

- **Démarrage animé** : les deux écrans sont noirs, un cube en 3D tourne,
  « 3DS-OS » apparaît, puis les écrans s'allument et les tuiles tombent une
  par une en rebondissant.
- **Écran du haut** : la bannière de l'appli choisie (grande icône qui
  flotte, nom, petite description, trait de couleur qui se dessine), le
  numéro de l'appli, la batterie, et des **bulles en 3D** (des étoiles avec
  le thème Noir cosmos) qui dérivent à des vitesses différentes et glissent
  avec le carrousel (effet de profondeur).
- **Écran du bas** :
  - la **barre de raccourcis** : Paramètres, Thèmes, Calculs, Python, Infos
    et, à droite, le bouton d'affichage (carrousel ou grille) ;
  - le **carrousel** qui glisse en douceur, avec les **crochets de
    sélection** qui pulsent et la tuile choisie qui rebondit ;
  - la barre de défilement et le bouton **Démarrer** qui s'enfonce quand tu
    ouvres une appli.
- **Ouverture d'une appli** : la tuile grandit jusqu'à remplir l'écran, avec
  l'icône et le nom de l'appli, puis l'appli s'ouvre. Au retour, les tuiles
  retombent à leur place.
- **Vue grille** : 24 applis par page, qui glissent de page en page.
- **6 thèmes** : Blanc glace, Bleu aqua, Rouge flamme, Rose corail, Vert
  menthe et Noir cosmos. Les nouvelles couleurs balaient l'écran derrière une
  barre de lumière.
- **Infos** : un panneau descend sur l'écran du haut (nombre d'applis et de
  jeux, batterie).

| Démarrage | Accueil | Raccourcis | Grille |
| --- | --- | --- | --- |
| ![](docs/intro.png) | ![](docs/selection.png) | ![](docs/menu.png) | ![](docs/grille.png) |

| Noir cosmos | Rouge flamme | Infos |
| --- | --- | --- |
| ![](docs/cosmos.png) | ![](docs/flamme.png) | ![](docs/infos.png) |

<p align="center"><img src="docs/themes.gif" alt="Les thèmes et la vue grille" width="480"></p>

## Commandes

| Touche | Accueil |
| --- | --- |
| Gauche / Droite | appli précédente / suivante |
| Haut | barre de raccourcis (Bas pour revenir) |
| OK ou EXE | ouvrir l'appli (ou le raccourci) |
| Outils | carrousel ou grille |
| Var | thème suivant |
| 1 à 9 | choisir l'appli n (deux fois : l'ouvrir), 0 : Paramètres |
| Retour ou Home | revenir à la première appli |

N'importe quelle touche passe l'animation de démarrage.

## Installation

### 1. Obtenir 3DS-OS

Depuis juillet 2021, le code d'Epsilon (le logiciel de la NumWorks) n'est plus
sous licence libre. 3DS-OS ne publie donc **aucun code ni aucun firmware de
NumWorks** : seulement un **patch** (`patches/3ds-os-epsilon.patch`) et son
propre code. Le firmware se compile à partir des sources officielles de
NumWorks, dans ton compte GitHub ou sur ton Mac.

**Sans rien compiler (Mac ou Windows)**

1. En haut de cette page : **Use this template** > **Create a new
   repository**, coche **Private** (obligatoire : la compilation refuse de
   tourner dans un dépôt public, pour que le firmware ne soit pas
   téléchargeable par tous).
2. Facultatif : ajoute tes jeux `.nwa` dans le dossier `games/` de ta copie
   privée (*Add file* > *Upload files*).
3. Dans ta copie : onglet **Actions** > **Build 3DS-OS** > **Run workflow**.
4. Environ 30 minutes plus tard (un firmware par modèle), en bas de la page
   de la compilation, télécharge **3DS-OS-Mac** ou **3DS-OS-Windows** et
   décompresse-le (deux fois pour la version Mac : GitHub met le zip dans un
   zip).

**En compilant sur ton Mac**

```bash
brew install make dfu-util libusb
brew install --cask gcc-arm-embedded
git clone https://github.com/derim00/3ds-os.git && cd 3ds-os
./scripts/build-firmware.sh
```

Le script télécharge Epsilon au commit indiqué dans `EPSILON_COMMIT`,
applique le patch, compile, prépare les jeux de `games/` et remplit le
dossier `installer/`.

### 2. Installer sur la calculatrice

**Sur Mac**

1. Une seule fois : `brew install libusb dfu-util` (et
   `brew install --cask gcc-arm-embedded` pour ajouter d'autres jeux).
2. Double-clique sur **`Installer 3DS-OS.command`** (la première fois :
   clic droit > **Ouvrir**). La page de l'installateur s'ouvre
   (http://127.0.0.1:8777).

**Sur Windows** (rien à installer : ni Python, ni pilote)

1. Décompresse **3DS-OS-Windows** (clic droit > *Extraire tout*).
2. Double-clique sur **`Installer 3DS-OS.exe`** (si SmartScreen s'affiche :
   *Informations complémentaires* > *Exécuter quand même*). Laisse la
   fenêtre noire ouverte, ferme-la à la fin pour quitter.

**Ensuite, sur les deux**

3. Branche la calculatrice en USB et appuie sur **Reset** au dos : elle
   redémarre sur le système officiel.
4. Quand le voyant passe au vert, glisse tes jeux `.nwa` dans la page si tu
   veux, puis clique sur **Installer 3DS-OS**.

Seul le **slot B** est écrit : le système officiel (slot A) n'est jamais
modifié.

## À savoir

- **Calculatrice** : NumWorks **n0110**, **n0115** ou **n0120**, logiciel
  officiel **26.4.0** dans le slot A. L'installateur choisit tout seul le
  firmware du modèle branché.
- **Un seul système dans le slot B** : 3DS-OS remplace Mimi-OS, iOS-OS,
  Wii U-OS, Windows-OS, Switch-OS, PSP-OS… (et inversement). Les
  installateurs peuvent tourner en même temps (3DS-OS utilise le port 8777).
- **Après un Reset**, la calculatrice revient sur le système officiel : il
  suffit de relancer l'installation.
- **Thème et affichage** : ils restent choisis tant que la calculatrice ne
  redémarre pas (après un Reset, on revient à Blanc glace et au carrousel).
- **Accents** : la police de la NumWorks n'a pas de lettres accentuées ; les
  noms s'affichent sans accents.
- **Home et On/Off** : le correctif du plantage Home / On-Off de Windows-OS
  est repris. Home ramène toujours à l'écran d'accueil.
- **Jeux** : seulement des applis `.nwa` dont tu as le droit de te servir, et
  uniquement dans ta copie privée : jamais dans un dépôt public.

## Comment c'est fait

| Fichier (dans le patch) | Rôle |
| --- | --- |
| `apps/home/ds/shell.cpp` | écran d'accueil : les deux écrans, la console, le carrousel et la grille, les raccourcis, les thèmes et toutes les animations |
| `apps/home/ds/gfx.cpp` | rendu par bandes en RAM (repris d'iOS-OS et Mimi-OS), images avec transparence, texte, formes arrondies, traits antialiasés |
| `apps/home/ds/gen_icons.py` | dessine les icônes des applis, les raccourcis et le logo cube dans `ds_icons.h` |
| `apps/home/controller.cpp` | relie l'accueil à Escher et dessine les animations directement à l'écran |
| `escher/include/escher/palette.h`, `theme/light_theme.h` | le thème bleu et gris de toute la calculatrice |
| `escher/src/run_loop.cpp` | animations : l'appli d'accueil peut demander une image toutes les 40 ms |
| `scripts/photos.py` | transforme la séance photo du simulateur (`DS_SHOTS=dossier`) en PNG et GIF |

## Licence

Le code de 3DS-OS est sous licence **CC BY-NC-SA 4.0** (voir `LICENSE`).
Epsilon reste la propriété de NumWorks et n'est pas inclus dans ce dépôt.
Les icônes, le logo et les images sont des dessins originaux ; aucune image,
logo ou personnage de Nintendo n'est utilisé. 3DS-OS est un projet de fan,
sans lien avec NumWorks ni Nintendo.
