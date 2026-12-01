# Retrouver les paramètres d'un synthé à partir d'un son

Vous choisissez un synthétiseur logiciel (VST), et vous cherchez une méthode pour **retrouver
les réglages qui reproduisent au mieux un son donné**.

Ce dépôt ne propose aucune méthode : il vous donne seulement de quoi démarrer — faire sonner un
plugin depuis Python, lire et écrire ses paramètres, fabriquer une petite base de sons, et
comparer deux sons. Le reste est à vous.

## Installation

```bash
python -m venv .venv && source .venv/bin/activate     # Windows : .venv\Scripts\activate
pip install -r requirements.txt
```

Les notebooks s'ouvrent dans VS Code ou dans Jupyter.

## Le synthé des exemples : Nekobi

Les notebooks tournent avec **DISTRHO Nekobi** (GPL-2.0), une petite basse acide monophonique de
type TB-303 : huit réglages, et c'est tout.

> **Nekobi sert uniquement d'exemple ; il est trop simple pour le projet, choisissez un autre
> synthé de la liste.**

Téléchargement : <https://github.com/DISTRHO/DPF-Plugins/releases> — prenez l'archive de votre
système (`macos-universal.dmg`, `win64.zip`, `linux-x86_64.tar.xz`), et n'en extrayez que
`Nekobi.vst3`, que vous placez dans le dossier VST3 indiqué plus bas.

## Choisir un synthé pour le projet

Prenez-en **un seul**, gratuit, et installez-le vous-même — aucun binaire n'est fourni ici.

| synthé | licence | où |
|---|---|---|
| **Dexed** (FM, 6 opérateurs) | GPLv3 | <https://asb2m10.github.io/dexed/> |
| **Surge XT** (très complet) | GPLv3 | <https://surge-synthesizer.github.io/> |
| **OB-Xd** (analogique virtuel) | GPLv3 | <https://www.discodsp.com/obxd/> |
| **TAL-NoiseMaker** | gratuit, à télécharger soi-même | <https://tal-software.com/products/tal-noisemaker> |
| **Vital** (wavetable) | compte gratuit ; usage d'enseignement permis | <https://vital.audio/> |

Un conseil pratique : **un synthé avec peu de paramètres est plus facile à explorer**. Dexed et
OB-Xd en ont moins d'une centaine, Surge XT en a plusieurs centaines.

## Où le système range les VST3

| | |
|---|---|
| **macOS** | `/Library/Audio/Plug-Ins/VST3/` ou `~/Library/Audio/Plug-Ins/VST3/` |
| **Windows** | `C:\Program Files\Common Files\VST3\` |
| **Linux** | `~/.vst3/` ou `/usr/lib/vst3/` |

Chaque notebook commence par **une variable** `CHEMIN_PLUGIN` : mettez-y votre chemin. Vous
pouvez aussi définir la variable d'environnement `ATIAM_VST` une fois pour toutes.

## Les notebooks

| | |
|---|---|
| `01_rendre_un_son.ipynb` | charger un VST, jouer une note, l'écouter, la sauvegarder |
| `02_parametres_et_presets.ipynb` | lister, lire et modifier les paramètres ; charger un preset |
| `03_petite_base.ipynb` | tirer des paramètres au hasard, rendre, sauvegarder son + paramètres |
| `04_comparer_des_sons.ipynb` | deux distances simples, et une carte 2D de la base |

Faites-les dans l'ordre : `04` a besoin de la base produite par `03`.

## Une réserve

Ces notebooks ont été **testés sous Linux uniquement**, avec Nekobi. DawDreamer fournit des
paquets pour macOS, Windows et Linux, et Nekobi est compilé pour les trois, mais si quelque
chose coince sur votre machine, dites-le — c'est une information utile pour tout le monde.
