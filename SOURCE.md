# Moteur Switch 2 de Ludoport (expérimental) : sources

`eden-cli.exe` est l'interface en ligne de commande d'**Eglantine**, un émulateur Switch 2 dérivé d'Eden (GPL-3.0-or-later, voir `LICENSE.txt` et `LICENSES/`).

## Code d'origine

- Dépôt : https://github.com/Eglantine-Community/Eglantine
- Branche : `nx2-experimental`
- Commit : `aaeee093e469acf64a26b69dc948739d7ee230ed` (15 décembre 2026)

## Nos changements

`ludoport.patch` (dans ce dossier) contient **tous** les changements par rapport à ce commit, tels que compilés dans cet exe. Pour reconstruire :

```
git clone https://github.com/Eglantine-Community/Eglantine
cd Eglantine
git checkout aaeee093e469acf64a26b69dc948739d7ee230ed
git apply ludoport.patch
```

Puis compiler la cible `yuzu-cmd` avec MSYS2 clang64 (Clang 23.1.7), comme la doc d'Eglantine l'indique.

Ce que le patch contient, et où chaque partie est proposée à Eglantine :

- **#1049** (https://github.com/Eglantine-Community/Eglantine/pull/1049) : moins d'attente sur les verrous du recorder NVN (Zelda Ocarina of Time).
- **#1050** (https://github.com/Eglantine-Community/Eglantine/pull/1050) : `eden-cli` lit `user/nx2_switches.txt` comme l'interface Qt, puis relit les réglages NVN (`Debug::Reload`, comme #1050).
- **#1052** (https://github.com/Eglantine-Community/Eglantine/pull/1052) : face avant inversée pour l'origine de fenêtre « lower-left » (rendu noir de Kirby).
- **#1053** (https://github.com/Eglantine-Community/Eglantine/pull/1053) : lecture des `.nup` dont un dossier annonce 0 élément (jeu de base de Kirby).
- **#880**, deux commits seulement (https://github.com/Eglantine-Community/Eglantine/pull/880) : `pl:u` GetBuiltInFontDataSet (2020), nécessaire au démarrage de Kirby (d9853de0bf), et le bit de retournement vertical de la présentation `nx2:vi2` (b73ad3bb11).
- Restes de l'ancienne PR #1048 (fermée, découpée) : correctifs NVN pour la perte du GPU sur Donkey Kong Bananza, la présentation sur Zelda et la mémoire vidéo de Mario Kart World ; relance automatique après un plantage au démarrage.
- Outils de diagnostic, éteints par défaut (variables `EDEN_NX2_NVN_SMART_ONLY`, `EDEN_NX2_NVN_LEAK_RESTANDIN`, `EDEN_NX2_NVN_STANDIN_LOG`, `EDEN_NX2_RESTART_TEST`, sauts d'opérations NVN pour la bissection).

Dépendance modifiée : sirit v1.0.5 (téléchargé par CPM) a reçu un `#include <cstdlib>` dans `src/stream.h` pour compiler avec Clang 23 ; la même correction est dans la PR Eglantine #538.

## DLL

Voir `THIRDPARTY.md` : paquets MSYS2 clang64, non modifiés.

## Ce qui n'est pas fourni

Aucune clé, aucun firmware, aucun jeu, aucune sauvegarde. Le joueur fournit ses propres jeux Switch 2 au format `.nup`.
