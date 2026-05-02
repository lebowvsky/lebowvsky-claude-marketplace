# Migration Nuxt 3 → 4

Référence rapide pour migrer un projet Nuxt 3 vers Nuxt 4. À utiliser uniquement quand une migration est explicitement demandée — pour le développement courant en Nuxt 4, voir `SKILL.md`.

## Codemod automatique

```bash
npx codemod@latest nuxt/4/migration-recipe
```

Le codemod gère la majorité des transformations mécaniques (déplacement de fichiers, mise à jour de `nuxt.config.ts`, ajustements d'imports). Une revue manuelle reste nécessaire ensuite.

## Checklist manuelle

1. **Créer le dossier `app/`** à la racine du projet.
2. **Déplacer dans `app/`** : `assets/`, `components/`, `composables/`, `layouts/`, `middleware/`, `pages/`, `plugins/`, `utils/`, `app.vue`, `error.vue`, `app.config.ts`.
3. **Garder à la racine** : `nuxt.config.ts`, `server/`, `public/`, `modules/`, `layers/`, `content/`.
4. **Créer `shared/`** si besoin de code isomorphe (types et utils partagés client/serveur).
5. **Remplacer `generate`** par `nitro.prerender` dans `nuxt.config.ts`.
6. **Mettre à jour les configs tierces** (Tailwind, ESLint, etc.) pour qu'elles scannent `app/` au lieu de la racine.

## Changements de comportement à valider

### Alias `~`

L'alias `~` pointe désormais vers `app/` (le nouveau `srcDir`) au lieu de la racine. Tous les imports `~/components`, `~/composables`, `~/utils` continuent de fonctionner, mais un import qui pointait vers un fichier hors de `app/` (rare) doit être ajusté.

### Data fetching

- `data` est `undefined` par défaut (au lieu de `null` en Nuxt 3) quand aucune valeur `default` n'est fournie.
- Même clé `useFetch` / `useAsyncData` = même ref réactive partagée entre composants. Vérifier qu'aucun composant ne dépendait d'instances séparées.
- `getCachedData` reçoit maintenant un troisième argument `ctx` indiquant la cause du refetch.

### Middleware

Les fichiers `index.ts` dans des sous-dossiers de `app/middleware/` sont maintenant scannés automatiquement. Vérifier qu'aucun `index.ts` n'était présent à des fins purement organisationnelles.

### Styles

Seuls les styles des composants Vue sont inlinés en SSR. Les CSS globaux sont désormais servis séparément. Sur des projets sensibles au CLS (Cumulative Layout Shift), ajouter un `<link rel="preload">` peut être nécessaire.

### Configuration

- `generate.routes` → `nitro.prerender.routes`
- `generate.exclude` → `nitro.prerender.ignore`

## Pièges courants

- **Tailwind ne style plus rien** : mettre à jour `content` dans `tailwind.config.ts` pour pointer vers `./app/**/*.{vue,js,ts}` au lieu de `./components/**/*` etc.
- **ESLint ne lint plus les fichiers déplacés** : ajuster les patterns dans `.eslintrc` ou `eslint.config.js`.
- **Tests cassés** : Vitest et Playwright doivent être reconfigurés pour les nouveaux chemins.
- **Imports relatifs cassés** : surtout pour les fichiers qui faisaient `../../../utils/...`. Les remplacer par des imports `~/utils/...` est l'occasion de nettoyer.
- **CI/CD** : si le pipeline référence des chemins de cache (`components/`, `pages/`), les mettre à jour.

## Vérifications post-migration

```bash
# Type-check complet
npx nuxi typecheck

# Build de production
npm run build

# Vérifier qu'aucun import manuel ne reste pour des choses auto-importées
grep -r "from '#imports'" app/
grep -r "import { ref, computed } from 'vue'" app/  # généralement inutile
```
