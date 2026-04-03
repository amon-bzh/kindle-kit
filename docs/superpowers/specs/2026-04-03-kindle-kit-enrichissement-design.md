# Design : Enrichissement kindle-kit

**Date** : 2026-04-03  
**Statut** : approuvé  
**Référence** : `~/Developer/DocsReferences/EBOOK_KINDLE_PIPELINE.md`

---

## Contexte

`kindle-kit` est un kit portable : le dossier `.kindle/` se copie dans n'importe quel dépôt GitHub pour générer un eBook EPUB à partir de fichiers Markdown via Pandoc. Ce document spécifie les enrichissements à apporter à la base existante.

---

## Audit de l'existant

Fonctionnalités déjà implémentées (ne pas réimplémenter) :

| Fonctionnalité | Où |
|---|---|
| Coloration syntaxique (`--highlight-style`) | `config.yaml` + `build.sh` |
| Déclenchement sur tag `kindle-*` | `build-ebook.yml` |
| `workflow_dispatch` avec input format | `build-ebook.yml` |
| Envoi email local (`--send` via msmtp) | `build.sh` |
| Image de couverture statique (`cover.png` si présent) | `build.sh` |

Corrections à apporter au code existant :

- `build.sh` : ajouter `--split-level=1` aux arguments Pandoc EPUB (crucial pour navigation Kindle)
- `kindle.css` : remplacer `background: #fff` par `background-color: transparent !important` sur `body`
- `kindle.css` : remplacer `font-family: Georgia, ...` par `font-family: inherit` sur `body` (respecte le choix de l'utilisateur sur la liseuse)

---

## Architecture cible

```
.kindle/
├── build.sh              ← orchestrateur (allégé)
├── manifest.sh           ← NEW : génère manifest.yaml (fzf ou auto-discover)
├── config.yaml           ← enrichi (uuid, number_chapters)
├── manifest.yaml         ← généré par manifest.sh ou édité manuellement
├── book.md               ← inchangé
├── styles/
│   └── kindle.css        ← corrections CSS
├── lib/
│   ├── uuid.sh           ← NEW : génère/persiste UUID dans config.yaml
│   └── cover.sh          ← NEW : génère cover.png via ImageMagick si absent
├── .kindleignore         ← NEW : patterns exclus en mode auto-discover
├── output/               ← gitignorée (inchangé)
└── .github/
    └── workflows/
        └── build-ebook.yml  ← refondu (envoi opérationnel, secrets génériques)
```

---

## Nouvelles clés `config.yaml`

```yaml
uuid: ""                    # généré par lib/uuid.sh au premier build, puis figé
number_chapters: false      # true → --number-sections passé à Pandoc
```

---

## `manifest.sh`

Script indépendant de `build.sh`. Usage :

```bash
./.kindle/manifest.sh --interactive   # sélection via fzf
./.kindle/manifest.sh --auto          # auto-discover + .kindleignore
```

### Mode `--interactive`

- Trouve tous les `.md` depuis `REPO_ROOT` (parent de `.kindle/`)
- Lance `fzf --multi` pour la sélection (TAB = cocher, ENTER = valider)
- Conserve l'ordre de sélection
- Écrit/remplace `manifest.yaml`
- Si `fzf` absent : `"fzf n'est pas installé. Installez-le : brew install fzf"`

### Mode `--auto`

- Parcours récursif de `REPO_ROOT` pour tous les `.md`
- Lit `.kindle/.kindleignore` (patterns glob, un par ligne)
- Toujours exclus (sans `.kindleignore`) : `.kindle/` lui-même, `output/`
- Tri alphabétique par chemin
- Écrit/remplace `manifest.yaml`

### Comportement commun

- Affiche la liste des fichiers retenus
- Demande confirmation avant d'écraser un `manifest.yaml` existant
- Compatible bash 3.2 macOS (pas de `mapfile`)

---

## `lib/uuid.sh`

- Lit `uuid:` dans `config.yaml`
- Si vide : génère via `python3 -c "import uuid; print(uuid.uuid4())"`
- Écrit l'UUID dans `config.yaml` (sed in-place)
- Exporte `$UUID` pour `build.sh`
- Passe à Pandoc : `--metadata "identifier=urn:uuid:$UUID"`

---

## `lib/cover.sh`

- Si `cover.png` existe → ne fait rien (préserve le comportement actuel)
- Si absent et `convert` (ImageMagick) disponible → génère `cover.png` :
  - Dimensions : 1600×2400 px (ratio Kindle standard)
  - Fond blanc, texte noir, fonte système
  - Contenu : titre (grand, centré, haut), auteur, nom du repo, horodatage de génération (date + heure)
- Si `convert` absent → warning et build continue :
  `"ImageMagick non trouvé (brew install imagemagick) — build sans couverture"`

---

## Évolutions `build.sh`

### Ordre d'exécution

1. Vérifications (`pandoc`, `python3`)
2. Lecture `config.yaml` (dont `uuid`, `number_chapters`)
3. Source `lib/uuid.sh`
4. Source `lib/cover.sh`
5. Lecture `manifest.yaml`
6. Build EPUB (avec `--split-level=1` ajouté)
7. Build PDF (si `--pdf`)
8. Build HTML (si `--html`)
9. Envoi Kindle (si `--send`)

### Nouveaux flags

- `--html` : génère `.kindle/output/ebook.html` via `--to html5 --standalone --self-contained`
- Tous les flags sont combinables : `--pdf --html --send`

### Numérotation des chapitres

Si `number_chapters: true` dans `config.yaml` → ajoute `--number-sections` aux arguments Pandoc.

---

## GitHub Actions `build-ebook.yml`

### Déclencheurs

```yaml
on:
  push:
    tags: ["kindle-*"]
  workflow_dispatch:
    inputs:
      format:
        type: choice
        options: [epub, epub+pdf, epub+html, epub+pdf+html]
```

> **Note** : GitHub Actions ne permet pas de combiner un filtre `tags` et un filtre `paths` sous la même clé `push:` de façon portable. Le déclenchement sur push de branche avec filtre `paths` peut être ajouté dans un second workflow dédié si besoin.

### Installation Pandoc

Via `r-lib/actions/setup-pandoc@v2` avec `pandoc-version: '3.1.11'` (version figée).

### Envoi Kindle

Via `dawidd6/action-send-mail@v3` (décommenté et opérationnel).

### Secrets requis (documentés dans le workflow)

| Secret | Description |
|---|---|
| `SMTP_SERVER` | Ex. `smtp.gmail.com` |
| `SMTP_PORT` | Ex. `587` |
| `SMTP_USERNAME` | Adresse email expéditrice |
| `SMTP_PASSWORD` | Mot de passe d'application |
| `KINDLE_EMAIL` | Adresse `@kindle.com` de la liseuse |

### Release Asset

Sur tag `kindle-*` : les fichiers générés (epub, pdf, html selon format) sont joints à la Release GitHub.

---

## Dépendances optionnelles

| Outil | Usage | Installation si absent |
|---|---|---|
| `fzf` | `manifest.sh --interactive` | `brew install fzf` |
| ImageMagick (`convert`) | Génération couverture | `brew install imagemagick` |
| `msmtp` | `--send` en local | `brew install msmtp` + `~/.msmtprc` |
| lualatex/xelatex | `--pdf` | `brew install --cask mactex-no-gui` |

Chaque dépendance manquante produit un message d'erreur clair avec la commande d'installation, sauf `convert` et `msmtp` qui sont non bloquants (warning + build continue sans la fonctionnalité).

---

## Ce qui ne change pas

- `book.md` — inchangé
- Le mode manuel (`manifest.yaml` édité à la main) — toujours valide
- L'envoi local via `--send` (msmtp) — conservé
- La détection de `cover.png` statique — préservée
- La détection de `metadata.xml` — préservée
