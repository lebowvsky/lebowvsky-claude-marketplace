# Patterns de secrets à détecter

À scanner dans tout diff avant de commiter. Cette liste n'est pas exhaustive — au moindre doute, signaler à l'utilisateur.

## Clés API courantes

| Service | Pattern (regex approximative) |
|---------|-------------------------------|
| OpenAI | `sk-[A-Za-z0-9]{20,}` |
| Anthropic | `sk-ant-[A-Za-z0-9_-]{20,}` |
| Stripe | `sk_(live|test)_[A-Za-z0-9]{20,}`, `pk_(live|test)_[A-Za-z0-9]{20,}`, `rk_(live|test)_[A-Za-z0-9]{20,}` |
| GitHub | `ghp_[A-Za-z0-9]{36}`, `gho_[A-Za-z0-9]{36}`, `ghu_[A-Za-z0-9]{36}`, `ghs_[A-Za-z0-9]{36}`, `ghr_[A-Za-z0-9]{36}` |
| GitLab | `glpat-[A-Za-z0-9_-]{20}` |
| Slack | `xoxb-`, `xoxp-`, `xoxa-`, `xoxr-` suivis de tokens |
| Google API | `AIza[0-9A-Za-z_-]{35}` |
| AWS Access Key | `AKIA[0-9A-Z]{16}`, `ASIA[0-9A-Z]{16}` |
| AWS Secret | chaîne base64 de 40 chars près d'un `AKIA` ou `aws_secret` |
| SendGrid | `SG\.[A-Za-z0-9_-]{22}\.[A-Za-z0-9_-]{43}` |
| Twilio | `SK[a-f0-9]{32}` |
| Mailgun | `key-[a-f0-9]{32}` |
| Discord bot | `[MN][A-Za-z\d]{23}\.[\w-]{6}\.[\w-]{27}` |
| npm token | `npm_[A-Za-z0-9]{36}` |

## Tokens et JWT

- JWT : trois segments base64url séparés par `.`, le premier commence souvent par `eyJ` (header `{"alg":...}`)
- Bearer tokens : `Authorization: Bearer ...` en dur dans le code
- Session tokens hexadécimaux longs (>32 chars) en valeur de constante

## Mots de passe / credentials en dur

Patterns à chercher (insensible à la casse) :

```
password\s*[:=]\s*["'][^"']{4,}["']
passwd\s*[:=]\s*["'][^"']{4,}["']
secret\s*[:=]\s*["'][^"']{8,}["']
api[_-]?key\s*[:=]\s*["'][^"']{10,}["']
auth[_-]?token\s*[:=]\s*["'][^"']{10,}["']
```

**Faux positifs courants à reconnaître :**
- Valeurs `xxx`, `placeholder`, `your-key-here`, `example`, `change-me`, `<your_key>`
- Variables référencées : `password: process.env.PASSWORD`, `password: config.password`
- Tests : fichiers en `*.test.ts`, `*.spec.ts`, dossiers `__tests__/`, `fixtures/`, `mocks/`
- Documentation : fichiers `.md` qui montrent un exemple

## Connection strings

```
postgres://[^:]+:[^@]+@
postgresql://[^:]+:[^@]+@
mysql://[^:]+:[^@]+@
mongodb(\+srv)?://[^:]+:[^@]+@
redis://[^:]*:[^@]+@
amqp://[^:]+:[^@]+@
```

Présence d'un mot de passe entre `:` et `@` = ALERT.

## Clés privées et certificats

Détection facile par marqueur :

```
-----BEGIN RSA PRIVATE KEY-----
-----BEGIN OPENSSH PRIVATE KEY-----
-----BEGIN DSA PRIVATE KEY-----
-----BEGIN EC PRIVATE KEY-----
-----BEGIN PGP PRIVATE KEY BLOCK-----
-----BEGIN PRIVATE KEY-----
-----BEGIN ENCRYPTED PRIVATE KEY-----
```

## Fichiers entiers à bloquer

Si l'un de ces fichiers est dans le diff (ajouté ou modifié), arrêter et demander confirmation :

- `.env`, `.env.local`, `.env.production`, `.env.*` (sauf `.env.example`, `.env.sample`, `.env.template`)
- `*.pem`, `*.key`, `*.p12`, `*.pfx`, `*.cer`
- `id_rsa`, `id_dsa`, `id_ecdsa`, `id_ed25519` (avec ou sans `.pub` — la version publique est OK mais à signaler)
- `credentials.json`, `service-account*.json`, `gcloud-key*.json`
- `~/.aws/credentials`, `~/.ssh/*` apparus dans le diff
- `*.kdbx` (KeePass), `*.1pif`, `*.opvault`
- `terraform.tfstate*` (peut contenir des secrets en clair)
- `*.sqlite`, `*.db` (potentiellement des données utilisateur)

## Stratégie de scan

Pour scanner efficacement le diff :

```bash
# Récupérer les ajouts uniquement (lignes commençant par + sauf les +++ d'en-tête)
git diff HEAD --no-color | grep -E '^\+[^+]' | grep -iE 'pattern_choisi'
```

Pour vérifier les fichiers ajoutés (pas modifiés) :

```bash
git diff HEAD --name-only --diff-filter=A
```

## Quand un secret est détecté et déjà commité (pas juste stagé)

Ne pas se contenter de l'ajouter à `.gitignore` — il reste dans l'historique. Recommander à l'utilisateur :

1. **Révoquer immédiatement** le secret côté service (rotation de la clé)
2. Retirer le secret du code et ajouter le fichier au `.gitignore`
3. Pour purger l'historique : `git filter-repo` (recommandé) ou BFG Repo-Cleaner
4. Si le commit a été poussé : prévenir l'équipe avant le force-push

Ce skill ne fait PAS la purge automatiquement — c'est une opération destructive qui doit être faite consciemment par l'utilisateur.
