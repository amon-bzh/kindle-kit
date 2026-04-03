# kindle-kit

Kit réutilisable pour générer un eBook EPUB (et optionnellement PDF ou HTML) à partir de fichiers Markdown, via Pandoc.

Le principe : le dossier `.kindle/` s'installe dans n'importe quel dépôt. Il embarque tout le nécessaire — script de build, configuration, styles CSS e-ink, workflow GitHub Actions — sans dépendances externes hormis Pandoc.

---

## Sommaire

- [Utiliser kindle-kit dans ton dépôt](#-utiliser-kindle-kit-dans-ton-dépôt) ← **commence ici si tu veux générer un eBook**
- [Ce dépôt (kindle-kit lui-même)](#-ce-dépôt-kindle-kit-lui-même) ← structure, contribution, développement

---

## 📦 Utiliser kindle-kit dans ton dépôt

### 1. Installer le kit

Copie le dossier `.kindle/` à la racine de ton dépôt :

```bash
git clone https://github.com/ton-compte/kindle-kit.git
cp -r kindle-kit/.kindle /chemin/vers/mon-repo/
cd /chemin/vers/mon-repo
chmod +x .kindle/build.sh
```

Ajoute `.kindle/output/` à ton `.gitignore` :

```
.kindle/output/
```

### 2. Configurer

**`.kindle/config.yaml`** — métadonnées et options Pandoc :

```yaml
title: "Mon eBook"
author: "Prénom Nom"
language: "fr"
output_filename: "ebook"        # → output/ebook.epub
kindle_email: "moi@kindle.com"  # optionnel, pour --send

epub_version: 3
toc: true
toc_depth: 3
highlight_style: monochrome     # optimisé e-ink
number_chapters: false
```

**`.kindle/manifest.yaml`** — liste ordonnée des fichiers Markdown :

```yaml
files:
  - .kindle/book.md        # introduction (toujours en premier)
  - README.md
  - docs/chapitre-01.md
  - docs/chapitre-02.md
```

Les chemins sont relatifs à la racine du dépôt. Commente une ligne avec `#` pour l'exclure temporairement.

**`.kindle/book.md`** — page d'introduction de l'eBook (personnalise le titre et le contenu).

### 3. Générer l'eBook

```bash
# EPUB uniquement
./.kindle/build.sh

# EPUB + PDF (nécessite MacTeX)
./.kindle/build.sh --pdf

# EPUB + HTML standalone
./.kindle/build.sh --html

# EPUB + envoi direct au Kindle par email
./.kindle/build.sh --send

# Tout à la fois
./.kindle/build.sh --pdf --html --send
```

L'EPUB est généré dans `.kindle/output/ebook.epub`.

### 4. Générer le manifest automatiquement (optionnel)

```bash
# Interactif avec fzf (sélection manuelle)
./.kindle/manifest.sh --interactive

# Automatique (parcourt récursivement, respecte .kindleignore)
./.kindle/manifest.sh --auto
```

### 5. Prérequis

| Outil | Rôle | Installation |
|---|---|---|
| **Pandoc** | Obligatoire | `brew install pandoc` |
| **Python 3** | Obligatoire (lecture YAML) | pré-installé sur macOS |
| **MacTeX** | Optionnel (PDF) | `brew install --cask mactex-no-gui` |
| **msmtp** | Optionnel (envoi email) | `brew install msmtp` |
| **ImageMagick** | Optionnel (couverture auto) | `brew install imagemagick` |

### 6. GitHub Actions

Copie le workflow dans ton dépôt :

```bash
mkdir -p .github/workflows
cp kindle-kit/.kindle/.github/workflows/build-ebook.yml .github/workflows/
```

**Déclenchement manuel** (workflow_dispatch) :

1. GitHub → **Actions** → **Build Kindle eBook** → **Run workflow**
2. Choix du format : `epub`, `epub+pdf`, `epub+html`, `epub+pdf+html`
3. L'artefact est disponible en téléchargement à la fin du job

**Déclenchement sur tag** :

```bash
git tag kindle-v1.0
git push origin kindle-v1.0
```

L'EPUB et le PDF sont automatiquement joints à la **Release GitHub**.

**Envoi automatique au Kindle** — configure ces secrets dans Settings → Secrets and variables → Actions :

| Secret | Valeur |
|---|---|
| `SMTP_SERVER` | `smtp.gmail.com` |
| `SMTP_PORT` | `587` |
| `SMTP_USERNAME` | ton adresse Gmail |
| `SMTP_PASSWORD` | mot de passe d'application Gmail |
| `KINDLE_EMAIL` | ton adresse `@kindle.com` |

> Côté Amazon : Compte → Contenu et appareils → Paramètres → Documents personnels → ajouter `SMTP_USERNAME` comme expéditeur autorisé.

### 7. Envoi Kindle local (--send)

Installe et configure `msmtp` :

```bash
brew install msmtp
```

Crée `~/.msmtprc` :

```ini
defaults
auth           on
tls            on
tls_trust_file /etc/ssl/cert.pem

account        gmail
host           smtp.gmail.com
port           587
from           moi@gmail.com
user           moi@gmail.com
password       MOT_DE_PASSE_APPLICATION

account default : gmail
```

> Gmail : utilise un [mot de passe d'application](https://myaccount.google.com/apppasswords), pas ton mot de passe principal.

---

## 🛠 Ce dépôt (kindle-kit lui-même)

### Structure

```
kindle-kit/
├── .kindle/                     ← Le kit (à copier dans tes dépôts)
│   ├── build.sh                 ← Script principal bash
│   ├── config.yaml              ← Métadonnées et options (exemple)
│   ├── manifest.yaml            ← Liste des fichiers (exemple)
│   ├── manifest.sh              ← Générateur de manifest
│   ├── book.md                  ← Introduction eBook (exemple)
│   ├── .kindleignore            ← Patterns exclus par manifest --auto
│   ├── styles/
│   │   └── kindle.css           ← CSS optimisé e-ink
│   ├── lib/
│   │   ├── uuid.sh              ← Génère et persiste l'UUID
│   │   └── cover.sh             ← Génère cover.png via ImageMagick
│   ├── INSTALL.md               ← Guide d'installation détaillé
│   └── .github/
│       └── workflows/
│           └── build-ebook.yml  ← Workflow GitHub Actions (à copier)
├── docs/                        ← Documentation complémentaire
├── CLAUDE.md                    ← Instructions pour Claude Code
└── README.md                    ← Ce fichier
```

### Flux de build (build.sh)

1. Lecture de `config.yaml` via un snippet Python inline
2. Parsing de `manifest.yaml` en bash — chemins résolus depuis `REPO_ROOT` (parent de `.kindle/`)
3. `lib/uuid.sh` — génère et persiste l'UUID dans `config.yaml` (premier build uniquement)
4. `lib/cover.sh` — génère `cover.png` via ImageMagick si absent (non-bloquant)
5. Pandoc compile tous les fichiers dans l'ordre avec métadonnées et CSS
6. Si `cover.png` existe dans `.kindle/`, il est utilisé comme couverture EPUB
7. Si `metadata.xml` existe dans `.kindle/`, il est injecté comme métadonnées EPUB supplémentaires

### Gotchas Pandoc 3.x

- Utiliser `--split-level=1` pour la navigation Kindle — **ne pas combiner avec `--epub-chapter-level`** (remplacé dans Pandoc 3.x)
- HTML standalone : utiliser `--embed-resources` — `--self-contained` est déprécié depuis Pandoc 2.19
- Version figée dans le workflow CI : `3.1.11` — tester avant de mettre à jour

### Règle Markdown (Pandoc)

Une ligne vide est **obligatoire** entre un paragraphe et un bloc liste. Sans elle, Pandoc fusionne la liste dans le paragraphe précédent. Cette règle s'applique aussi après une ligne se terminant par `:`.

```markdown
<!-- ✗ Incorrect -->
Voici les points :
- item 1
- item 2

<!-- ✓ Correct -->
Voici les points :

- item 1
- item 2
```

### Référence

`~/Developer/DocsReferences/EBOOK_KINDLE_PIPELINE.md` — capitalisation opérationnelle sur ce pipeline (CSS Kindle, envoi email, GitHub Actions, gotchas bash macOS vs Linux).
