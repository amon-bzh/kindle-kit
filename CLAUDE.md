# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Description

**kindle-kit** est un kit réutilisable : le dossier `.kindle/` s'installe dans n'importe quel dépôt pour générer un eBook EPUB (et optionnellement PDF) à partir de fichiers Markdown, via Pandoc.

## Commandes principales

```bash
# Générer l'EPUB
./.kindle/build.sh

# Générer EPUB + PDF (nécessite lualatex ou xelatex)
./.kindle/build.sh --pdf

# Générer et envoyer au Kindle par email
./.kindle/build.sh --send

# Tout à la fois
./.kindle/build.sh --pdf --send
```

L'EPUB est généré dans `.kindle/output/ebook.epub`.

## Prérequis

- **Pandoc** (obligatoire) : `brew install pandoc`
- **Python 3** (obligatoire, pour lire les YAML) : déjà présent sur macOS
- **MacTeX** (optionnel, pour `--pdf`) : `brew install --cask mactex-no-gui`
- **msmtp** (optionnel, pour `--send`) : `brew install msmtp` + configuration `~/.msmtprc`

## Architecture

Le kit est entièrement contenu dans `.kindle/` :

| Fichier | Rôle |
|---|---|
| `build.sh` | Script principal bash — lit config + manifest, appelle Pandoc |
| `config.yaml` | Métadonnées (titre, auteur, langue) et paramètres Pandoc (epub_version, toc, highlight_style, kindle_email) |
| `manifest.yaml` | Liste ordonnée des fichiers Markdown à compiler (chemins relatifs à la racine du dépôt) |
| `book.md` | Fichier d'introduction — toujours premier dans le manifest |
| `styles/kindle.css` | CSS optimisé e-ink, appliqué à l'EPUB via `--css` |
| `.github/workflows/build-ebook.yml` | CI/CD : build sur `workflow_dispatch` ou tag `kindle-*` |

## Flux de build

1. `build.sh` lit `config.yaml` via un snippet Python inline (regex simple, pas de lib YAML)
2. `manifest.yaml` est parsé en bash — les chemins sont résolus depuis `REPO_ROOT` (parent de `.kindle/`)
3. Pandoc reçoit tous les fichiers dans l'ordre, avec les métadonnées et le CSS
4. Si `cover.png` existe dans `.kindle/`, il est utilisé comme couverture EPUB
5. Si `metadata.xml` existe dans `.kindle/`, il est injecté comme métadonnées EPUB supplémentaires

## Configuration pour un nouveau dépôt

1. Copier `.kindle/` à la racine du dépôt cible
2. `chmod +x .kindle/build.sh`
3. Éditer `config.yaml` : titre, auteur, `kindle_email`
4. Éditer `manifest.yaml` : lister les fichiers dans l'ordre voulu
5. Ajouter `.kindle/output/` au `.gitignore`

## CI/CD GitHub Actions

- **`workflow_dispatch`** : build manuel avec choix du format (epub ou epub+pdf), artefact disponible en téléchargement
- **Tag `kindle-*`** : build automatique + création d'une Release GitHub avec l'EPUB/PDF en assets
- **Envoi Kindle** : décommenté dans le workflow si les secrets `KINDLE_EMAIL`, `GMAIL_USER`, `GMAIL_APP_PASSWORD` sont configurés

## Règles Markdown importantes

Lors de la rédaction ou modification de fichiers Markdown destinés à être convertis via Pandoc : une ligne vide est obligatoire entre un paragraphe et un bloc liste. Sans elle, Pandoc fusionne la liste dans le paragraphe précédent.
