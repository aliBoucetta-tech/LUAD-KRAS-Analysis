# LUAD × KRAS — mutations KRAS et tabagisme dans l'adénocarcinome pulmonaire

Pipeline reproductible en Bash et Python, basé sur le jeu de données public
**TCGA-LUAD** (cBioPortal, étude `luad_tcga`).

> **Question :** chez les patients atteints d'un adénocarcinome pulmonaire (LUAD)
> et séquencés, les mutations du gène **KRAS** sont-elles associées à
> l'**historique tabagique** ?

## Sommaire

1. [Que fait ce projet ?](#1-que-fait-ce-projet-)
2. [Installation](#2-installation)
   - [2.1 Choisir sa plateforme](#21-choisir-sa-plateforme)
   - [2.2 Installation sous Linux](#22-installation-sous-linux-ubuntu--debian)
   - [2.3 Installation sous Windows avec WSL2](#23-installation-sous-windows-avec-wsl2)
3. [Mode d'emploi](#3-mode-demploi)
4. [Fichiers produits](#4-fichiers-produits)
5. [Résultats attendus](#5-résultats-attendus)
6. [Arborescence](#6-arborescence)
7. [Répartition du travail](#7-répartition-du-travail)
8. [Dépannage](#8-dépannage)

---

## 1. Que fait ce projet ?

Une seule commande, `./run.sh`, enchaîne cinq étapes :

| Étape | Script | Action |
|---|---|---|
| 1. Téléchargement | `scripts/01_download.sh` | télécharge les données et vérifie leur intégrité (SHA-256) |
| 2. Extraction | `run.sh` | extrait les trois fichiers utiles, en lecture seule |
| 3. Nettoyage | `scripts/02_clean.sh` | produit une ligne par patient séquencé |
| 4. Analyse | `scripts/analyze.py` | tests de Fisher et de Mann-Whitney, tableau, trois figures |
| 5. Archivage | `scripts/03_archive.sh` | crée une archive datée des résultats |

Les données ne sont pas fournies avec le projet : elles sont téléchargées au
premier lancement (voir [`SOURCES.md`](SOURCES.md)).

---

## 2. Installation

### 2.1 Choisir sa plateforme

**Prérequis communs :** une connexion internet et environ 400 Mo d'espace libre.
Le projet utilise uniquement **Python 3 et `venv`** (aucun gestionnaire
d'environnement externe n'est nécessaire).

| Votre système | Section à suivre |
|---|---|
| Linux (Ubuntu / Debian) | [2.2 Installation sous Linux](#22-installation-sous-linux-ubuntu--debian) |
| Windows 10/11 | [2.3 Installation sous Windows avec WSL2](#23-installation-sous-windows-avec-wsl2) |

Les deux sections sont indépendantes : ne suivre que celle qui correspond à
votre système.

---

### 2.2 Installation sous Linux (Ubuntu / Debian)

Sur Linux, WSL2 n'est pas nécessaire. Placer d'abord l'archive ZIP dans le
dossier personnel `~`, puis remplacer `NOM_DE_L_ARCHIVE` et `NOM_DU_DOSSIER`
(le dossier qui contient `run.sh`).

#### Étape 1 — Installer les outils de base et Python

```bash
sudo apt update
sudo apt install -y unzip curl tar gzip git python3 python3-venv python3-pip
python3 --version    # attendu : Python 3.9 à 3.12
```

#### Étape 2 — Récupérer le projet

**Depuis l'archive ZIP :**

```bash
cd ~
unzip NOM_DE_L_ARCHIVE.zip
cd NOM_DU_DOSSIER
```

**Ou depuis GitHub** (accès requis si le dépôt est privé) :

```bash
cd ~
git clone https://github.com/aliBoucetta-tech/LUAD-KRAS-Analysis.git
cd LUAD-KRAS-Analysis
```

#### Étape 3 — Créer l'environnement Python (une seule fois)

Depuis le dossier du projet (celui qui contient `run.sh`) :

```bash
chmod +x run.sh scripts/*.sh scripts/analyze.py
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

La version exacte de Matplotlib utilisée est la **3.9.0**. Toutes les
bibliothèques sont installées par `pip` à partir de `requirements.txt`, dans
l'environnement virtuel `.venv` du projet.

#### Étape 4 — Vérifier l'installation

```bash
which python        # attendu : .../.venv/bin/python
python --version    # attendu : Python 3.9 à 3.12
python -c "import numpy, pandas, scipy, matplotlib, seaborn; print('modules OK')"
python -c "import matplotlib; print(matplotlib.__version__)"    # attendu : 3.9.0
bash tests/test_run.sh                      # attendu : 27 passed, 0 failed
python -m pytest -q tests/test_analyze.py   # attendu : 5 passed
```

#### Étape 5 — Lancer le pipeline et vérifier les figures

```bash
./run.sh
ls results results/figures
```

Pour ouvrir une figure avec le visualiseur d'images par défaut :

```bash
xdg-open results/figures/hist_pack_years.png
xdg-open results/figures/barplot_kras_smoking.png
xdg-open results/figures/boxplot_pack_years.png
```

Les autres figures sont `boxplot_pack_years.png` et `barplot_kras_smoking.png`.

**Remarques Linux :**
- Sur une autre distribution, installer les outils de l'étape 1 avec son
  gestionnaire de paquets (Fedora : `sudo dnf install -y unzip curl tar gzip git python3 python3-pip`).
- Chaque nouveau terminal nécessite de refaire `source .venv/bin/activate`
  (depuis le dossier du projet) avant d'utiliser `pip`, Python ou `run.sh`.
- Ne pas installer les dépendances dans le Python système avec
  `--break-system-packages`.

---

### 2.3 Installation sous Windows avec WSL2

Toutes les commandes de cette section se tapent dans le terminal **Ubuntu
(WSL2)**, sauf l'étape 1 qui se tape dans PowerShell.

Ubuntu récent peut fournir une version de Python trop récente (3.14) pour
Matplotlib 3.9.0, qui supporte Python 3.9 à 3.12. Cette section utilise donc
l'outil `uv`, qui télécharge lui-même **Python 3.11** et crée l'environnement
virtuel, sans toucher au Python du système.

#### Étape 1 — Installer WSL2 (dans PowerShell en administrateur)

```powershell
wsl --install -d Ubuntu
```

Redémarrer si demandé, puis ouvrir **Ubuntu** depuis le menu Démarrer.

#### Étape 2 — Installer les outils de base (dans Ubuntu)

```bash
sudo apt update
sudo apt install -y unzip curl tar gzip git
```

#### Étape 3 — Accéder au projet

Les commandes suivantes supposent que le projet se trouve sur le disque `D:`
de Windows, dans `D:\LUAD-KRAS-Analysis-main`. Adapter le chemin si le dossier
est ailleurs (le disque `D:` est généralement accessible sous `/mnt/d/`).

```bash
cd /mnt/d/LUAD-KRAS-Analysis-main
```

**Ou depuis GitHub**, directement dans le dossier personnel de WSL (accès requis
si le dépôt est privé). C'est l'option la plus rapide et la plus fiable :

```bash
cd ~
git clone https://github.com/aliBoucetta-tech/LUAD-KRAS-Analysis.git
cd LUAD-KRAS-Analysis
```

#### Étape 4 — Créer l'environnement Python (une seule fois)

Installer `uv`, puis créer l'environnement virtuel en Python 3.11. Il est placé
dans `~/.venvs/luad-kras` (dossier personnel WSL), pas sur `/mnt/d/`.

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
source ~/.local/bin/env

uv venv ~/.venvs/luad-kras --python 3.11
source ~/.venvs/luad-kras/bin/activate
python --version    # attendu : Python 3.11.x
```

Puis, depuis le dossier du projet (celui qui contient `run.sh`) :

```bash
uv pip install -r requirements.txt
uv pip install pytest

sed -i 's/\r$//' run.sh scripts/*.sh scripts/*.py tests/*.sh
chmod +x run.sh scripts/*.sh scripts/analyze.py
```

La version exacte de Matplotlib utilisée est la **3.9.0**. Toutes les
bibliothèques sont installées à partir de `requirements.txt` dans
l'environnement `~/.venvs/luad-kras`. La commande `sed` retire les fins de ligne
Windows, fréquentes quand le projet vient de `/mnt/d/`.

#### Étape 5 — Vérifier l'installation

```bash
which python        # attendu : .../.venvs/luad-kras/bin/python
python --version    # attendu : Python 3.11.x
python -c "import numpy, pandas, scipy, matplotlib, seaborn; print('modules OK')"
python -c "import matplotlib; print(matplotlib.__version__)"    # attendu : 3.9.0
bash tests/test_run.sh                      # attendu : 27 passed, 0 failed
python -m pytest -q tests/test_analyze.py   # attendu : 5 passed
```

#### Étape 6 — Lancer le pipeline

```bash
PYTHON="$(which python)" ./run.sh
```

#### Étape 7 — Vérifier et ouvrir les figures avec Windows

```bash
ls results/figures/

# Ouvrir les trois figures avec l'application Windows par défaut
explorer.exe "$(wslpath -w results/figures/hist_pack_years.png)"
explorer.exe "$(wslpath -w results/figures/boxplot_pack_years.png)"
explorer.exe "$(wslpath -w results/figures/barplot_kras_smoking.png)"
```

Pour ouvrir le dossier contenant toutes les figures :

```bash
explorer.exe "$(wslpath -w results/figures)"
```

**Remarques WSL :**
- Dans chaque nouveau terminal, refaire
  `source ~/.venvs/luad-kras/bin/activate` (puis `cd` dans le dossier du projet)
  avant d'utiliser `pip`, Python ou `run.sh`.
- Si `pip` affiche `externally-managed-environment`, l'environnement virtuel
  n'est pas activé : `which python` doit pointer vers
  `.../.venvs/luad-kras/bin/python`. Ne pas installer les dépendances dans le
  Python système avec `--break-system-packages`.
- Si `run.sh` ne détecte pas les modules alors qu'ils sont installés, lancer le
  pipeline avec `PYTHON="$(which python)" ./run.sh`.
- Si le projet est sur `/mnt/d/`, les droits (`chmod`) et la vitesse peuvent
  poser problème ; cloner ou copier le projet dans `~` règle ces cas :
  `cp -r /mnt/d/LUAD-KRAS-Analysis-main ~/LUAD-KRAS-Analysis`.

---

## 3. Mode d'emploi

### 3.1 Lancer le pipeline

```bash
source .venv/bin/activate
./run.sh
```

Sous WSL, l'environnement s'active avec
`source ~/.venvs/luad-kras/bin/activate`, et le pipeline se lance avec
`PYTHON="$(which python)" ./run.sh` (voir la section 2.3).

Le premier lancement télécharge l'archive de données (152 Mo). Il doit se
terminer par `Pipeline finished OK`, avec le code de retour 0.

### 3.2 Lancer uniquement l'analyse Python

Si `data/processed/patients_kras_smoking.tsv` existe déjà :

```bash
source .venv/bin/activate
python scripts/analyze.py
```

### 3.3 Vérifier les résultats

```bash
ls results
ls results/figures
wc -l data/processed/patients_kras_smoking.tsv    # attendu : 231
```

### 3.4 Options de `run.sh`

| Option | Effet |
|---|---|
| `-h` | affiche l'aide |
| `-s` | saute le téléchargement (utilise l'archive présente) |
| `-f` | force un nouveau téléchargement |
| `-t` | lance aussi les tests `pytest` |
| `-n` | simulation : affiche les étapes sans les exécuter |
| `-k` | conserve le dossier temporaire (débogage) |

Les options `-s` et `-f` sont incompatibles.

### 3.5 Codes de retour

| Code | Signification |
|---|---|
| 0 | succès |
| 1 | erreur générique |
| 2 | erreur d'usage |
| 3 | fichier d'entrée manquant ou vide |
| 4 | problème d'intégrité |
| 5 | téléchargement impossible |
| 6 | outil ou module Python manquant |
| 130 | interruption (Ctrl-C) |

### 3.6 Tâche planifiée (facultatif)

Un exemple de `cron` commenté se trouve dans `scripts/cron_example.txt`.
Adapter le chemin du projet avant de l'installer. Dans une tâche `cron`,
l'environnement virtuel n'est pas activé : utiliser
`PYTHON=/chemin/du/projet/.venv/bin/python ./run.sh`.

---

## 4. Fichiers produits

| Fichier | Contenu |
|---|---|
| `data/raw/luad_tcga.tar.gz` | archive source téléchargée |
| `data/raw/luad_tcga.tar.gz.sha256` | somme de contrôle de référence |
| `data/raw/luad_tcga/*.txt` | mutations, données patients et échantillons |
| `data/processed/patients_kras_smoking.tsv` | table finale : 230 patients et un en-tête |
| `results/statistical_results.json` | effectifs et résultats des tests |
| `results/contingency_table.csv` | tableau Fumeur / Jamais fumeur × MUT / WT |
| `results/figures/barplot_kras_smoking.png` | tabagisme selon le statut KRAS |
| `results/figures/boxplot_pack_years.png` | paquets-années selon le statut KRAS |
| `results/figures/hist_pack_years.png` | distribution des paquets-années |
| `archives/luad_kras_AAAAMMJJ_HHMMSS.tar.gz` | archive datée des résultats |
| `archives/luad_kras_AAAAMMJJ_HHMMSS.tar.gz.sha256` | somme de contrôle de l'archive |
| `logs/run_AAAAMMJJ_HHMMSS.log` | journal d'exécution |

### Colonnes de la table finale

| Colonne | Valeurs |
|---|---|
| `patient_id` | identifiant TCGA |
| `sex` | `Male`, `Female`, `NA` |
| `smoking_category` | `never`, `current`, `former`, `NA` |
| `pack_years` | nombre ou `NA` |
| `age` | âge au diagnostic ou `NA` |
| `kras_status` | `MUT` ou `WT` |

---

## 5. Résultats attendus

221 patients analysés sur 230 (9 sans historique tabagique).

| | KRAS muté | KRAS non muté |
|---|---:|---:|
| Fumeur (actuel ou ancien) | 67 | 122 |
| Jamais fumeur | 5 | 27 |

- **Fisher :** OR ≈ 2,97 ; IC 95 % ≈ 1,09–8,06 ; p ≈ 0,026.
- **Mann-Whitney (paquets-années) :** p ≈ 0,76.

**Limites :** peu de jamais fumeurs (32), paquets-années souvent manquants, une
seule cohorte, aucun ajustement sur l'âge, le sexe ou le stade. Une association
observée ne prouve pas un lien causal.

---

## 6. Arborescence

```text
LUAD-KRAS-Analysis/
├── run.sh
├── README.md
├── SOURCES.md
├── NOTES.md
├── requirements.txt
├── .venv/                  (créé localement, non versionné)
├── scripts/
│   ├── lib.sh
│   ├── 01_download.sh
│   ├── 02_clean.sh
│   ├── analyze.py
│   ├── 03_archive.sh
│   └── cron_example.txt
├── tests/
│   ├── test_run.sh
│   └── test_analyze.py
├── data/
│   ├── raw/
│   └── processed/
├── results/
│   └── figures/
├── archives/
└── logs/
```

---

## 7. Répartition du travail

| Étape | Membre | Travail réalisé | Fichiers principaux |
|---:|---|---|---|
| 1 | Personne 2 (`aliBoucetta-tech`) | dépôt, arborescence, protection de `main`, accès | `.gitignore` |
| 2 | Personne 1 (`ineskh9`) | exploration, décisions, nettoyage | `NOTES.md`, `02_clean.sh` |
| 3 | Personne 5 (`nourelhouda518`) | analyse statistique, figures, tests | `analyze.py`, `test_analyze.py` |
| 4 | Personne 4 (Mounia Seddiki) | téléchargement, intégrité, environnement Python, journalisation, cron, archivage | `01_download.sh`, `lib.sh`, `requirements.txt`, `03_archive.sh` |
| 5 | Personne 3 (`maria`) | script principal, robustesse, tests de panne | `run.sh`, `test_run.sh` |
| 6 | Personne 2 (`aliBoucetta-tech`) | documentation finale et test sur machine propre | `README.md`, `SOURCES.md` |

---

## 8. Dépannage

### Problèmes communs (Linux et WSL)

| Problème | Solution |
|---|---|
| `Permission denied` | `chmod +x run.sh scripts/*.sh scripts/analyze.py` |
| `python3 -m venv` échoue (`ensurepip is not available`) | `sudo apt install -y python3-venv` |
| `pip: command not found` | `source .venv/bin/activate` (ou `sudo apt install -y python3-pip` hors venv) |
| `.venv` existe déjà | `source .venv/bin/activate`, puis `pip install -r requirements.txt` |
| Code 6 : module Python manquant | `source .venv/bin/activate` |
| `externally-managed-environment` | `source .venv/bin/activate` ; `which python` doit pointer vers `.../.venv/bin/python` |
| Matplotlib 3.9.0 ne s'installe pas | vérifier `python3 --version` (3.9 minimum) |
| Code 5 : téléchargement impossible | vérifier la connexion ; si l'archive existe déjà, `./run.sh -s` |
| Code 4 : intégrité | `./run.sh -f` |
| Erreurs avec `\r` (fins de ligne Windows) | `sed -i 's/\r$//' run.sh scripts/*.sh scripts/*.py` |

### Problèmes spécifiques à WSL

| Problème | Solution |
|---|---|
| `run.sh` ne détecte pas les modules installés | `PYTHON="$(which python)" ./run.sh` |
| `explorer.exe` ne s'ouvre pas | vérifier que la commande est lancée depuis le terminal Ubuntu (WSL2) |
| `No module named 'numpy'` alors que le venv est actif | `uv pip install -r requirements.txt` (vérifier `which python`) |
| Python 3.14 : l'installation de Matplotlib 3.9.0 échoue | recréer l'environnement en 3.11 : `rm -rf ~/.venvs/luad-kras && uv venv ~/.venvs/luad-kras --python 3.11` |
| `uv: command not found` | `source ~/.local/bin/env` |
| Les tests de `run.sh` échouent sur `/mnt/d/` | copier le projet dans `~` (voir section 2.3) |

### Recréer l'environnement

Si l'environnement est cassé, le supprimer puis le recréer :

```bash
deactivate
rm -rf .venv
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```
