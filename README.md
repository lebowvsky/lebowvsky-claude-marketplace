# Claude Code Marketplace

Marketplace d'agents, commandes et skills pour Claude Code, organisé par plateforme et par usage.

## Qu'est-ce que c'est ?

Ce repository est un **marketplace Claude Code** qui regroupe :
- des **agents** spécialisés par domaine (iOS, frontend, backend, etc.)
- des **commandes** invocables avec `/command-name`
- des **skills** déclenchés automatiquement selon le contexte

L'objectif : disposer d'une boîte à outils homogène et versionnée pour Claude Code, partageable entre projets et équipes.

## Installation

1. Cloner ce repository localement
2. Dans Claude Code, ajouter ce repository comme marketplace :
   ```
   /plugin marketplace add <chemin-local-ou-url>
   ```
3. Installer les plugins voulus via `/plugin install <plugin-name>`

Une fois installés, les agents, commandes et skills sont disponibles directement dans Claude Code.

## Structure du repository

```
.
├── .claude-plugin/
│   └── marketplace.json          # Manifeste du marketplace
└── plugins/
    ├── ios-plugins/              # Développement iOS (Swift, SwiftUI)
    ├── android-plugins/          # Développement Android (à venir)
    ├── web-back-plugins/         # Backend (NestJS, API)
    ├── web-front-plugins/        # Frontend (Vue, Nuxt, React)
    ├── devops-plugins/           # DevOps & conteneurisation
    └── miscellaneous/            # Outils transverses (Git, commits)
```

## Plugins disponibles

### `ios-plugins` — Développement iOS

**Agents :**
- `ios-developer` — Expert iOS, architecture hybride UIKit/SwiftUI, async/await
- `ios-reviewer` — Code review iOS (architecture, performance, sécurité)
- `ios-tester` — Tests Swift Testing (ViewModels, endpoints, mocks)

**Commandes :**
- `/ios-create-feature` — Génère une feature SwiftUI complète (View + ViewModel + Tests)
- `/ios-create-endpoint` — Crée un endpoint moderne avec async/await
- `/ios-review` — Code review automatique structuré par priorité
- `/ios-migrate-to-swiftui` — Assistance migration UIKit → SwiftUI
- `/ios-modernize-networking` — Migre TRON / completion handlers vers async/await
- `/ios-generate-tests` — Génère une suite de tests Swift Testing
- `/ios-run-tests` — Lance les tests avec rapport et suggestions de fix
- `/ios-check-conventions` — Vérifie le respect des conventions du projet
- `/ios-format` — Formatage SwiftFormat
- `/ios-localize` — Détecte les strings hardcodées et propose des localisations
- `/ios-document-feature` — Génère la documentation d'une feature
- `/ios-analyze-performance` — Détecte retain cycles, leaks, threading issues
- `/ios-check-dependencies` — Audit des dépendances Swift Package Manager
- `/ios-changelog` — Génère un changelog (App Store, release notes, sprint)

### `web-front-plugins` — Frontend Web

**Agents :**
- `vue-developer` — Expert Vue 3 / Composition API
- `react-expert-architect` — Architecture et patterns React modernes
- `frontend-developer` — Développement frontend généraliste
- `typescript-pro` — TypeScript avancé (génériques, types stricts)
- `javascript-pro` — JavaScript ES6+, async, Node APIs
- `code-reviewer` — Revue de code qualité, sécurité, maintenabilité
- `js-code-analyzer` — Analyse approfondie de code JS/TS
- `test-runner-fixer` — Lance et corrige les tests automatiquement

**Commandes :**
- `/review`, `/vue-review` — Lance une revue de code
- `/migrate-vue-component` — Migration Options API → Composition API
- `/commit-code` — Crée un commit propre via le skill `commit-helper`
- `/create-command` — Aide à créer une nouvelle commande Claude Code

**Skills :**
- `nuxt4` — Conventions et bonnes pratiques Nuxt 4
- `vue-conventions` — Nommage et structure des fichiers Vue
- `shadcn-vue` — Stack shadcn-vue prête pour la production
- `typescript-excellence` — Typage TypeScript de niveau senior
- `accessibility-auditor` — Audit a11y / WCAG 2.1-2.2
- `performance-auditor` — Audit Core Web Vitals (LCP, INP, CLS)
- `seo-auditor` — Audit SEO technique et on-page
- `uiux-expert` — Design UI/UX, Laws of UX, design systems
- `design-patterns-pro` — Patterns d'architecture logicielle
- `senior-architect-auditor` — Audit projet (config, Docker, CI/CD)
- `claude-code-command-builder` — Création de commandes Claude Code complexes

### `web-back-plugins` — Backend Web

**Agents :**
- `backend-nestjs-expert` — Expert NestJS, TypeORM, patterns backend

### `devops-plugins` — DevOps

**Skills :**
- `docker-containerization` — Conteneurisation Docker (Dockerfile, docker-compose, optimisation d'images)

### `miscellaneous` — Outils transverses

**Commandes :**
- `/commit-code` — Crée un commit Git propre (Conventional Commits + Gitmoji)

**Skills :**
- `commit-helper` — Workflow complet de création de commits avec détection de secrets

### `android-plugins` — Développement Android

À venir.

## Ajouter un nouvel agent

1. Créer un fichier `.md` dans le dossier `agents/` du plugin concerné :
   ```
   plugins/<platform>-plugins/agents/<nom-agent>.md
   ```

2. Structure du fichier :
   ```markdown
   ---
   name: nom-agent
   description: Description courte de l'agent
   model: sonnet
   color: blue
   ---

   # Contenu de l'agent
   ```

3. Champs frontmatter :
   - `name` : identifiant kebab-case (= nom du fichier sans extension)
   - `description` : description affichée dans l'UI
   - `model` : `sonnet`, `opus` ou `haiku`
   - `color` : (optionnel) couleur UI

## Ajouter une nouvelle commande

1. Créer un fichier `.md` dans `plugins/<platform>-plugins/commands/<nom-commande>.md`
2. Frontmatter minimal :
   ```markdown
   ---
   name: nom-commande
   description: Description de l'action
   ---
   ```
3. Recharger Claude Code et invoquer avec `/nom-commande`.

## Ajouter un nouveau skill

1. Créer un dossier `plugins/<platform>-plugins/skills/<nom-skill>/`
2. Y placer un fichier `SKILL.md` avec frontmatter :
   ```markdown
   ---
   name: nom-skill
   description: Description (utilisée pour le déclenchement automatique)
   ---
   ```
3. Optionnel : sous-dossiers `references/`, `scripts/`, `assets/`, `templates/`

## Ajouter une nouvelle plateforme

1. Créer la structure :
   ```bash
   mkdir -p plugins/<platform>-plugins/{agents,commands,skills}
   touch plugins/<platform>-plugins/agents/.gitkeep
   ```

2. Déclarer le plugin dans `.claude-plugin/marketplace.json` :
   ```json
   {
     "name": "<platform>-plugins",
     "source": "./plugins/<platform>-plugins",
     "description": "Outils pour le développement <Platform>",
     "keywords": ["keyword1", "keyword2"],
     "category": "development"
   }
   ```

## Conventions de nommage

- **Fichiers agents** : `<role>-<spécialité>.md` en kebab-case (ex : `ios-developer.md`)
- **Fichiers commandes** : `<platform>-<action>.md` en kebab-case (ex : `ios-create-feature.md`)
- **Dossiers plugins** : `<platform>-plugins/`
- **Frontmatter `name`** : identique au nom du fichier (sans extension)

## Contribution

1. Créer une branche pour les modifications
2. Ajouter / modifier les agents, commandes ou skills
3. Tester dans Claude Code
4. Commit avec un message clair (Conventional Commits + Gitmoji recommandés)
5. Pull request

Le skill `commit-helper` (plugin `miscellaneous`) automatise la création de commits propres.
