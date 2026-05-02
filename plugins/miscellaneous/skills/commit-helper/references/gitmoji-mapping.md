# Mapping Gitmoji ↔ Conventional Commits

Référence étendue pour choisir le bon gitmoji. Source : [gitmoji.dev](https://gitmoji.dev), adapté à un usage Conventional Commits.

## Principe de choix

1. **Une seule intention par commit** → un seul gitmoji, celui qui reflète l'intention principale.
2. **Préférer le spécifique au générique** : `🐛 fix(security)` est moins informatif que `🔒 fix(security)`. Si un gitmoji plus spécifique colle, l'utiliser.
3. **Le `type` Conventional Commit prime** sur le gitmoji en cas d'ambiguïté — c'est lui qui détermine le `MINOR`/`PATCH` dans semver.

## Table principale

### Fonctionnel

| Gitmoji | Code | Type CC | Usage |
|---------|------|---------|-------|
| ✨ | `:sparkles:` | `feat` | Nouvelle fonctionnalité visible utilisateur |
| 🐛 | `:bug:` | `fix` | Correction de bug |
| 🚑️ | `:ambulance:` | `fix` | Hotfix critique en production |
| 💥 | `:boom:` | `feat!` ou `fix!` | Breaking change (ajouter aussi le `!` au type et le footer `BREAKING CHANGE:`) |
| 🎉 | `:tada:` | `feat` | Commit initial du projet |
| 🩹 | `:adhesive_bandage:` | `fix` | Petite correction non critique |
| 🥅 | `:goal_net:` | `fix` | Capture/gestion d'erreurs |

### Refactor & qualité

| Gitmoji | Code | Type CC | Usage |
|---------|------|---------|-------|
| ♻️ | `:recycle:` | `refactor` | Refactor sans changement de comportement |
| 🎨 | `:art:` | `style` | Améliorer la structure/le format du code (linting, indentation) |
| 🚚 | `:truck:` | `refactor` | Déplacer ou renommer des fichiers/dossiers |
| 🔥 | `:fire:` | `chore` ou `refactor` | Supprimer du code ou des fichiers |
| ⚰️ | `:coffin:` | `refactor` | Supprimer du code mort |
| 🏗️ | `:building_construction:` | `refactor` | Changement architectural majeur |
| 🧹 | `:broom:` | `chore` | Nettoyage / cleanup général |

### Performance

| Gitmoji | Code | Type CC | Usage |
|---------|------|---------|-------|
| ⚡️ | `:zap:` | `perf` | Amélioration de performance |
| 🐌 | `:snail:` | `perf` | (rare) Régression de perf assumée |

### Tests

| Gitmoji | Code | Type CC | Usage |
|---------|------|---------|-------|
| ✅ | `:white_check_mark:` | `test` | Ajouter, mettre à jour ou faire passer des tests |
| 🧪 | `:test_tube:` | `test` | Ajouter un test qui échoue (TDD red phase) |
| 🤡 | `:clown_face:` | `test` | Mocker des choses |
| 📸 | `:camera_flash:` | `test` | Snapshot tests |

### Documentation

| Gitmoji | Code | Type CC | Usage |
|---------|------|---------|-------|
| 📝 | `:memo:` | `docs` | Documentation |
| 💡 | `:bulb:` | `docs` | Commentaires inline dans le code source |
| 📖 | `:book:` | `docs` | README, doc technique |
| 🌐 | `:globe_with_meridians:` | `docs` | Internationalisation / traductions |
| 💬 | `:speech_balloon:` | `docs` | Textes / wording |

### UI / UX

| Gitmoji | Code | Type CC | Usage |
|---------|------|---------|-------|
| 💄 | `:lipstick:` | `style` | Styles UI / CSS |
| 🚸 | `:children_crossing:` | `feat` | Amélioration UX / accessibilité |
| ♿️ | `:wheelchair:` | `feat` | Accessibilité spécifiquement |
| 📱 | `:iphone:` | `feat` | Design responsive |
| 💫 | `:dizzy:` | `feat` | Animations, transitions |
| 🍱 | `:bento:` | `chore` | Assets (images, polices) |

### Dépendances

| Gitmoji | Code | Type CC | Usage |
|---------|------|---------|-------|
| ➕ | `:heavy_plus_sign:` | `chore(deps)` | Ajouter une dépendance |
| ➖ | `:heavy_minus_sign:` | `chore(deps)` | Retirer une dépendance |
| ⬆️ | `:arrow_up:` | `chore(deps)` | Bump une dépendance vers une version supérieure |
| ⬇️ | `:arrow_down:` | `chore(deps)` | Bump une dépendance vers une version inférieure |
| 📌 | `:pushpin:` | `chore(deps)` | Pinner une dépendance à une version spécifique |
| 🔒 | `:lock:` | `chore(deps)` | Bump pour résoudre une faille de sécurité |

### Outillage / config

| Gitmoji | Code | Type CC | Usage |
|---------|------|---------|-------|
| 🔧 | `:wrench:` | `chore` | Fichiers de config |
| 🔨 | `:hammer:` | `chore` | Scripts de dev / build |
| 📦 | `:package:` | `chore` | Build / packaging |
| 🙈 | `:see_no_evil:` | `chore` | `.gitignore` |
| 📄 | `:page_facing_up:` | `chore` | Licence |

### CI/CD & déploiement

| Gitmoji | Code | Type CC | Usage |
|---------|------|---------|-------|
| 👷 | `:construction_worker:` | `ci` | Système de CI |
| 💚 | `:green_heart:` | `ci` | Réparer la CI |
| 🚀 | `:rocket:` | `chore(release)` | Déploiement |
| 🔖 | `:bookmark:` | `chore(release)` | Tag de release / version |
| 🚨 | `:rotating_light:` | `style` | Corriger des warnings de linter/compiler |

### Sécurité

| Gitmoji | Code | Type CC | Usage |
|---------|------|---------|-------|
| 🔒 | `:lock:` | `fix(security)` | Correction de faille |
| 🔐 | `:closed_lock_with_key:` | `chore` | Ajouter ou modifier des secrets/clés (PAS les valeurs en clair !) |
| 🛂 | `:passport_control:` | `feat` | Auth, permissions, rôles |

### Données & migrations

| Gitmoji | Code | Type CC | Usage |
|---------|------|---------|-------|
| 🗃️ | `:card_file_box:` | `feat` ou `chore` | Changements liés à la base de données |
| 🌱 | `:seedling:` | `chore` | Seed data |
| 🚩 | `:triangular_flag_on_post:` | `feat` | Feature flags |

### Work in progress / divers

| Gitmoji | Code | Type CC | Usage |
|---------|------|---------|-------|
| 🚧 | `:construction:` | `wip` | Work in progress (à éviter sur main, OK sur branches) |
| ⏪️ | `:rewind:` | `revert` | Revert d'un commit précédent |
| 🔀 | `:twisted_rightwards_arrows:` | (merge) | Merge branches (rarement utilisé en pratique car Git génère le message) |
| 📈 | `:chart_with_upwards_trend:` | `feat` | Analytics / tracking |
| 🏷️ | `:label:` | `chore` | Types (TypeScript) ou tags |
| 👥 | `:busts_in_silhouette:` | `chore` | Contributeurs / CODEOWNERS |
| 📜 | `:scroll:` | `docs` | Changelog |

## Cas ambigus fréquents

**Ajout de tests pour une nouvelle feature :** mettre les tests dans le commit feature avec ✨, ne PAS faire un commit ✅ séparé. Sauf si les tests sont très volumineux et que la feature est triviale.

**Correction de bug + tests qui auraient dû exister :** un seul commit 🐛 si les tests valident le fix. Sinon 🐛 puis ✅ en commits séparés.

**Refactor qui améliore aussi les perfs :** si le gain de perf est intentionnel et mesurable, c'est ⚡️ `perf`. Si c'est un effet de bord d'un refactor de lisibilité, c'est ♻️ `refactor`.

**Mise à jour de doc liée à une feature :** dans le commit ✨ feature. Doc qui corrige une erreur ou ajoute des explications indépendantes : commit 📝 séparé.

**Suppression d'une feature :** si c'est un breaking change, 💥 `feat!`. Si c'est du nettoyage de code mort jamais sorti, ⚰️ ou 🔥 `refactor`.

**Migration de framework / version majeure :** souvent une combinaison. Privilégier ⬆️ pour le bump puis ♻️ pour les adaptations de code, en commits séparés si possible.

## Règle d'or

Si tu hésites entre deux gitmojis, choisis celui qui aiderait le plus un futur lecteur à comprendre **pourquoi** ce commit existe en regardant juste `git log --oneline`. Le gitmoji est un index visuel — il doit servir la lecture, pas décorer.
