# allovoisins-cc-tools

Marketplace d'agents Claude Code pour les équipes de développement Allovoisins.

## 📦 Qu'est-ce que c'est ?

Ce repository contient des **agents** et **commandes** spécialisés pour Claude Code, organisés par plateforme de développement :
- **iOS** : Swift, SwiftUI, UIKit
- **Android** : Kotlin, Java
- **Web Backend** : API, serveurs
- **Web Frontend** : JavaScript, TypeScript, React
- **JavaScript** : Vue.js, Jest

Chaque agent apporte une expertise spécifique, et les commandes permettent d'automatiser des tâches courantes.

## 🚀 Utilisation

### Installation

1. Cloner ce repository localement
2. Dans Claude Code, configurer ce repository comme marketplace
3. Accéder aux agents via l'interface Claude Code

### Accès aux agents et commandes

Une fois installé, les agents et commandes sont disponibles directement dans Claude Code :
- **Agents** : Assistants spécialisés par domaine (développement, review, testing)
- **Commandes** : Actions rapides invocables avec `/command-name`

## 📁 Structure du repository

```
allovoisins-cc-tools/
├── .claude-plugin/
│   └── marketplace.json          # Configuration du marketplace
├── plugins/
│   ├── ios-plugins/
│   │   ├── agents/               # Agents iOS (developer, reviewer, tester)
│   │   └── commands/             # Commandes iOS
│   ├── android-plugins/
│   │   └── agents/               # Agents Android
│   ├── web-back-plugins/
│   │   └── agents/               # Agents Backend
│   ├── web-front-plugins/
│   │   └── agents/               # Agents Frontend
│   └── js-plugins/
│       └── agents/               # Agents JavaScript
└── README.md
```

## ⚡ Commandes disponibles

### iOS

Les commandes iOS automatisent des tâches courantes du développement :

#### `/ios-create-feature`
Crée une feature SwiftUI complète avec Views, ViewModels, NavigationManager, Endpoints et Tests.

**Usage :** `/ios-create-feature`

**Génère :**
- Structure de fichiers conforme aux conventions ILokYou-iOS
- NavigationView, MainView, ViewModel, NavigationManager
- Endpoints avec async/await
- Tests Swift Testing

#### `/ios-create-endpoint`
Génère un endpoint NewAPIEndpoint moderne avec async/await.

**Usage :** `/ios-create-endpoint`

**Génère :**
- Enum conforme à NewAPIEndpoint
- HTTP methods, paths, parameters
- Exemples d'utilisation dans ViewModels
- Tests unitaires

#### `/ios-review`
Lance un code review automatique complet.

**Usage :** `/ios-review`

**Analyse :**
- Architecture & patterns (MVVM, navigation, networking)
- Naming conventions
- Threading & concurrency (@MainActor)
- Memory management (retain cycles)
- Performance & security
- SwiftLint compliance

**Output :** Rapport structuré par priorité (Critical → Low)

#### `/ios-migrate-to-swiftui`
Assiste la migration UIKit → SwiftUI.

**Usage :** `/ios-migrate-to-swiftui`

**Process :**
1. Analyse du code UIKit existant
2. Proposition d'architecture SwiftUI
3. Plan de migration étape par étape
4. Génération du code moderne
5. Checklist de validation

#### `/ios-generate-tests`
Génère une suite de tests complète Swift Testing.

**Usage :** `/ios-generate-tests`

**Génère des tests pour :**
- ViewModels (avec @MainActor)
- NavigationManagers
- Endpoints
- Mocks et Given-When-Then structure

#### `/ios-check-conventions`
Vérifie la conformité aux conventions ILokYou-iOS.

**Usage :** `/ios-check-conventions`

**Vérifie :**
- Naming (pas de AV sur SwiftUI, SQ pour design system)
- File organization
- Architecture patterns
- Code style & Design System usage
- Testing conventions

**Output :** Score de conformité + violations détaillées

#### `/ios-modernize-networking`
Migre les appels TRON (legacy) vers NewAPIEndpoint avec async/await.

**Usage :** `/ios-modernize-networking`

**Migre :**
- Appels TRON vers NewAPIEndpoint
- Completion handlers vers async/await
- SwiftyJSON parsing vers Codable
- Closures vers @Published properties

**Output :** Endpoints modernes + ViewModels refactorisés

#### `/ios-run-tests`
Lance les tests avec rapport détaillé et suggestions de fix.

**Usage :** `/ios-run-tests`

**Génère :**
- Rapport détaillé des tests passés/échoués
- Suggestions de fix pour chaque échec
- Performance metrics
- Coverage analysis

#### `/ios-document-feature`
Génère la documentation complète d'une feature.

**Usage :** `/ios-document-feature`

**Génère :**
- Architecture et structure
- User flows avec diagrammes
- API endpoints documentation
- Data models
- Testing guide

#### `/ios-changelog`
Génère un changelog depuis les commits Git.

**Usage :** `/ios-changelog`

**Formats :**
- App Store (orienté utilisateur)
- Release Notes (détaillé)
- Sprint review (interne)

#### `/ios-analyze-performance`
Analyse les issues de performance.

**Usage :** `/ios-analyze-performance`

**Détecte :**
- Retain cycles
- Threading issues
- Memory leaks
- View updates inutiles
- Bottlenecks

**Output :** Rapport avec fixes suggérés

#### `/ios-check-dependencies`
Vérifie les dépendances Swift Package Manager.

**Usage :** `/ios-check-dependencies`

**Analyse :**
- Versions (current vs latest)
- Vulnérabilités de sécurité
- Mises à jour disponibles
- Size impact

#### `/ios-format`
Formate le code avec SwiftFormat.

**Usage :** `/ios-format`

**Formate :**
- Code selon conventions du projet
- Indentation, spacing, organization
- Pre-commit hook disponible

#### `/ios-localize`
Trouve les strings hardcodées et suggère les localisations.

**Usage :** `/ios-localize`

**Identifie :**
- Strings hardcodées (user-facing)
- Clés de localisation suggérées
- Traductions FR/EN
- Coverage par feature

## ➕ Ajouter un nouvel agent

### 1. Créer le fichier agent

Créer un fichier `.md` dans le dossier `agents/` du plugin correspondant :

```
plugins/[platform]-plugins/agents/[nom-agent].md
```

### 2. Structure du fichier

```markdown
---
name: nom-agent
description: Description courte de l'agent
model: sonnet
color: blue
---

# Contenu de l'agent

## Expertise
Description détaillée...

## Exemples
...
```

### 3. Champs obligatoires (frontmatter)

- `name` : Identifiant de l'agent (kebab-case)
- `description` : Description affichée dans l'UI
- `model` : `sonnet`, `opus`, ou `haiku`
- `color` : (optionnel) Couleur UI

### 4. Tester l'agent

Recharger Claude Code pour voir le nouvel agent apparaître dans la liste.

## ➕ Ajouter une nouvelle commande

### 1. Créer le fichier commande

Créer un fichier `.md` dans le dossier `commands/` du plugin correspondant :

```
plugins/[platform]-plugins/commands/[nom-commande].md
```

### 2. Structure du fichier

```markdown
---
name: nom-commande
description: Description de ce que fait la commande
---

# nom-commande

Instructions détaillées pour Claude Code sur comment exécuter cette commande...

## Contexte
...

## Instructions
1. ...
2. ...
```

### 3. Champs obligatoires (frontmatter)

- `name` : Identifiant de la commande (kebab-case)
- `description` : Description de l'action

### 4. Tester la commande

Recharger Claude Code et taper `/nom-commande` pour l'invoquer.

## 📝 Conventions de nommage

### Fichiers agents
- Format : `[role]-[specialite].md`
- Exemples : `ios-developer.md`, `android-reviewer.md`, `web-tester.md`
- Utiliser le **kebab-case**

### Fichiers commandes
- Format : `[platform]-[action].md`
- Exemples : `ios-create-feature.md`, `ios-review.md`, `android-build.md`
- Utiliser le **kebab-case**

### Dossiers plugins
- Format : `[platform]-plugins/`
- Exemples : `ios-plugins/`, `android-plugins/`, `web-back-plugins/`

### Nom d'agent/commande (dans frontmatter)
- Même nom que le fichier (sans extension)
- Exemples :
  - fichier `ios-developer.md` → `name: ios-developer`
  - fichier `ios-create-feature.md` → `name: ios-create-feature`

## 🎯 Types d'agents recommandés

Pour chaque plateforme, voici les types d'agents utiles :

- **developer** : Expert du développement
- **reviewer** : Spécialiste code review
- **tester** : Expert tests et qualité
- **architect** : Architecture et design patterns
- **debugger** : Debugging et troubleshooting
- **optimizer** : Performance et optimisation

## 🔧 Ajouter une nouvelle plateforme

### 1. Créer la structure

```bash
mkdir -p plugins/[platform]-plugins/agents
touch plugins/[platform]-plugins/agents/.gitkeep
```

### 2. Mettre à jour marketplace.json

Ajouter dans le tableau `plugins` :

```json
{
  "name": "[platform]-plugins",
  "source": "./plugins/[platform]-plugins",
  "description": "Outils pour le développement [Platform]",
  "keywords": ["keyword1", "keyword2"],
  "category": "development"
}
```

## 📚 Documentation

Pour plus d'informations sur la structure et l'organisation du repository, consulter [`CLAUDE.md`](./CLAUDE.md).

## 🤝 Contribution

1. Créer une branche pour les modifications
2. Ajouter/modifier les agents
3. Tester dans Claude Code
4. Commit avec un message clair
5. Pull request

### Messages de commit

Exemples :
```
Add android-developer agent
Update ios-reviewer with new patterns
Fix typo in web-tester documentation
```

## 📄 Licence

Usage interne Allovoisins.
