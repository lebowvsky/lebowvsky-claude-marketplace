---
name: nuxt4
description: Expert Nuxt 4 pour tout projet Vue SSR. Utiliser SYSTÉMATIQUEMENT pour créer ou modifier des pages, routes (file-based, dynamiques, groups), composables, middleware, plugins, layouts, ou endpoints Nitro (server/api/, server/routes/). Couvre useFetch, useAsyncData, $fetch, useSeoMeta et Schema.org, useState SSR-safe, useCookie, useRequestHeaders, useRequestEvent, definePageMeta, useRuntimeConfig, le dossier shared/, les auto-imports, Pinia, hydration et lazy hydration, error handling (showError, NuxtErrorBoundary, error.vue), composant NuxtImg et optimisations d'images, et la configuration nuxt.config.ts. Déclencher dès que le contexte est Nuxt 4, Vue SSR, Nitro, edge rendering, ou qu'un dossier app/ est présent. Pour la migration Nuxt 3 vers 4, voir MIGRATION.md à côté de ce fichier.
---

# Nuxt 4 Skill

Référence opérationnelle pour projets Nuxt 4. Les patterns Vue et TypeScript généraux sont gérés par l'agent `vue-developer` ; ce skill cible ce qui est spécifique à Nuxt 4 et à Nitro.

## Prérequis

- Node.js 18.20+ (LTS recommandé)
- Vue 3.4+
- TypeScript 5.x

## Structure projet Nuxt 4

```
├── app/                     # Code client (srcDir)
│   ├── app.vue              # Composant racine
│   ├── app.config.ts        # Config runtime client
│   ├── error.vue            # Page d'erreur globale
│   ├── assets/              # Fichiers buildés (SCSS, images)
│   ├── components/          # Auto-importés
│   ├── composables/         # Auto-importés, préfixe use*
│   ├── layouts/             # Templates de page
│   ├── middleware/          # Route guards
│   ├── pages/               # File-based routing
│   ├── plugins/             # Extensions app
│   └── utils/               # Helpers auto-importés
├── shared/                  # Code partagé client/serveur
│   ├── types/               # Types communs
│   └── utils/               # Helpers isomorphes
├── server/                  # Code serveur (Nitro)
│   ├── api/                 # API routes (préfixe /api)
│   ├── routes/              # Routes serveur libres (sitemap, robots…)
│   ├── middleware/          # Server middleware
│   └── utils/               # Server-only helpers
├── modules/                 # Modules Nuxt custom
├── layers/                  # Layers Nuxt
├── public/                  # Fichiers statiques
├── content/                 # Nuxt Content (si utilisé)
└── nuxt.config.ts           # Configuration
```

### Changement majeur : l'alias `~`

```typescript
// Nuxt 4 : ~ pointe vers app/ (srcDir)
import { User } from '~/types'        // → app/types
import UserCard from '~/components'   // → app/components

// Pour accéder à la racine, utiliser un chemin relatif ou configurer un alias
```

## Conventions de nommage

| Élément | Convention | Auto-import |
|---------|------------|-------------|
| `app/components/UserCard.vue` | PascalCase | `<UserCard />` |
| `app/components/base/Button.vue` | Nested | `<BaseButton />` |
| `app/composables/useAuth.ts` | camelCase + use | `useAuth()` |
| `app/utils/formatDate.ts` | camelCase | `formatDate()` |
| `shared/utils/validate.ts` | camelCase | `validate()` |
| `app/pages/users/[id].vue` | kebab-case | `/users/:id` |
| `server/api/users.get.ts` | kebab + method | `GET /api/users` |

### Nommage des composants (standardisé Nuxt 4)

```
app/components/base/Button.vue  →  <BaseButton />
app/components/ui/Card.vue      →  <UiCard />
```

Le nom du composant = chemin du dossier + nom du fichier (dédupliqué).

## Pages & Routing

```vue
<!-- app/pages/users/[id].vue -->
<script setup lang="ts">
const route = useRoute()
const id = computed(() => route.params.id as string)

// Data fetching
const { data: user, status } = await useFetch(`/api/users/${id.value}`)

// SEO
useSeoMeta({
  title: () => user.value?.name ?? 'User',
  description: () => `Profil de ${user.value?.name}`
})

// Page config
definePageMeta({
  middleware: 'auth',
  layout: 'dashboard',
  // Validation des params avant rendu (renvoie 404 si false)
  validate: (route) => /^\d+$/.test(route.params.id as string),
  keepalive: true
})
</script>
```

### Routes dynamiques

| Fichier | Route | Params |
|---------|-------|--------|
| `app/pages/posts/[id].vue` | `/posts/:id` | `route.params.id` |
| `app/pages/posts/[...slug].vue` | `/posts/*` | `route.params.slug` (array) |
| `app/pages/[[optional]].vue` | `/` ou `/:optional` | optionnel |

### Route groups (Nuxt 4)

```
app/pages/
├── (marketing)/
│   ├── index.vue      → /
│   ├── about.vue      → /about
│   └── contact.vue    → /contact
└── (dashboard)/
    └── admin.vue      → /admin
```

Le groupe est ignoré dans l'URL mais disponible via `route.meta.groups`.

## Data Fetching

### Cache partagé par clé (Nuxt 4)

```typescript
// Même clé = même instance réactive partagée entre composants
const { data: users } = await useFetch('/api/users', { key: 'users' })
const { data: sameUsers } = await useFetch('/api/users', { key: 'users' })
// → users et sameUsers pointent vers la même ref
```

⚠️ **Attention** : deux appels avec la même clé mais des `transform` ou `pick` différents vont se marcher dessus. Si tu as besoin de présentations différentes des mêmes données, utilise des clés distinctes ou dérive avec `computed`.

### useFetch vs useAsyncData

```typescript
// useFetch : appels API simples (clé auto-générée depuis l'URL)
const { data, status, error, refresh } = await useFetch('/api/users')

// useAsyncData : logique custom ou sources multiples
const { data } = await useAsyncData('user-profile', async () => {
  const [user, posts] = await Promise.all([
    $fetch(`/api/users/${id}`),
    $fetch(`/api/users/${id}/posts`)
  ])
  return { user, posts }
})
```

### Options clés

```typescript
const { data } = await useFetch('/api/users', {
  watch: [filters],
  transform: (data) => data.users,
  pick: ['id', 'name'],
  lazy: true,
  server: false,
  immediate: false,
  // Nuxt 4 : data est `undefined` par défaut (vs `null` en Nuxt 3)
  default: () => [],

  // getCachedData reçoit le contexte de l'appel
  getCachedData: (key, nuxt, ctx) => {
    if (ctx.cause === 'refresh') return undefined
    return nuxt.payload.data[key]
  }
})
```

### Propager les en-têtes en SSR

`useRequestHeaders` et `useRequestEvent` sont indispensables dès que ton API a besoin de cookies, locale, ou auth côté SSR.

```typescript
// app/pages/dashboard.vue
const headers = useRequestHeaders(['cookie', 'authorization'])
const { data } = await useFetch('/api/me', { headers })

// Accès complet à l'événement H3 (côté serveur uniquement)
const event = useRequestEvent()
const userAgent = event?.node.req.headers['user-agent']
```

## Dossier shared/

Code partagé entre client et serveur, auto-importé partout.

```typescript
// shared/types/user.ts
export interface User {
  id: string
  email: string
  name: string
}

// shared/utils/validate.ts
export function isValidEmail(email: string): boolean {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)
}

// app/pages/register.vue       → isValidEmail(form.email)
// server/api/users.post.ts     → isValidEmail(body.email)
```

## Server : api/ vs routes/

| Dossier | Préfixe URL | Usage |
|---------|-------------|-------|
| `server/api/` | `/api/*` | Endpoints JSON applicatifs |
| `server/routes/` | aucun | Sitemap, robots.txt, RSS, OG images, webhooks |

```typescript
// server/api/users/[id].get.ts → GET /api/users/:id
export default defineEventHandler(async (event) => {
  const id = getRouterParam(event, 'id')
  if (!id) throw createError({ statusCode: 400, message: 'ID requis' })
  return findUserById(id)
})

// server/routes/sitemap.xml.ts → GET /sitemap.xml
export default defineEventHandler(async (event) => {
  setHeader(event, 'content-type', 'application/xml')
  const urls = await getAllPageUrls()
  return generateSitemap(urls)
})

// server/routes/robots.txt.ts → GET /robots.txt
export default defineEventHandler((event) => {
  setHeader(event, 'content-type', 'text/plain')
  return `User-agent: *\nAllow: /\nSitemap: ${useRuntimeConfig().public.siteUrl}/sitemap.xml`
})
```

### Validation avec Zod

```typescript
// server/api/users.post.ts
import { z } from 'zod'

const schema = z.object({
  email: z.string().email(),
  name: z.string().min(2)
})

export default defineEventHandler(async (event) => {
  const body = await readValidatedBody(event, schema.parse)
  return createUser(body)
})
```

### Server utils (auto-importés)

```typescript
// server/utils/db.ts
export function getDb() {
  return useDatabase()
}
// Utilisable dans tous les endpoints sans import
```

## Middleware

### Route middleware

```typescript
// app/middleware/auth.ts
export default defineNuxtRouteMiddleware((to, from) => {
  const auth = useAuthStore()
  if (!auth.isAuthenticated) {
    return navigateTo('/login', { redirectCode: 401 })
  }
})

// app/middleware/auth.global.ts → appliqué à toutes les routes
```

### Nuxt 4 : scan des index.js dans middleware/

```
app/middleware/
├── auth/
│   └── index.ts    # Maintenant scanné automatiquement
└── guest.ts
```

## SEO et structured data

### useSeoMeta (préféré à useHead pour les meta)

```typescript
// app/pages/articles/[slug].vue
const { data: article } = await useFetch(`/api/articles/${slug}`)

useSeoMeta({
  title: () => article.value?.title,
  description: () => article.value?.excerpt,
  ogTitle: () => article.value?.title,
  ogDescription: () => article.value?.excerpt,
  ogImage: () => article.value?.coverUrl,
  ogType: 'article',
  twitterCard: 'summary_large_image'
})
```

### Schema.org (avec `nuxt-schema-org`)

```typescript
// app/pages/articles/[slug].vue
useSchemaOrg([
  defineArticle({
    '@type': 'BlogPosting',
    headline: () => article.value?.title,
    image: () => article.value?.coverUrl,
    datePublished: () => article.value?.publishedAt,
    author: () => ({ '@type': 'Person', name: article.value?.authorName })
  })
])
```

### Canonical et hreflang

```typescript
useHead({
  link: [
    { rel: 'canonical', href: () => `https://site.com${useRoute().path}` }
  ]
})
```

## Error handling

### error.vue (page d'erreur globale)

```vue
<!-- app/error.vue -->
<script setup lang="ts">
const props = defineProps<{
  error: { statusCode: number; message: string; statusMessage?: string }
}>()

const handleError = () => clearError({ redirect: '/' })
</script>

<template>
  <div>
    <h1>{{ error.statusCode }}</h1>
    <p>{{ error.statusMessage ?? error.message }}</p>
    <button @click="handleError">Retour à l'accueil</button>
  </div>
</template>
```

### Déclencher une erreur depuis une page

```typescript
// 404 si la ressource n'existe pas
const { data: article } = await useFetch(`/api/articles/${slug}`)
if (!article.value) {
  throw createError({
    statusCode: 404,
    statusMessage: 'Article introuvable',
    fatal: true   // déclenche error.vue
  })
}

// Ou programmatiquement
showError({ statusCode: 500, message: 'Oups' })
```

### Erreur locale avec NuxtErrorBoundary

Utile pour isoler une zone (widget, section) sans crasher la page entière.

```vue
<NuxtErrorBoundary @error="logError">
  <ArticleComments :article-id="article.id" />

  <template #error="{ error, clearError }">
    <p>Impossible de charger les commentaires.</p>
    <button @click="clearError">Réessayer</button>
  </template>
</NuxtErrorBoundary>
```

## Images : @nuxt/image

`<NuxtImg>` et `<NuxtPicture>` génèrent les bonnes balises avec `srcset`, lazy loading, et conversion de format à la volée.

```vue
<!-- Image responsive avec WebP/AVIF auto -->
<NuxtImg
  src="/products/cover.jpg"
  alt="Produit"
  width="800"
  height="600"
  format="webp"
  loading="lazy"
  :densities="[1, 2]"
  sizes="sm:100vw md:50vw lg:800px"
/>

<!-- Avec fallback multi-format -->
<NuxtPicture
  src="/hero.jpg"
  :img-attrs="{ alt: 'Hero', class: 'hero' }"
  format="avif,webp"
  sizes="100vw"
/>
```

### Configuration

```typescript
// nuxt.config.ts
export default defineNuxtConfig({
  modules: ['@nuxt/image'],
  image: {
    quality: 80,
    format: ['webp', 'avif'],
    screens: { sm: 640, md: 768, lg: 1024, xl: 1280 },
    domains: ['cdn.atelierkaisla.com']  // domaines distants autorisés
  }
})
```

### Bonnes pratiques sustainable web

- Toujours préciser `width` / `height` (évite layout shift et requêtes inutiles)
- `loading="lazy"` sauf pour le LCP (above-the-fold)
- `format="webp"` ou `format="avif"` réduit le poids de 30 à 60 %
- Limiter `densities` à `[1, 2]` (3x est rarement perceptible)

## Configuration Nuxt 4

```typescript
// nuxt.config.ts
export default defineNuxtConfig({
  devtools: { enabled: true },

  modules: ['@pinia/nuxt', '@nuxt/image'],

  runtimeConfig: {
    apiSecret: process.env.API_SECRET,
    public: {
      apiBase: process.env.API_BASE,
      siteUrl: process.env.SITE_URL
    }
  },

  // Nuxt 4 : `generate` supprimé, utiliser nitro.prerender
  nitro: {
    prerender: {
      routes: ['/sitemap.xml', '/robots.txt'],
      ignore: ['/admin', '/private']
    }
  },

  typescript: {
    strict: true
  }

  // Note styles : Nuxt 4 n'inline que les styles des composants Vue.
  // Les CSS globaux ne sont plus inlinés par défaut.
})
```

## Plugins

```typescript
// app/plugins/api.ts
export default defineNuxtPlugin({
  name: 'api-plugin',
  setup(nuxtApp) {
    const api = $fetch.create({
      baseURL: '/api',
      onRequest({ options }) {
        const auth = useAuthStore()
        if (auth.token) {
          options.headers.set('Authorization', `Bearer ${auth.token}`)
        }
      }
    })

    return { provide: { api } }
  }
})

// Utilisation
const { $api } = useNuxtApp()
```

## State Management

### useState (SSR-safe, partagé par clé)

```typescript
const counter = useState('counter', () => 0)
```

### useCookie (persistance traversant SSR)

```typescript
const token = useCookie('token', {
  maxAge: 60 * 60 * 24 * 7,
  secure: true,
  sameSite: 'lax'
})
```

### Pinia

```typescript
// app/stores/auth.ts
export const useAuthStore = defineStore('auth', () => {
  const user = ref<User | null>(null)
  const token = useCookie('token')

  const isAuthenticated = computed(() => !!token.value)

  async function login(credentials: Credentials) {
    const res = await $fetch('/api/auth/login', {
      method: 'POST',
      body: credentials
    })
    user.value = res.user
    token.value = res.token
  }

  return { user, isAuthenticated, login }
})
```

## Hydration & SSR

```vue
<!-- Client-only avec fallback -->
<ClientOnly>
  <HeavyChart />
  <template #fallback>
    <Skeleton />
  </template>
</ClientOnly>
```

### Lazy hydration

```vue
<!-- Hydrate quand visible dans le viewport -->
<LazyHeavyComponent hydrate-on-visible />

<!-- Hydrate quand le navigateur est inactif -->
<LazyChart hydrate-on-idle />

<!-- Hydrate au survol/clic -->
<LazyModal hydrate-on-interaction />

<!-- Ne jamais hydrater (statique, gain max de JS) -->
<LazyStaticContent hydrate-never />
```

## Anti-patterns

| ❌ Éviter | ✅ Préférer | Raison |
|-----------|-------------|--------|
| Code client à la racine | Tout dans `app/` | Convention Nuxt 4 |
| `axios` / `fetch` brut | `$fetch` / `useFetch` | SSR-aware, gestion d'erreurs unifiée |
| `onMounted` pour data | `useFetch` / `useAsyncData` | SSR + cache automatique |
| `localStorage` direct | `useCookie` (persistance SSR) ou `useState` (état partagé) | Hydration safe |
| Import manuel auto-imports | Laisser Nuxt gérer | DX + tree-shaking |
| `process.env` côté client | `useRuntimeConfig()` | Sécurité + DX |
| `generate` config | `nitro.prerender` | Nuxt 4 |
| Types dupliqués client/serveur | `shared/types/` | Source unique |
| `useHead({ meta: […] })` | `useSeoMeta({…})` | Type-safe, plus concis |
| `<img src="…">` brut | `<NuxtImg>` | Optimisation, formats modernes, lazy |

## Performance Nuxt 4

- Build 20–30 % plus rapide (optimisations Vite)
- Edge rendering first-class (Cloudflare Workers, Vercel Edge)
- File watching optimisé (Chokidar) grâce à la structure `app/`
- Styles Vue inlinés uniquement (CSS global servi séparément)
- Lazy hydration pour réduire le JS hydraté côté client
