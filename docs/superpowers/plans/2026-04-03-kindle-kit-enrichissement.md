# kindle-kit Enrichissement Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Enrichir le kit `.kindle/` de 6 fonctionnalités nouvelles (UUID, couverture générée, sélection de fichiers, HTML, numérotation, envoi Actions) tout en corrigeant 3 bugs CSS/Pandoc existants.

**Architecture:** Approche modulaire — `build.sh` reste orchestrateur, les nouvelles fonctionnalités sont isolées dans `.kindle/lib/` (sourcées par build.sh) et `.kindle/manifest.sh` (script standalone). Toutes les dépendances optionnelles sont vérifiées au runtime avec un message d'erreur clair.

**Tech Stack:** Bash 3.2+ (compatibilité macOS), Python 3 (inline snippets, pas de lib externe), Pandoc 3.x, ImageMagick `convert` (optionnel), fzf (optionnel), `dawidd6/action-send-mail@v3` (GitHub Actions).

---

## Fichiers concernés

| Fichier | Action |
|---|---|
| `.kindle/styles/kindle.css` | Modifier (corrections CSS) |
| `.kindle/build.sh` | Modifier (--split-level=1, uuid, cover, --html, number_chapters) |
| `.kindle/config.yaml` | Modifier (ajouter uuid, number_chapters) |
| `.kindle/lib/uuid.sh` | Créer |
| `.kindle/lib/cover.sh` | Créer |
| `.kindle/manifest.sh` | Créer |
| `.kindle/.kindleignore` | Créer |
| `.kindle/.github/workflows/build-ebook.yml` | Réécrire |

---

## Task 1 : Corrections immédiates — CSS + --split-level=1

**Files:**
- Modify: `.kindle/styles/kindle.css`
- Modify: `.kindle/build.sh`

- [ ] **Step 1 : Corriger `kindle.css` — règles `body`**

Remplacer le bloc `body` actuel (lignes 14-23) :

```css
body {
  font-family: inherit;
  font-size: 1em;
  line-height: 1.6;
  color: #000;
  background-color: transparent !important;
  text-align: justify;
  hyphens: auto;
  -webkit-hyphens: auto;
  word-break: break-word;
}
```

> **Pourquoi** : `background: #fff` provoque un fond gris parasite sur Kindle. `font-family: inherit` respecte la police choisie par l'utilisateur sur la liseuse.

- [ ] **Step 2 : Ajouter `--split-level=1` dans `build.sh`**

Localiser le bloc `PANDOC_ARGS` (vers ligne 106). Ajouter `--split-level=1` après `--epub-chapter-level 2` :

```bash
PANDOC_ARGS=(
  --from markdown+smart+pipe_tables+fenced_code_blocks+auto_identifiers
  --to epub"${EPUB_VERSION:-3}"
  --output "$OUTPUT_EPUB"
  --css "$CSS"
  --metadata "title=$TITLE"
  --metadata "author=$AUTHOR"
  --metadata "lang=$LANG"
  --highlight-style "${HIGHLIGHT:-pygments}"
  --epub-chapter-level 2
  --split-level=1
)
```

> **Pourquoi** : sans `--split-level=1`, la navigation entre chapitres sur Kindle ne fonctionne pas correctement. C'est le bug le plus impactant.

- [ ] **Step 3 : Vérifier que le build fonctionne encore**

```bash
cd /chemin/vers/un-repo-avec-.kindle
./.kindle/build.sh
# Attendu : [OK] EPUB généré : .kindle/output/ebook.epub
# Pas d'erreur Pandoc
```

- [ ] **Step 4 : Commit**

```bash
git add .kindle/styles/kindle.css .kindle/build.sh
git commit -m "fix: CSS transparent bg + font-family inherit + --split-level=1 pour navigation Kindle"
```

---

## Task 2 : UUID — `lib/uuid.sh` + `config.yaml`

**Files:**
- Modify: `.kindle/config.yaml`
- Create: `.kindle/lib/uuid.sh`
- Modify: `.kindle/build.sh`

- [ ] **Step 1 : Ajouter `uuid` dans `config.yaml`**

Ajouter après la clé `output_filename` :

```yaml
# ── Identifiant unique de l'eBook ────────────────────────────
# Généré automatiquement au premier build, ne pas modifier ensuite.
# Permet à la liseuse de reconnaître les mises à jour comme une
# révision du même livre plutôt que d'en créer un nouveau.
uuid: ""
```

- [ ] **Step 2 : Créer `.kindle/lib/uuid.sh`**

```bash
#!/usr/bin/env bash
# lib/uuid.sh — Génère et persiste l'UUID de l'eBook dans config.yaml.
# Sourcé par build.sh. Requiert que info/warn/success soient définis.
# Usage : ensure_uuid "$CONFIG"  → exporte $UUID

_uuid_read_config() {
  local config="$1"
  python3 - "$config" <<'PYEOF'
import sys, re
path = sys.argv[1]
with open(path) as f:
    for line in f:
        m = re.match(r'^uuid:\s*"?([^"#\n]*)"?\s*$', line)
        if m:
            val = m.group(1).strip().strip('"')
            print(val)
            break
PYEOF
}

_uuid_write_config() {
  local config="$1"
  local new_uuid="$2"
  python3 - "$config" "$new_uuid" <<'PYEOF'
import sys, re
config_path, new_uuid = sys.argv[1], sys.argv[2]
with open(config_path) as f:
    content = f.read()
content = re.sub(r'^uuid:.*$', f'uuid: "{new_uuid}"', content, flags=re.MULTILINE)
with open(config_path, 'w') as f:
    f.write(content)
PYEOF
}

ensure_uuid() {
  local config="$1"
  UUID=$(_uuid_read_config "$config")
  if [[ -z "$UUID" ]]; then
    UUID=$(python3 -c "import uuid; print(uuid.uuid4())")
    _uuid_write_config "$config" "$UUID"
    info "UUID généré et persisté dans config.yaml : $UUID"
  else
    info "UUID existant : $UUID"
  fi
  export UUID
}
```

- [ ] **Step 3 : Sourcer `lib/uuid.sh` dans `build.sh` et passer l'UUID à Pandoc**

Dans `build.sh`, après la définition des fonctions de couleur et avant le parsing des options, ajouter :

```bash
# Charger les modules lib/
source "$SCRIPT_DIR/lib/uuid.sh"
source "$SCRIPT_DIR/lib/cover.sh"
```

> Note : `lib/cover.sh` n'existe pas encore — il sera créé en Task 3. En attendant, ajouter uniquement `source "$SCRIPT_DIR/lib/uuid.sh"`.

Après la lecture de `config.yaml` (bloc `OUTPUT_EPUB=...`), ajouter :

```bash
# ── UUID ──────────────────────────────────────────────────────
ensure_uuid "$CONFIG"
```

Dans le bloc `PANDOC_ARGS`, ajouter après `--metadata "lang=$LANG"` :

```bash
  --metadata "identifier=urn:uuid:$UUID"
```

- [ ] **Step 4 : Vérifier le comportement UUID**

```bash
# Premier build : uuid doit être vide dans config.yaml
grep "^uuid:" .kindle/config.yaml
# Attendu : uuid: ""

./.kindle/build.sh
# Attendu : [INFO] UUID généré et persisté dans config.yaml : xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx

grep "^uuid:" .kindle/config.yaml
# Attendu : uuid: "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"

# Second build : même UUID réutilisé
./.kindle/build.sh
# Attendu : [INFO] UUID existant : xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

- [ ] **Step 5 : Commit**

```bash
git add .kindle/config.yaml .kindle/lib/uuid.sh .kindle/build.sh
git commit -m "feat: UUID eBook généré une fois et persisté dans config.yaml"
```

---

## Task 3 : Couverture générée — `lib/cover.sh`

**Files:**
- Create: `.kindle/lib/cover.sh`
- Modify: `.kindle/build.sh`

- [ ] **Step 1 : Créer `.kindle/lib/cover.sh`**

```bash
#!/usr/bin/env bash
# lib/cover.sh — Génère cover.png via ImageMagick si absent.
# Sourcé par build.sh. Requiert que info/warn/success soient définis.
# Usage : generate_cover "$OUTPUT_COVER" "$TITLE" "$AUTHOR" "$REPO_NAME" "$TIMESTAMP"
# Si cover.png existe déjà → ne fait rien.
# Si ImageMagick absent → warning non bloquant, build continue sans couverture.

generate_cover() {
  local output="$1"
  local title="$2"
  local author="$3"
  local repo_name="$4"
  local timestamp="$5"

  if [[ -f "$output" ]]; then
    info "Couverture existante conservée : $(basename "$output")"
    return 0
  fi

  if ! command -v convert &>/dev/null; then
    warn "ImageMagick non trouvé (brew install imagemagick) — build sans couverture"
    return 0
  fi

  # Génération : fond blanc 1600x2400 (ratio Kindle standard)
  # caption: gère le retour à la ligne automatique pour les titres longs
  convert \
    -size 1600x2400 xc:white \
    \( -size 1400x320 -background white -fill black \
       -pointsize 85 -gravity Center caption:"${title}" \) \
    -gravity North -geometry +0+220 -composite \
    \( -size 1400x120 -background white -fill "#444444" \
       -pointsize 48 -gravity Center caption:"${author}" \) \
    -gravity North -geometry +0+600 -composite \
    \( -size 1400x80 -background white -fill "#888888" \
       -pointsize 36 -gravity Center caption:"${repo_name}" \) \
    -gravity South -geometry +0+220 -composite \
    \( -size 1400x65 -background white -fill "#aaaaaa" \
       -pointsize 28 -gravity Center caption:"Généré le ${timestamp}" \) \
    -gravity South -geometry +0+130 -composite \
    "$output"

  success "Couverture générée : $(basename "$output")"
}
```

- [ ] **Step 2 : Mettre à jour le `source` dans `build.sh`**

Remplacer la ligne temporaire par les deux sources :

```bash
source "$SCRIPT_DIR/lib/uuid.sh"
source "$SCRIPT_DIR/lib/cover.sh"
```

- [ ] **Step 3 : Appeler `generate_cover` dans `build.sh`**

Après le bloc `ensure_uuid "$CONFIG"`, ajouter :

```bash
# ── Couverture ────────────────────────────────────────────────
REPO_NAME=$(basename "$REPO_ROOT")
BUILD_TIMESTAMP=$(date '+%d/%m/%Y %H:%M')
COVER="$SCRIPT_DIR/cover.png"
generate_cover "$COVER" "$TITLE" "$AUTHOR" "$REPO_NAME" "$BUILD_TIMESTAMP"
```

Le bloc de détection de couverture existant dans `PANDOC_ARGS` (ligne `[[ -f "$COVER" ]] && PANDOC_ARGS+=(...)`) reste inchangé — il détectera la couverture fraîchement générée.

- [ ] **Step 4 : Vérifier avec ImageMagick présent**

```bash
# S'assurer qu'il n'y a pas de cover.png existant
rm -f .kindle/cover.png

./.kindle/build.sh
# Attendu :
# [INFO]  Couverture existante conservée : (rien, pas encore générée)
# [OK]    Couverture générée : cover.png
# [OK]    EPUB généré : .kindle/output/ebook.epub
```

- [ ] **Step 5 : Vérifier le comportement quand ImageMagick est absent (simulation)**

```bash
# Tester le fallback sans ImageMagick en renommant temporairement
sudo mv $(which convert) $(which convert).bak 2>/dev/null || \
  PATH_SANS_CONVERT=$(echo $PATH | tr ':' '\n' | grep -v "imagemagick" | tr '\n' ':')

# Ou simplement vérifier manuellement que le warning apparaît si convert absent
# en lisant le code de lib/cover.sh — le build doit continuer sans erreur fatale
```

- [ ] **Step 6 : Commit**

```bash
git add .kindle/lib/cover.sh .kindle/build.sh
git commit -m "feat: génération automatique de couverture EPUB via ImageMagick"
```

---

## Task 4 : `manifest.sh` + `.kindleignore`

**Files:**
- Create: `.kindle/manifest.sh`
- Create: `.kindle/.kindleignore`

- [ ] **Step 1 : Créer `.kindle/.kindleignore`**

```
# .kindleignore — Fichiers exclus du mode auto-discover de manifest.sh
# Syntaxe : un pattern glob par ligne (relatif à la racine du dépôt)
# Les commentaires (#) et lignes vides sont ignorés.
# .kindle/ et output/ sont toujours exclus, inutile de les lister ici.

# Exemples :
# CHANGELOG.md
# node_modules/**
# docs/draft-*.md
# **/TODO.md
```

- [ ] **Step 2 : Créer `.kindle/manifest.sh`**

```bash
#!/usr/bin/env bash
# manifest.sh — Génère manifest.yaml à partir d'une sélection de fichiers .md
#
# Usage :
#   ./.kindle/manifest.sh --interactive   Sélection via fzf (TAB=cocher, ENTER=valider)
#   ./.kindle/manifest.sh --auto          Auto-discover + exclusions .kindleignore
#
# Le manifest généré liste les chemins relatifs à la racine du dépôt.
# En mode --interactive, l'ordre dans le manifest = ordre alphabétique des fichiers,
# indépendamment de l'ordre de sélection. Réordonner manifest.yaml manuellement si besoin.

set -euo pipefail

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
REPO_ROOT="$(cd "$SCRIPT_DIR/.." && pwd)"
MANIFEST="$SCRIPT_DIR/manifest.yaml"
KINDLEIGNORE="$SCRIPT_DIR/.kindleignore"

# ── Couleurs ─────────────────────────────────────────────────
RED='\033[0;31m'; GREEN='\033[0;32m'; YELLOW='\033[1;33m'
BLUE='\033[0;34m'; NC='\033[0m'
info()    { echo -e "${BLUE}[INFO]${NC}  $*"; }
success() { echo -e "${GREEN}[OK]${NC}    $*"; }
warn()    { echo -e "${YELLOW}[WARN]${NC}  $*"; }
error()   { echo -e "${RED}[ERROR]${NC} $*" >&2; exit 1; }

# ── Parsing des options ──────────────────────────────────────
MODE=""
for arg in "$@"; do
  case $arg in
    --interactive) MODE="interactive" ;;
    --auto)        MODE="auto" ;;
    --help)
      echo "Usage: $0 [--interactive|--auto]"
      echo "  --interactive  Sélection manuelle via fzf (brew install fzf)"
      echo "  --auto         Auto-discover, exclusions via .kindle/.kindleignore"
      exit 0 ;;
  esac
done

[[ -z "$MODE" ]] && error "Mode requis : --interactive ou --auto\nUsage : $0 [--interactive|--auto]"

# ── Recherche des fichiers .md ───────────────────────────────
# Exclut toujours .kindle/ et */output/*
# Retourne les chemins absolus, triés alphabétiquement
# Compatible bash 3.2 (pas de mapfile)
find_md_files() {
  find "$REPO_ROOT" -name "*.md" \
    -not -path "$SCRIPT_DIR/*" \
    -not -path "*/output/*" \
    | sort
}

# ── Vérification .kindleignore ───────────────────────────────
# Retourne 0 (vrai) si le fichier doit être ignoré
is_ignored() {
  local filepath="$1"
  local rel="${filepath#$REPO_ROOT/}"

  [[ ! -f "$KINDLEIGNORE" ]] && return 1

  while IFS= read -r pattern; do
    [[ "$pattern" =~ ^[[:space:]]*#  ]] && continue
    [[ "$pattern" =~ ^[[:space:]]*$  ]] && continue
    case "$rel" in
      $pattern) return 0 ;;
    esac
  done < "$KINDLEIGNORE"
  return 1
}

# ── Confirmation avant écrasement ───────────────────────────
confirm_overwrite() {
  if [[ -f "$MANIFEST" ]]; then
    echo ""
    warn "Un manifest.yaml existe déjà."
    printf "  Écraser ? [o/N] "
    read -r answer
    [[ "$answer" =~ ^[oO]$ ]] || { info "Annulé. manifest.yaml inchangé."; exit 0; }
  fi
}

# ── Écriture du manifest.yaml ────────────────────────────────
write_manifest() {
  local files_list="$1"   # chemin vers fichier temporaire listant les chemins absolus

  local count=0
  while IFS= read -r f; do
    (( count++ )) || true
  done < "$files_list"

  {
    echo "# manifest.yaml — généré par manifest.sh le $(date '+%Y-%m-%d %H:%M')"
    echo "files:"
    while IFS= read -r f; do
      echo "  - ${f#$REPO_ROOT/}"
    done < "$files_list"
  } > "$MANIFEST"

  success "manifest.yaml écrit avec $count fichier(s) : $MANIFEST"
}

# ── Mode interactif (fzf) ────────────────────────────────────
if [[ "$MODE" == "interactive" ]]; then
  command -v fzf &>/dev/null || \
    error "fzf n'est pas installé.\nInstallez-le : brew install fzf"

  info "Sélectionnez les fichiers Markdown à inclure :"
  info "  TAB    = cocher/décocher"
  info "  ENTER  = valider la sélection"
  echo ""

  TMPFILE=$(mktemp)
  # fzf reçoit les chemins relatifs pour l'affichage, on reconstitue les absolus
  find_md_files \
    | sed "s|$REPO_ROOT/||" \
    | fzf --multi \
          --prompt="Fichiers Markdown > " \
          --header="TAB: cocher | ENTER: valider | ESC: annuler" \
    | sed "s|^|$REPO_ROOT/|" \
    > "$TMPFILE" || true

  if [[ ! -s "$TMPFILE" ]]; then
    warn "Aucun fichier sélectionné. manifest.yaml inchangé."
    rm -f "$TMPFILE"
    exit 0
  fi

  info "Fichiers sélectionnés :"
  while IFS= read -r f; do
    info "  ✓ ${f#$REPO_ROOT/}"
  done < "$TMPFILE"

  confirm_overwrite
  write_manifest "$TMPFILE"
  rm -f "$TMPFILE"

# ── Mode auto-discover ───────────────────────────────────────
elif [[ "$MODE" == "auto" ]]; then
  TMPFILE=$(mktemp)

  info "Parcours récursif de $REPO_ROOT..."

  while IFS= read -r f; do
    if is_ignored "$f"; then
      info "  ✗ ignoré : ${f#$REPO_ROOT/}"
    else
      info "  ✓ ${f#$REPO_ROOT/}"
      echo "$f" >> "$TMPFILE"
    fi
  done < <(find_md_files)

  if [[ ! -s "$TMPFILE" ]]; then
    rm -f "$TMPFILE"
    error "Aucun fichier .md trouvé (tous ignorés ou repo vide)."
  fi

  FOUND=$(wc -l < "$TMPFILE" | tr -d ' ')
  info "$FOUND fichier(s) retenu(s)."

  confirm_overwrite
  write_manifest "$TMPFILE"
  rm -f "$TMPFILE"
fi
```

- [ ] **Step 3 : Rendre `manifest.sh` exécutable**

```bash
chmod +x .kindle/manifest.sh
```

- [ ] **Step 4 : Tester le mode `--auto`**

```bash
./.kindle/manifest.sh --auto
# Attendu :
# [INFO]  Parcours récursif de /chemin/repo...
# [INFO]    ✓ README.md
# [INFO]    ✓ .kindle/book.md
# [INFO]  2 fichier(s) retenu(s).
# [OK]    manifest.yaml écrit avec 2 fichier(s)

cat .kindle/manifest.yaml
# Attendu : fichier YAML avec section "files:" listant les .md trouvés
```

- [ ] **Step 5 : Tester le mode `--interactive` (vérification manuelle)**

```bash
./.kindle/manifest.sh --interactive
# Attendu : interface fzf s'ouvre, on peut cocher des fichiers avec TAB
# Après ENTER : manifest.yaml mis à jour
```

- [ ] **Step 6 : Tester le `.kindleignore`**

```bash
# Ajouter un pattern dans .kindleignore
echo "README.md" >> .kindle/.kindleignore

./.kindle/manifest.sh --auto
# Attendu : README.md apparaît avec ✗ ignoré

# Nettoyer
sed -i '' '/^README.md$/d' .kindle/.kindleignore  # macOS
# ou : sed -i '/^README.md$/d' .kindle/.kindleignore  # Linux
```

- [ ] **Step 7 : Commit**

```bash
git add .kindle/manifest.sh .kindle/.kindleignore
git commit -m "feat: manifest.sh — sélection interactive fzf et auto-discover avec .kindleignore"
```

---

## Task 5 : `build.sh` — format HTML + numérotation chapitres

**Files:**
- Modify: `.kindle/config.yaml`
- Modify: `.kindle/build.sh`

- [ ] **Step 1 : Ajouter `number_chapters` dans `config.yaml`**

Après la clé `uuid`, ajouter :

```yaml
# ── Options de mise en forme ──────────────────────────────────
number_chapters: false      # true → numérotation automatique des titres (1., 1.1., etc.)
```

- [ ] **Step 2 : Lire `number_chapters` dans `build.sh`**

Dans le bloc de lecture `config.yaml`, après `KINDLE_EMAIL=$(read_yaml "kindle_email")`, ajouter :

```bash
NUMBER_CHAPTERS=$(read_yaml "number_chapters" || echo "false")
```

> Note : `read_yaml` retourne une chaîne vide si la clé est absente. Le `|| echo "false"` est un garde-fou.

- [ ] **Step 3 : Appliquer `number_chapters` dans `PANDOC_ARGS`**

Après la ligne `[[ "$TOC" == "true" ]] && PANDOC_ARGS+=(--toc --toc-depth="${TOC_DEPTH:-3}")`, ajouter :

```bash
# Numérotation des chapitres
[[ "$NUMBER_CHAPTERS" == "true" ]] && PANDOC_ARGS+=(--number-sections)
```

- [ ] **Step 4 : Ajouter le flag `--html` dans le parsing des options**

Dans le bloc `for arg in "$@"`, ajouter :

```bash
    --html) BUILD_HTML=true ;;
```

Et initialiser la variable en haut du bloc d'initialisation (après `BUILD_PDF=false`) :

```bash
BUILD_HTML=false
```

Mettre à jour le `--help` :

```bash
    --help)
      echo "Usage: $0 [--pdf] [--html] [--send]"
      echo "  --pdf   Génère aussi un PDF"
      echo "  --html  Génère aussi un fichier HTML standalone"
      echo "  --send  Envoie l'EPUB à ton Kindle (configure kindle_email dans config.yaml)"
      exit 0 ;;
```

- [ ] **Step 5 : Ajouter la définition du chemin HTML**

Après `OUTPUT_PDF="$OUTPUT_DIR/${OUTPUT_STEM}.pdf"`, ajouter :

```bash
OUTPUT_HTML="$OUTPUT_DIR/${OUTPUT_STEM}.html"
```

- [ ] **Step 6 : Ajouter le bloc de construction HTML**

Après le bloc PDF (juste avant le bloc `--send`), ajouter :

```bash
# ── Construction HTML standalone (optionnel) ─────────────────
if [[ "$BUILD_HTML" == true ]]; then
  info "Génération du HTML..."
  pandoc \
    --from markdown+smart+pipe_tables+fenced_code_blocks \
    --to html5 \
    --standalone \
    --embed-resources \
    --output "$OUTPUT_HTML" \
    --css "$CSS" \
    --metadata "title=$TITLE" \
    --metadata "author=$AUTHOR" \
    --highlight-style "${HIGHLIGHT:-pygments}" \
    "${INPUT_FILES[@]}"
  success "HTML généré : $OUTPUT_HTML"
fi
```

- [ ] **Step 7 : Mettre à jour le résumé final**

Dans le bloc résumé (lignes `echo -e "  EPUB : ..."`), ajouter après la ligne PDF :

```bash
[[ "$BUILD_HTML" == true && -f "$OUTPUT_HTML" ]] && echo -e "  HTML : $OUTPUT_HTML"
```

- [ ] **Step 8 : Tester `--html`**

```bash
./.kindle/build.sh --html
# Attendu :
# [INFO]  Génération du HTML...
# [OK]    HTML généré : .kindle/output/ebook.html

# Vérifier que le HTML est standalone (contient le CSS inline)
grep -c "<style>" .kindle/output/ebook.html
# Attendu : >= 1
```

- [ ] **Step 9 : Tester `number_chapters: true`**

```bash
# Dans config.yaml, mettre number_chapters: true temporairement
./.kindle/build.sh
# Ouvrir l'EPUB et vérifier que les titres sont numérotés (1. Intro, 2. Chapitre...)
# Remettre number_chapters: false après le test
```

- [ ] **Step 10 : Commit**

```bash
git add .kindle/config.yaml .kindle/build.sh
git commit -m "feat: format HTML standalone + numérotation chapitres via config.yaml"
```

---

## Task 6 : GitHub Actions refondu

**Files:**
- Modify: `.kindle/.github/workflows/build-ebook.yml`

- [ ] **Step 1 : Réécrire `build-ebook.yml`**

Remplacer intégralement le contenu du fichier par :

```yaml
name: Build Kindle eBook

# ── Déclencheurs ──────────────────────────────────────────────
# - Tag kindle-* : build complet (epub+pdf) + Release Asset + envoi Kindle
# - workflow_dispatch : build manuel avec choix du format

on:
  push:
    tags:
      - "kindle-*"
  workflow_dispatch:
    inputs:
      format:
        description: "Format de sortie"
        required: true
        default: "epub"
        type: choice
        options:
          - epub
          - epub+pdf
          - epub+html
          - epub+pdf+html

jobs:
  build:
    runs-on: ubuntu-latest
    env:
      FORCE_JAVASCRIPT_ACTIONS_TO_NODE24: true

    steps:
      # ── Checkout ───────────────────────────────────────────
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      # ── Pandoc (version figée pour reproductibilité) ───────
      - name: Install Pandoc
        uses: r-lib/actions/setup-pandoc@v2
        with:
          pandoc-version: '3.1.11'

      # ── Build EPUB (toujours) ──────────────────────────────
      - name: Build EPUB
        run: |
          chmod +x .kindle/build.sh
          ./.kindle/build.sh

      # ── Build PDF (sur tag ou si format contient "pdf") ────
      - name: Install LaTeX for PDF
        if: >
          github.event_name == 'push' ||
          contains(github.event.inputs.format, 'pdf')
        run: |
          sudo apt-get update -qq
          sudo apt-get install -y texlive-xetex texlive-fonts-recommended

      - name: Build PDF
        if: >
          github.event_name == 'push' ||
          contains(github.event.inputs.format, 'pdf')
        run: ./.kindle/build.sh --pdf

      # ── Build HTML ─────────────────────────────────────────
      - name: Build HTML
        if: contains(github.event.inputs.format, 'html')
        run: ./.kindle/build.sh --html

      # ── Lecture du nom de fichier depuis config.yaml ───────
      - name: Read output filename
        id: config
        run: |
          STEM=$(python3 - .kindle/config.yaml output_filename <<'EOF'
          import sys, re
          path, key = sys.argv[1], sys.argv[2]
          with open(path) as f:
              for line in f:
                  m = re.match(rf'^{re.escape(key)}:\s*"?([^"#\n]+)"?\s*$', line)
                  if m:
                      print(m.group(1).strip())
                      break
          EOF
          )
          echo "stem=$STEM" >> "$GITHUB_OUTPUT"

      # ── Upload artefacts (workflow_dispatch) ───────────────
      - name: Upload EPUB artifact
        if: github.event_name == 'workflow_dispatch'
        uses: actions/upload-artifact@v4
        with:
          name: ebook-epub
          path: .kindle/output/${{ steps.config.outputs.stem }}.epub
          retention-days: 30

      - name: Upload PDF artifact
        if: >
          github.event_name == 'workflow_dispatch' &&
          contains(github.event.inputs.format, 'pdf')
        uses: actions/upload-artifact@v4
        with:
          name: ebook-pdf
          path: .kindle/output/${{ steps.config.outputs.stem }}.pdf
          retention-days: 30

      - name: Upload HTML artifact
        if: >
          github.event_name == 'workflow_dispatch' &&
          contains(github.event.inputs.format, 'html')
        uses: actions/upload-artifact@v4
        with:
          name: ebook-html
          path: .kindle/output/${{ steps.config.outputs.stem }}.html
          retention-days: 30

      # ── Release Asset (push tag kindle-*) ──────────────────
      - name: Create GitHub Release with assets
        if: github.event_name == 'push' && startsWith(github.ref, 'refs/tags/')
        uses: softprops/action-gh-release@v2
        with:
          files: |
            .kindle/output/${{ steps.config.outputs.stem }}.epub
            .kindle/output/${{ steps.config.outputs.stem }}.pdf
          generate_release_notes: true
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

      # ── Envoi Kindle par email (push tag kindle-*) ─────────
      # Secrets à configurer : Settings → Secrets and variables → Actions
      #
      #   SMTP_SERVER    : serveur SMTP           ex: smtp.gmail.com
      #   SMTP_PORT      : port SMTP              ex: 587
      #   SMTP_USERNAME  : email expéditeur       ex: moi@gmail.com
      #   SMTP_PASSWORD  : mot de passe d'app     https://myaccount.google.com/apppasswords
      #   KINDLE_EMAIL   : adresse @kindle.com    ex: moi@kindle.com
      #
      # Côté Amazon : Compte → Contenu et appareils → Paramètres → Documents personnels
      # → ajouter SMTP_USERNAME comme expéditeur autorisé
      #
      # Si les secrets ne sont pas configurés, ce step échoue silencieusement
      # (continue-on-error: true) sans bloquer la Release.
      - name: Send to Kindle
        if: github.event_name == 'push' && startsWith(github.ref, 'refs/tags/')
        continue-on-error: true
        uses: dawidd6/action-send-mail@v3
        with:
          server_address: ${{ secrets.SMTP_SERVER }}
          server_port: ${{ secrets.SMTP_PORT }}
          username: ${{ secrets.SMTP_USERNAME }}
          password: ${{ secrets.SMTP_PASSWORD }}
          subject: ${{ steps.config.outputs.stem }}
          body: "eBook généré par kindle-kit — ${{ github.ref_name }}"
          to: ${{ secrets.KINDLE_EMAIL }}
          from: "GitHub Actions <${{ secrets.SMTP_USERNAME }}>"
          attachments: .kindle/output/${{ steps.config.outputs.stem }}.epub
```

- [ ] **Step 2 : Vérifier la syntaxe YAML**

```bash
python3 -c "import yaml; yaml.safe_load(open('.kindle/.github/workflows/build-ebook.yml'))" && echo "YAML valide"
# Attendu : YAML valide
```

- [ ] **Step 3 : Commit**

```bash
git add .kindle/.github/workflows/build-ebook.yml
git commit -m "feat: GitHub Actions refondu — Pandoc figé, envoi Kindle via action-send-mail, formats html/pdf/epub+html"
```

---

## Checklist de vérification finale

Avant de considérer l'implémentation terminée :

- [ ] `build.sh` : `--split-level=1` présent dans `PANDOC_ARGS`
- [ ] `kindle.css` : `body` a `background-color: transparent !important` et `font-family: inherit`
- [ ] `config.yaml` : clés `uuid` et `number_chapters` présentes
- [ ] `lib/uuid.sh` : premier build génère l'UUID, second build le réutilise
- [ ] `lib/cover.sh` : génère `cover.png` si absent et ImageMagick présent
- [ ] `manifest.sh --auto` : liste les `.md` hors `.kindle/` et `output/`
- [ ] `manifest.sh --interactive` : ouvre fzf, écrit `manifest.yaml`
- [ ] `.kindleignore` : les patterns listés sont bien exclus en mode `--auto`
- [ ] `build.sh --html` : produit un `.html` standalone avec CSS inline
- [ ] `number_chapters: true` : les titres EPUB sont numérotés
- [ ] `build-ebook.yml` : YAML valide, secrets documentés en commentaires
- [ ] Tous les scripts ont le bit exécutable (`chmod +x`)
