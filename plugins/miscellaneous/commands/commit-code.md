---
allowed-tools: Bash(git add:*), Bash(git status:*), Bash(git commit:*), Bash(git diff:*), Bash(git log:*), Bash(git branch:*)
description: Crée un commit Git en utilisant le skill commit-helper (Conventional Commits + Gitmoji)
argument-hint: [type] [scope] [sujet] [footer]
---

# Contexte

- Statut Git : !`git status`
- Diff complet (stagé et non stagé) : !`git diff HEAD`
- Branche courante : !`git branch --show-current`
- 10 derniers commits : !`git log --oneline -10`

# Tâche

Tu vas créer un (ou plusieurs) commit(s) Git pour les changements ci-dessus.

**Utilise systématiquement le skill `commit-helper`** pour cette tâche. Il contient le workflow complet (détection de secrets, regroupement par intention, choix du gitmoji, format des messages) et les références associées (`references/gitmoji-mapping.md`, `references/secrets-patterns.md`).

## Arguments

L'utilisateur peut passer jusqu'à 4 arguments positionnels pour piloter le format :

- `$1` = type Conventional Commits (`feat`, `fix`, `refactor`, `chore`, `docs`, `style`, `test`, `perf`, `ci`, `build`, `revert`)
- `$2` = scope (ex : `auth`, `api`, `ui`, `deps`)
- `$3` = sujet du commit (description courte à l'impératif)
- `$4` = footer optionnel (ex : `Refs #142`, `Closes #88`, `BREAKING CHANGE: ...`)

Arguments reçus :
- type : `$1`
- scope : `$2`
- sujet : `$3`
- footer : `$4`

## Comment interpréter les arguments

**Si tous les arguments sont fournis** (`$1`, `$2`, `$3` non vides) : l'utilisateur sait ce qu'il veut. Construis le message au format `<gitmoji> $1($2): $3` avec le gitmoji choisi selon `references/gitmoji-mapping.md`. Ajoute `$4` en footer si présent. Vérifie quand même la cohérence avec le diff (si l'utilisateur dit `feat` mais que le diff est manifestement un `fix`, signale-le avant de commiter).

**Si certains arguments manquent** : ne bloque pas. Suis le workflow normal du skill (analyse du diff, proposition de découpage, choix du gitmoji et du type), puis présente la proposition à l'utilisateur pour validation. Les arguments fournis servent de contraintes : si `$1=feat` est passé mais pas le reste, garde `feat` et propose le scope/sujet toi-même.

**Si aucun argument n'est fourni** : workflow complet du skill, regroupement potentiel en plusieurs commits, validation en bloc.

## Garde-fous

- Toujours scanner les secrets AVANT de stager quoi que ce soit, conformément au skill.
- S'aligner sur la convention de commit existante du repo si elle diffère (vérifier `git log`).
- Ne jamais pousser (`git push`) — ce n'est pas dans `allowed-tools` et ce n'est pas l'objectif de cette commande.
