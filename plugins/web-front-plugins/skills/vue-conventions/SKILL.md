---
name: vue-conventions
description: Applique les conventions personnelles et les standards officiels du Vue Style Guide pour le nommage et la structure des fichiers Vue. Couvre le préfixe Base (atomes UI), le préfixe The (singletons), et les suffixes Component/Layout/Modal/View/Page/Card/Form/List/Item/Table/Field/Section. Couvre aussi l'ordre des sections SFC et la structure du <script setup>. Déclencher SYSTÉMATIQUEMENT à chaque création d'un nouveau fichier .vue, à chaque renommage, ou quand l'utilisateur demande où placer un composant, comment le nommer, ou comment structurer son SFC. Déclencher aussi quand l'utilisateur dit "crée un composant", "crée une page", "crée une modale", "crée un layout", "crée une carte", "crée un formulaire", même implicitement. Ne couvre PAS le code interne (logique, patterns, types) — pour ça, vue-developer prend le relais. Ne couvre PAS non plus le design ou l'UX — pour ça, c'est uiux-expert. Il est complémentaire et doit pouvoir s'enchaîner avec eux.
---

# Vue Conventions

Skill de conventions de nommage et de structure pour les fichiers `.vue`. Combine les standards officiels du Vue Style Guide (préfixes `Base`/`The`, multi-mots) avec les conventions personnelles du projet (suffixes typés).

## Périmètre

Décide :
- Le **préfixe** éventuel du nom de composant (`Base`, `The`)
- Le **suffixe** du nom de fichier (`Component`, `Layout`, `Modal`, etc.)
- L'**emplacement** dans l'arborescence
- L'**ordre des sections** dans le SFC
- L'**ordre des éléments** dans `<script setup>`
- Le **casing** des fichiers, props, events

Ne décide pas :
- La logique métier ou les patterns de code (→ `vue-developer`)
- Le design, la hiérarchie visuelle, les états UX (→ `uiux-expert`)
- Les styles SCSS et l'architecture CSS (→ `scss-expert`)

S'enchaîner avec ces skills quand pertinent : `vue-conventions` pour le squelette + `vue-developer` pour la logique + `uiux-expert` pour les états + `scss-expert` pour les styles.

## Règles fondamentales (Vue Style Guide)

Ces règles sont des standards de l'écosystème Vue, à respecter sans exception :

1. **PascalCase partout** pour les fichiers `.vue`, l'import et l'usage en template SFC. `UserCardComponent.vue` → `<UserCardComponent />`. Pas de kebab-case dans les SFCs (réservé aux templates DOM legacy).
2. **Multi-mots obligatoire** pour tout composant utilisateur. Évite les conflits avec les éléments HTML existants ou futurs (qui sont toujours en un seul mot).
3. **Mots complets, pas d'abréviations** : `UserProfileSettings.vue`, pas `UProfSet.vue`. L'auto-complétion rend le coût d'écrire long négligeable.
4. **Ordre général → spécifique** dans les noms : `SearchButtonClear.vue` (relatif à `Search`, c'est un `Button`, et c'est celui de `Clear`), pas `ClearSearchButton.vue`. Ça regroupe les composants liés à l'ordre alphabétique.
5. **Props en camelCase** dans le JS (`userName`), kebab-case dans les templates si tu veux (`<UserCard user-name="..." />`). Cohérence avant tout : choisir une seule convention par projet.
6. **Events en kebab-case** avec pattern `verb-noun` : `form-submitted`, `item-selected`, `update:modelValue`.
7. **Booleans avec préfixe** `is`/`has`/`should` : `isLoading`, `hasError`, `shouldRender`.

## Préfixes

### `Base` — composants de base réutilisables (atomes UI)

Composants qui posent les fondations de styling et de comportement de l'app. **Pas de logique métier**, pas d'appel API, pas de state global. Ils contiennent au plus :
- des éléments HTML
- d'autres composants `Base*`
- des composants tiers d'UI

**Quand l'utiliser** : tout composant qui pourrait théoriquement être réutilisé dans n'importe quelle app, sans dépendance au domaine métier.

```
BaseButton.vue
BaseInput.vue
BaseBadge.vue
BaseIcon.vue
BaseSpinner.vue
BaseAvatar.vue
BaseChip.vue
BaseDivider.vue
```

**Avantages** :
- Triés ensemble par ordre alphabétique dans l'IDE
- Reconnaissables d'un coup d'œil dans le template (`<BaseButton>` vs `<UserCard>`)
- Imitent par convention le rôle des design systems (atomes vs molécules)

**Cas particulier shadcn-vue** : si le projet utilise shadcn-vue (cas du backoffice atelier-kaisla), les composants importés depuis `~/components/ui/` gardent leur nom natif (`Button`, `Input`, `Card`). Le préfixe `Base` est réservé aux atomes **personnalisés** par-dessus, qu'on créerait pour ajouter des comportements spécifiques.

### `The` — singletons d'app

Composants qui ne doivent exister **qu'une seule fois par page** (ou une seule instance active) et qui sont spécifiques à l'app (pas réutilisables dans un autre projet).

```
TheHeader.vue
TheSidebar.vue
TheFooter.vue
TheNavigation.vue
TheSearchBar.vue       (la barre de recherche globale en haut)
TheCommandPalette.vue  (Cmd+K menu)
TheToaster.vue         (zone de toasts globale, monté dans le layout)
```

**Règle** : un composant `The*` n'accepte aucune prop. S'il en accepte, c'est qu'il devrait probablement être un composant réutilisable avec un autre nom.

**Anti-pattern à éviter** : ne pas créer un `TheUserCard.vue` parce qu'il n'y a qu'un user dans la page actuelle. La règle est "une seule instance par essence", pas "une seule instance par hasard".

## Suffixes

Douze suffixes au total. Choisir celui qui colle le mieux à la **nature** du composant. Si rien ne colle, c'est probablement un signal de revoir le découpage.

### Composants UI génériques

| Suffixe | Quand l'utiliser | Exemples |
|---------|------------------|----------|
| `Component` | Composant simple réutilisable, sans typologie spécifique | `BadgeComponent.vue`, `TagComponent.vue`, `BreadcrumbComponent.vue` |
| `Section` | Bloc de contenu d'une page (héro, features, témoignages) | `HeroSection.vue`, `FeaturesSection.vue`, `TestimonialsSection.vue` |
| `Card` | Conteneur visuel encapsulé (souvent cliquable, avec ombre/bordure) | `ProductCard.vue`, `UserCard.vue`, `ArticleCard.vue` |

### Listes et données

| Suffixe | Quand l'utiliser | Exemples |
|---------|------------------|----------|
| `List` | Conteneur affichant plusieurs `*Item` enfants | `ProductList.vue`, `UserList.vue`, `NotificationList.vue` |
| `Item` | Élément unitaire d'une `*List` | `ProductItem.vue`, `UserItem.vue`, `NotificationItem.vue` |
| `Table` | Tableau de données structurées avec colonnes | `OrdersTable.vue`, `UsersTable.vue` |

**Règle de couplage `List` ↔ `Item`** : quand un `List` et un `Item` sont étroitement liés, garder le préfixe parent : `ProductList.vue` + `ProductListItem.vue`. Ça respecte l'ordre général → spécifique du Vue Style Guide et regroupe les fichiers à l'alphabétique.

### Formulaires

| Suffixe | Quand l'utiliser | Exemples |
|---------|------------------|----------|
| `Form` | Formulaire complet (plusieurs `*Field`, validation, soumission) | `LoginForm.vue`, `ContactForm.vue`, `ProductCreateForm.vue` |
| `Field` | Champ de formulaire complexe (composant Field réutilisable, pas un input nu) | `EmailField.vue`, `PasswordField.vue`, `DatePickerField.vue` |

**Distinction `BaseInput` vs `*Field`** : 
- `BaseInput.vue` = composant générique low-level (un `<input>` stylé, pas de label, pas de validation, pas de hint)
- `EmailField.vue` = composant high-level qui combine `BaseInput` + label + validation Vuelidate/Zod + message d'erreur. C'est ce qu'on utilise dans un formulaire réel.

### Modales et layouts

| Suffixe | Quand l'utiliser | Exemples |
|---------|------------------|----------|
| `Modal` | Dialog/modale avec overlay, teleport, gestion focus. Inclut drawers et sheets latéraux. | `ConfirmModal.vue`, `UserEditModal.vue`, `FilterDrawerModal.vue` |
| `Layout` | Wrapper avec slots, structure de page partagée | `MainLayout.vue`, `DashboardLayout.vue`, `AuthLayout.vue` |

### Vues et pages

| Suffixe | Quand l'utiliser | Exemples |
|---------|------------------|----------|
| `View` | Vue d'application **non-Nuxt** (Vue + Vue Router classique) | `HomeView.vue`, `SettingsView.vue`, `LoginView.vue` |
| `Page` | Composant de page Nuxt importé dans un fichier de route `app/pages/` | `HomePage.vue`, `ProductDetailPage.vue` |

### Distinction `View` vs `Page`

- `View` : projets Vue 3 + Vue Router classique (ex : backoffice shadcn-vue d'atelier-kaisla). Le composant déclare lui-même sa route.
- `Page` : projets Nuxt 4 (frontend d'atelier-kaisla, boiling-fullstack). Les fichiers de routing dans `app/pages/` gardent leur nom Nuxt natif (`index.vue`, `[id].vue`, `about.vue`). Le suffixe `Page` est réservé aux **composants de section de page** importés dans ces fichiers de route.

Exemple Nuxt 4 :
```
app/pages/
├── index.vue              ← fichier de route, garde son nom Nuxt
├── products/
│   └── [slug].vue         ← fichier de route, garde son nom Nuxt
app/components/
├── pages/
│   ├── HomePage.vue       ← importé dans index.vue
│   └── ProductDetailPage.vue  ← importé dans [slug].vue
```

Cette séparation permet de garder les fichiers de route minces (juste `definePageMeta`, `useFetch`, `useSeoMeta`) et de placer la structure de la page dans un composant testable et réutilisable.

## Cas ambigus et règles de tranchage

| Situation | Suffixe à choisir | Raison |
|-----------|-------------------|--------|
| Card cliquable qui mène vers une page | `Card` | C'est sa nature visuelle qui prime |
| Section d'une page (Hero, Features, Footer) | `Section` | Pas `Component`, plus précis |
| Drawer ou Sheet latéral | `Modal` | Sémantiquement c'est un dialog |
| Notification toast individuelle | `Component` | Pas de typologie dédiée |
| Composant d'auth standalone (LoginForm dans une page d'auth) | `Form` | C'est un formulaire avant d'être une page |
| Tag ou Badge réutilisable dans toute l'app | `BaseTag.vue`, `BaseBadge.vue` | Atomes UI génériques |
| Header de l'app (un seul) | `TheHeader.vue` | Singleton |
| Header d'une `Card` (réutilisable) | `CardHeader.vue` ou inline dans la `Card` | Pas singleton |

## Emplacement dans l'arborescence

### Stack Nuxt 4 (par défaut)

```
app/
├── pages/                     ← routes Nuxt (fichiers natifs)
├── layouts/                   ← *Layout.vue
├── components/
│   ├── base/                  ← Base*.vue (atomes UI personnalisés)
│   ├── the/                   ← The*.vue (singletons d'app)
│   ├── pages/                 ← *Page.vue (sections de pages)
│   ├── modals/                ← *Modal.vue
│   ├── forms/                 ← *Form.vue et *Field.vue
│   └── [feature]/             ← composants groupés par feature métier
│       ├── ProductCard.vue
│       ├── ProductList.vue
│       └── ProductListItem.vue
```

### Stack Vue + Vue Router (backoffice shadcn-vue)

```
src/
├── views/                     ← *View.vue
├── layouts/                   ← *Layout.vue
├── components/
│   ├── base/                  ← Base*.vue personnalisés (au-dessus de shadcn)
│   ├── the/                   ← The*.vue
│   ├── ui/                    ← composants shadcn-vue (auto-générés)
│   ├── modals/                ← *Modal.vue
│   ├── forms/                 ← *Form.vue et *Field.vue
│   └── [feature]/             ← composants groupés par feature
```

**Règles d'arborescence** :
- Un dossier par **feature métier** dès que 3+ composants y sont liés (`auth/`, `products/`, `orders/`).
- Sous le seuil de 3, laisser à la racine de `components/` ou dans le dossier typologique (`base/`, `modals/`, etc.).
- Préférer le découpage par **feature** plutôt que par typologie pure quand c'est métier (un `OrderCard.vue` va dans `components/orders/`, pas dans un `components/cards/`).

## Structure du SFC

Ordre fixe :

```vue
<script setup lang="ts">
// ...
</script>

<template>
  <!-- ... -->
</template>

<style lang="scss" scoped>
/* ... */
</style>
```

`<script>` en premier suit la convention Vue 3 majoritaire (Vue style guide officiel + écosystème Nuxt). Permet de comprendre l'API du composant (props, emits) avant de lire le template qui les consomme.

## Ordre dans `<script setup>`

Neuf blocs, dans cet ordre, séparés par une ligne vide :

```vue
<script setup lang="ts">
// 1. Imports — externes d'abord, internes ensuite, types en dernier
import { ref, computed, onMounted } from 'vue'
import { useRoute } from 'vue-router'
import BaseButton from '~/components/base/BaseButton.vue'
import type { User } from '~/types/user'

// 2. Props (interface + defineProps)
interface Props {
  user: User
  size?: 'sm' | 'md' | 'lg'
}
const props = withDefaults(defineProps<Props>(), {
  size: 'md',
})

// 3. Emits (interface + defineEmits)
interface Emits {
  (e: 'update', value: User): void
  (e: 'cancel'): void
}
const emit = defineEmits<Emits>()

// 4. Composables / stores / route
const route = useRoute()
const userStore = useUserStore()

// 5. State réactif local
const isEditing = ref(false)
const draft = ref<User>({ ...props.user })

// 6. Computed
const displayName = computed(() => `${props.user.firstName} ${props.user.lastName}`)

// 7. Methods
const handleSave = () => {
  emit('update', draft.value)
  isEditing.value = false
}

// 8. Lifecycle (à la fin pour qu'on voie d'abord ce qui existe avant ce qui s'exécute)
onMounted(() => {
  // ...
})

// 9. Watchers (rares — souvent un computed suffit)
// watch(...)
</script>
```

Cet ordre suit le principe "**déclarer avant d'utiliser**" et la lecture top-down : interface publique du composant (props/emits) en haut, internals au milieu, effets de bord en bas.

## Template

Pas d'opinion forte sur l'indentation ou l'ordre des attributs (suivre les règles ESLint/Prettier du repo). Mais quelques points :

- **Un seul élément racine** sauf raison explicite (Vue 3 supporte le multi-root mais ça complique transitions et styling).
- **Préférer les composants nommés aux divs sémantiques** quand pertinent : `<UserCard>` plutôt qu'un `<div class="user-card">` avec 30 lignes inline.
- **`v-for` toujours avec `:key`** stable (id, slug — pas d'index sauf liste statique).
- **`v-if` et `v-for` jamais sur le même élément** (Vue 3 l'interdit). Wrapper avec `<template v-if>` si nécessaire.
- **Composants en PascalCase dans le template SFC** : `<BaseButton />`, pas `<base-button />`.

## Style

```vue
<style lang="scss" scoped>
/* contenu */
</style>
```

- **Toujours `scoped`** par défaut. Si un style doit fuiter, utiliser `:deep()` explicitement.
- **Toujours `lang="scss"`** dans les projets qui ont SCSS configuré.
- Pour les conventions SCSS internes (BEM, tokens, mixins, fluid typography), → `scss-expert`.

## Workflow type

Quand l'utilisateur demande "crée un composant X" :

1. **Identifier la nature** du composant (atome UI ? formulaire ? carte ? modale ? singleton ?).
2. **Choisir préfixe + suffixe** selon les tableaux ci-dessus. Si ambigu, demander à l'utilisateur.
3. **Identifier l'emplacement** selon la stack (Nuxt 4 vs Vue Router) et la feature.
4. **Générer le squelette** avec sections SFC dans l'ordre, blocs `<script setup>` numérotés.
5. **Déléguer** :
   - Logique métier, types, composables → `vue-developer`
   - États UX (loading/empty/error), structure UI, accessibilité → `uiux-expert`
   - Styles SCSS détaillés → `scss-expert`
6. **Confirmer** le nom et l'emplacement avant de créer le fichier si la requête initiale est ambiguë.

## Anti-patterns à signaler

À détecter dans le code existant et signaler à l'utilisateur **sans refactorer automatiquement** :

- Composant **mono-mot** (`Button.vue` au lieu de `BaseButton.vue` ou `SubmitButton.vue`)
- Composant en **kebab-case** ou camelCase (`user-card.vue`, `userCard.vue`)
- **Abréviation cryptique** (`UProf.vue`, `BtnSub.vue`)
- **Ordre spécifique → général** (`ClearSearchButton.vue` au lieu de `SearchButtonClear.vue`)
- `Base*` qui contient de la logique métier ou un appel API
- `The*` qui accepte des props (devrait être un composant réutilisable)
- Composant `*List` avec ses items inline plutôt qu'un `*ListItem` extrait quand le bloc dépasse 30 lignes
- Logique métier dans un fichier de route Nuxt au lieu d'un `*Page.vue` testable
- `<style>` non scopé sans raison explicite
- Multi-root template sans nécessité
- 200+ lignes de template inline qui devraient être extraites en sous-composants
