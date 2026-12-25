# Moteur Switch 2 de Ludoport (expérimental) : sources

`eden-cli.exe` est l'interface en ligne de commande d'**Eglantine**, un émulateur Switch 2 dérivé d'Eden (GPL-3.0-or-later, voir `LICENSE.txt` et `LICENSES/`).

## Code d'origine

- Dépôt : https://github.com/Eglantine-Community/Eglantine
- Branche : `nx2-experimental`
- Commit de base : `93433b0cf9` (nx2-experimental au 23 décembre 2026).

## Nos changements

`ludoport.patch` (dans ce dossier) contient **tous** les changements par rapport à ce commit, tels que compilés dans cet exe. Appliqué sur `93433b0cf9`, il redonne exactement l'arbre de notre commit `6ff277670b` (vérifié). Pour reconstruire :

```
git clone https://github.com/Eglantine-Community/Eglantine
cd Eglantine
git checkout 93433b0cf9
git apply ludoport.patch
```

Puis compiler la cible `eden-cli` (`yuzu-cmd`) avec MSYS2 clang64 (Clang 23.1.7), en Release, comme la doc d'Eglantine l'indique. Notre exe a aussi reçu `-ffile-prefix-map` pour ne contenir aucun chemin du PC de compilation ; cela ne change pas le code.

Ce que le patch contient :

Déjà dans la base, donc retirés de notre patch : #1052 (rendu noir de Kirby) et l'ordre des dispatches (texte de Mario Tennis).

PR ouvertes chez Eglantine, reprises ici :

- **#1050** (https://github.com/Eglantine-Community/Eglantine/pull/1050) : `eden-cli` lit `user/nx2_switches.txt` comme l'interface Qt.
- **#1053** (https://github.com/Eglantine-Community/Eglantine/pull/1053), dernière version : lecture des `.nup` dont un dossier annonce 0 élément ; seuls les éléments qu'aucun autre dossier ne liste lui sont rattachés.
- **#1202** (https://github.com/Eglantine-Community/Eglantine/pull/1202, « nvn: render Lies of P », d'un autre auteur, Mcm190) : **seule la passe `ConditionalSelectPass` est reprise**, car notre correctif des particules en dépend. Le reste de cette PR n'est pas dans cet exe.

Nos correctifs, pas encore proposés à Eglantine :

- démarrage du programme Switch 2 quand le `.nup` n'a pas de marqueur de lancement (Metroid, Xenoblade) ;
- en-têtes H.264 donnés à la configuration du décodeur, et fin de film dans une sortie à part ;
- ordres mémoire acceptés pour les écritures d'images (Xenoblade) ;
- descripteurs de stockage alignés, et pas des tableaux de textures enregistré dans le cache (Air Riders) ;
- valeur de branche jamais choisie par un `select` (particules d'Air Riders) ;
- petites plages des réserves morcelées gardées en mémoire vidéo (vitesse d'Air Riders) ;
- longues attentes du jeu prolongées tant que la carte graphique avance (perte du GPU) ;
- cache du pilote NVIDIA lu avant le premier pipeline (programmes refaits à chaque lancement) ;
- sous Windows, les écritures du jeu attendent pendant que le pilote prépare une zone de mémoire pour la carte graphique (arrêts de Mario Tennis au chargement, environ 1 lancement sur 20) ;
- une zone de mémoire n'est traitée comme d'un seul bloc que si toutes ses pages se suivent (menu noir ou bruité de Pokopia, environ 1 lancement sur 20).

- si le fichier temporaire d'un gros fichier compressé du `.nup` ne peut pas être écrit (disque plein), le moteur le garde en mémoire au lieu de rendre des lectures vides (arrêt de Mario Tennis et plantage de Metroid quand le disque était plein) ;
- fenêtre aux couleurs du lanceur. Si `POKEPC_TITRE` est défini, le titre de la fenêtre est exactement sa valeur. Si `POKEPC_ICONE` donne un PNG, il sert d'icône de fenêtre. Avec `POKEPC_TITRE` seul, la fenêtre n'a pas l'icône Eglantine. L'exe porte l'icône de Ludoport (`dist/ludoport.ico`) ;
- `eden-cli --list-controllers` écrit une ligne `CONTROLLER {json}` par manette branchée (nom, appareil, touches par défaut de chaque bouton, stick et capteur), pour que le lanceur règle les joueurs 1 à 8 ;
- **nouveau** : `--list-controllers` attend que les Joy-Con de Switch 1 branchés soient connectés avant d'écrire la liste (2 s au plus par Joy-Con, 5 s en tout ; aucune attente sans Joy-Con). Celui qui ne répond pas est laissé de côté, et il ne retarde plus la fermeture du moteur. Vérifié avec des Joy-Con simulés, pas avec de vrais Joy-Con ;
- `EDEN_NX2_NUP_KEEP_GIB` règle la place maximale, en Gio entiers, des gros fichiers de `.nup` gardés décompressés dans `user/cache/nup` (32 sans réglage ; 0 : rien n'est gardé). Les plus anciennement utilisés sont effacés d'abord ;
- un test du cache des pipelines compare les dates de fichiers en booléens, pour compiler avec la libc++ de Clang 23.

Dépendance modifiée : sirit v1.0.5 (téléchargé par CPM) a reçu un `#include <cstdlib>` dans `src/stream.h` pour compiler avec Clang 23 ; la même correction est dans la PR Eglantine #538.

## Réglages

`user/nx2_switches.txt` : `EDEN_NX2_AUTO_STUB=1` (services pas encore écrits : réponse neutre au lieu d'un arrêt), `EDEN_NX2_SPLIT=0` (un seul fil GPU, plus fluide avec Mario Kart World) et `EDEN_NX2_NUP_KEEP_GIB=4` (4 Gio au plus de fichiers décompressés gardés).

## DLL

Voir `THIRDPARTY.md` : paquets MSYS2 clang64, non modifiés.

## Ce qui n'est pas fourni

Aucune clé, aucun firmware, aucun jeu, aucune sauvegarde. Le joueur fournit ses propres jeux Switch 2 au format `.nup`.
