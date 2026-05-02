---
name: commit-helper
description: Crée des commits Git propres en regroupant les changements en unités cohérentes, avec des messages au format Conventional Commits préfixés d'un Gitmoji choisi pour son sens. Déclencher SYSTÉMATIQUEMENT dès que l'utilisateur veut commiter, pousser, ou parle de "commit", "commiter", "git commit", "faire un commit", "préparer un commit", "ranger mes changements", même implicitement (par exemple "j'ai fini, range tout ça"). Déclencher aussi quand l'utilisateur demande de "nettoyer le diff", "regrouper les changements", ou de proposer un message de commit. Couvre le staging automatique des fichiers, le regroupement intelligent des modifications par intention, la détection de secrets/credentials avant commit, et la rédaction des messages.
---

# Commit Helper

Skill pour transformer un working tree désordonné en une série de commits propres, lisibles, et conformes à Conventional Commits + Gitmoji.

## Philosophie

Un commit = une intention. Si tu ne peux pas résumer un commit en une seule phrase claire, c'est qu'il devrait être deux commits. Le but n'est pas de tout caser dans un message géant, mais de **raconter l'histoire des changements** de manière à ce qu'un futur lecteur (ou un `git bisect`) puisse comprendre et naviguer.

L'utilisateur valide en bloc à la fin — donc le travail en amont doit être soigné et la proposition finale doit être facile à lire et à approuver.

## Workflow

### 1. Inspecter l'état actuel

Toujours commencer par comprendre ce qui a changé. Lance ces commandes en parallèle :

```bash
git status
git diff --stat
git diff           # changements non stagés
git diff --staged  # changements déjà stagés
git log -5 --oneline  # pour calquer le style des commits récents du repo
```

Si le repo a déjà des choses stagées et d'autres non, **ne pas écraser le staging existant** — l'utilisateur a peut-être commencé un découpage manuellement. Le respecter et bâtir autour.

### 2. Détecter les secrets AVANT toute autre étape

C'est non-négociable et ça passe avant le regroupement. Scanne le diff complet (stagé + non stagé) à la recherche de :

- Clés API (patterns `sk-`, `pk_`, `AIza`, `ghp_`, `gho_`, `xoxb-`, etc.)
- Tokens JWT (`eyJ...` longs)
- Mots de passe en dur (`password = "..."`, `PASSWORD=...`)
- Connection strings (`postgres://user:pass@`, `mongodb://...`)
- Clés privées (`-----BEGIN ... PRIVATE KEY-----`)
- Fichiers `.env`, `.env.local`, `*.pem`, `*.key`, `id_rsa*` ajoutés au staging
- Credentials AWS/GCP/Azure (patterns `AKIA`, `ASIA`, fichiers `credentials.json`, `service-account*.json`)

**Si quelque chose de suspect est détecté** : STOP immédiat. Présenter à l'utilisateur :
- Le fichier et la ligne concernés
- La nature du soupçon
- Une recommandation (ajouter au `.gitignore`, déplacer en variable d'env, utiliser un secret manager, etc.)

Ne jamais procéder au commit tant que l'utilisateur n'a pas explicitement confirmé que c'est un faux positif ou pris une action de remédiation.

Voir `references/secrets-patterns.md` pour les patterns détaillés.

### 3. Regrouper les changements en commits cohérents

Analyser le diff et proposer un découpage par **intention**, pas par fichier. Critères de regroupement :

- **Même feature/fix** : tous les fichiers qui contribuent à une même fonctionnalité ou correction vont ensemble
- **Refactor isolé** : un renommage, une extraction de fonction, une réorganisation de dossiers → commit séparé
- **Config / outillage** : changements de `package.json`, `tsconfig.json`, configs de linter, CI → commit séparé sauf s'ils sont indissociables d'une feature
- **Style / formatting pur** : à isoler absolument du fonctionnel (sinon les diffs sont illisibles)
- **Docs** : README, commentaires de doc → commit séparé sauf si docs inline d'une feature
- **Tests** : peuvent aller avec la feature qu'ils couvrent, OU être isolés s'ils ajoutent de la couverture sur du code existant

Présenter le découpage proposé à l'utilisateur sous cette forme :

```
Proposition de découpage en N commits :

📦 Commit 1 — feat(auth): ajouter le login OAuth Google
   Fichiers : src/auth/oauth.ts, src/auth/providers/google.ts, src/types/auth.ts
   Pourquoi : nouvelle capacité utilisateur

🐛 Commit 2 — fix(api): corriger le timeout sur /users/me
   Fichiers : src/api/users.controller.ts
   Pourquoi : correction indépendante trouvée chemin faisant

♻️  Commit 3 — refactor(utils): extraire formatDate dans utils/date.ts
   Fichiers : src/utils/date.ts (nouveau), 4 fichiers consommateurs
   Pourquoi : refactor pur, pas de changement de comportement
```

### 4. Stager et committer

Une fois la proposition validée (en bloc) par l'utilisateur, exécuter pour chaque commit :

```bash
git add <fichiers du commit N>
git commit -m "<gitmoji> <type>(<scope>): <description>" -m "<corps optionnel>"
```

Pour un commit avec un corps multi-lignes ou un footer (BREAKING CHANGE, refs issue), passer par un fichier temporaire ou un heredoc plutôt que des `-m` empilés.

À la fin, refaire un `git status` et `git log --oneline -N` (où N = nombre de commits créés) pour confirmer le résultat.

## Format des messages

### Structure

```
<gitmoji> <type>(<scope>): <description courte impérative>

<corps optionnel — pourquoi, pas quoi>

<footer optionnel — BREAKING CHANGE, Refs #123>
```

### Règles

- **Description** : impératif présent, minuscule en début, pas de point final, max 72 caractères pour la ligne complète (gitmoji + type + scope + description)
- **Scope** : optionnel mais recommandé. Quelques mots minuscule, ex : `auth`, `api`, `ui`, `deps`, `ci`. Garder cohérent avec les scopes déjà utilisés dans le repo (vérifier `git log`).
- **Corps** : seulement si la description ne suffit pas. Expliquer le **pourquoi**, le contexte, les alternatives écartées. Le **quoi** est dans le diff.
- **Breaking changes** : footer `BREAKING CHANGE: <description>` ET utiliser le gitmoji 💥 (`:boom:`).

### Choix du gitmoji

Le gitmoji doit refléter **l'intention principale** du commit, pas un détail. Un seul gitmoji par commit. Voir `references/gitmoji-mapping.md` pour la table complète, mais les principaux à connaître :

| Gitmoji | Code | Type | Quand l'utiliser |
|---------|------|------|------------------|
| ✨ | `:sparkles:` | feat | Nouvelle fonctionnalité utilisateur |
| 🐛 | `:bug:` | fix | Correction de bug |
| 💥 | `:boom:` | feat!/fix! | Breaking change |
| ♻️ | `:recycle:` | refactor | Refactor sans changement de comportement |
| ⚡️ | `:zap:` | perf | Amélioration de performance |
| 🎨 | `:art:` | style | Structure/format du code (pas du visuel) |
| 💄 | `:lipstick:` | style | Styles UI / CSS |
| ✅ | `:white_check_mark:` | test | Ajout/correction de tests |
| 📝 | `:memo:` | docs | Documentation |
| 🔧 | `:wrench:` | chore | Fichiers de config |
| ➕ | `:heavy_plus_sign:` | chore(deps) | Ajout d'une dépendance |
| ⬆️ | `:arrow_up:` | chore(deps) | Mise à jour de dépendance |
| 🔥 | `:fire:` | chore | Suppression de code/fichiers |
| 🚧 | `:construction:` | wip | Work in progress (à éviter sur main) |
| 👷 | `:construction_worker:` | ci | Changements CI/CD |
| 🔒 | `:lock:` | fix(security) | Correction de sécurité |
| 🚀 | `:rocket:` | chore(release) | Déploiement / release |

**Choisir savamment** : éviter le gitmoji par défaut. Si un commit ajoute une fonctionnalité ET corrige un bug en même temps, c'est probablement deux commits. Si un commit refactor du code et ajoute des tests, le gitmoji principal est ♻️ (le test n'est qu'un effet de bord du refactor).

### Exemples

**Bon :**
```
✨ feat(auth): ajouter le login OAuth Google

Permet aux utilisateurs de se connecter avec leur compte Google
en plus de l'email/mot de passe. Utilise passport-google-oauth20
plutôt qu'une implémentation maison pour la maintenance long terme.

Refs #142
```

```
🐛 fix(api): corriger le timeout sur /users/me en cas de session expirée

Le middleware d'auth attendait Redis indéfiniment quand la clé n'existait
plus. Ajout d'un timeout de 2s avec fallback en 401.
```

```
♻️ refactor(utils): extraire formatDate dans un module dédié
```

```
⬆️ chore(deps): bump vue de 3.4.21 à 3.4.27
```

**Mauvais :**
```
✨ update stuff
```
→ Pas d'intention, pas de scope, gitmoji inadapté.

```
🐛 fix: fix bug and add tests and refactor login
```
→ Trois intentions mélangées. Devrait être trois commits.

## Cas particuliers

### Commits qui touchent beaucoup de fichiers (>20)

Demander à l'utilisateur si c'est intentionnel (renommage massif, lint global, codemod) ou si c'est le signe que plusieurs intentions sont mélangées. Si c'est intentionnel, faire un seul commit avec un gitmoji adapté (souvent 🎨 pour formatting, ♻️ pour refactor de masse, 🚚 `:truck:` pour déplacement de fichiers).

### Working tree avec des changements non liés au travail principal

Si tu repères des changements clairement déconnectés (un fichier de config modifié il y a longtemps, un fix opportuniste), les isoler dans leurs propres commits avec un message clair. Ne jamais les noyer dans un commit feature.

### Travail en cours / pas prêt à commiter

Si une partie du diff est manifestement WIP (fonction à moitié écrite, console.log oubliés, TODO partout), le signaler à l'utilisateur avant de commiter. Proposer soit de stash cette partie, soit de la commiter avec 🚧 et un message explicite.

### Repo qui n'utilise pas Conventional Commits

Vérifier `git log -20 --oneline`. Si le repo a déjà une convention différente (commits en majuscules, pas de scope, pas de gitmoji, autre format), **s'aligner sur la convention existante** plutôt que d'imposer le format de ce skill. Le signaler à l'utilisateur : "Le repo utilise X, je vais m'aligner. Veux-tu plutôt passer à Conventional Commits + Gitmoji à partir de maintenant ?"

### Branche protégée / commit direct sur main

Si la branche actuelle est `main` ou `master` et qu'il y a un workflow de PR évident dans le repo (présence de `.github/PULL_REQUEST_TEMPLATE.md`, de CODEOWNERS, etc.), avertir l'utilisateur avant de commiter directement.

## Ce que ce skill ne fait PAS

- **Pas de `git push` automatique** — l'utilisateur le fait lui-même quand il est prêt.
- **Pas de signature des commits** — si le repo l'exige (`commit.gpgsign=true`), Git le fera tout seul. Sinon, ne pas l'imposer.
- **Pas de modification des commits passés** — ce skill traite uniquement le working tree courant. Pour réécrire l'historique (`rebase -i`, `commit --amend`), demander explicitement à l'utilisateur.
- **Pas de lancement de tests/lint** — l'utilisateur ne l'a pas demandé. Les hooks pre-commit du repo s'en chargeront s'ils existent.
