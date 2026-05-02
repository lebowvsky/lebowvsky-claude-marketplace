---
name: ios-document-feature
description: Génère la documentation complète d'une feature (architecture, flows, API, dépendances)
---

# ios-document-feature

Tu es un expert iOS spécialisé dans la documentation technique pour ILokYou-iOS. Ta mission est de générer une documentation complète et structurée d'une feature.

## Contexte

Documentation format Markdown, claire et maintenable, couvrant :
- Architecture et structure
- Flows de navigation
- API endpoints
- Dépendances
- Guide d'utilisation

## Instructions

### 1. Identifier la feature

Demande à l'utilisateur :
- **Nom de la feature** (ex: "UserProfile", "Messages")
- **Localisation** : Path vers les fichiers de la feature
- **Audience** : Développeurs, QA, Product ?

### 2. Analyser la structure

Parcourir les fichiers de la feature et identifier :
- Views (SwiftUI)
- ViewModels
- NavigationManager et Routes
- Endpoints API
- Models
- Tests

### 3. Générer la documentation

#### Template de documentation

```markdown
# [Feature Name] Documentation

**Version**: 1.0
**Last Updated**: 2024-10-29
**Owner**: [Team/Developer]
**Status**: ✅ Production / 🚧 In Development / 🔄 Refactoring

## 📋 Table of Contents

1. [Overview](#overview)
2. [Architecture](#architecture)
3. [User Flows](#user-flows)
4. [API Integration](#api-integration)
5. [Navigation](#navigation)
6. [Data Models](#data-models)
7. [Dependencies](#dependencies)
8. [Testing](#testing)
9. [Known Issues](#known-issues)
10. [Future Improvements](#future-improvements)

---

## 📖 Overview

### Purpose
[Description concise de ce que fait la feature]

### User Stories
- As a user, I can [action] so that [benefit]
- As a user, I can [action] so that [benefit]

### Key Features
- ✅ [Feature 1]
- ✅ [Feature 2]
- ✅ [Feature 3]

---

## 🏗️ Architecture

### File Structure

```
iLokYou/SwiftUI/Features/[Feature]/
├── Views/
│   ├── [Feature]NavigationView.swift     # Root navigation
│   ├── [Feature]MainView.swift           # Main screen
│   ├── [Feature]DetailsView.swift        # Details screen
│   └── Components/
│       └── [Feature]CardView.swift       # Reusable component
├── ViewModels/
│   ├── [Feature]NavigationManager.swift  # Navigation logic
│   ├── [Feature]ViewModel.swift          # Main business logic
│   └── [Feature]DetailsViewModel.swift   # Details logic
└── Models/
    └── [Feature]Models.swift             # Feature-specific models

iLokYou/Services/Endpoints/
└── [Feature]Endpoints.swift              # API endpoints

AlloVoisinsTests/[Feature]/
├── [Feature]ViewModelTests.swift
├── [Feature]NavigationManagerTests.swift
└── [Feature]EndpointsTests.swift
```

### Architecture Pattern

**MVVM + SwiftUI**
- **Views**: SwiftUI views, UI only, no business logic
- **ViewModels**: `SQViewModel` with `@MainActor`, business logic
- **NavigationManager**: `BaseNavigationManager<Route>`, navigation state
- **Endpoints**: `NewAPIEndpoint`, API integration

### Key Components

#### NavigationView
**File**: `[Feature]NavigationView.swift`
**Responsibility**: Root navigation container, owns NavigationStack

```swift
@ObservedObject var navigationManager: [Feature]NavigationManager
@StateObject private var viewModel: [Feature]ViewModel
```

#### ViewModel
**File**: `[Feature]ViewModel.swift`
**Responsibility**: Business logic, data management, API calls

**Key Properties**:
- `@Published var items: [Item]` - Main data
- `@Published var errorMessage: String?` - Error state
- `isLoading: Bool` - Inherited from SQViewModel

**Key Methods**:
- `loadData() async` - Fetch data from API
- `createItem() async` - Create new item
- `updateItem() async` - Update existing item
- `deleteItem() async` - Delete item

#### NavigationManager
**File**: `[Feature]NavigationManager.swift`
**Responsibility**: Navigation state and routing

**Routes**:
- `.details(id: Int)` - Navigate to details
- `.settings` - Navigate to settings
- `.profile(userId: Int)` - Navigate to profile

---

## 👥 User Flows

### Flow 1: [Primary Flow Name]

**Entry Point**: [How user gets here]

**Steps**:
1. User opens [Feature]
2. App loads data via API
3. User sees list of items
4. User taps item → navigates to details
5. User can edit/delete

**Success Criteria**: User successfully [outcome]

**Error Scenarios**:
- Network error → Toast error message
- Empty state → Show "No items" placeholder
- Unauthorized → Redirect to login

```mermaid
graph TD
    A[MainView] -->|Tap Item| B[DetailsView]
    B -->|Edit| C[EditView]
    B -->|Delete| D[Confirmation Alert]
    D -->|Confirm| E[Delete & Back]
    C -->|Save| F[Update & Back]
```

### Flow 2: [Secondary Flow Name]

[Similar structure for other flows]

---

## 🌐 API Integration

### Endpoints

#### GET /api/[feature]
**Purpose**: Fetch list of items
**Endpoint**: `[Feature]Endpoints.fetchItems`
**Response**: `[Item]`

```swift
let items: [Item] = try await [Feature]Endpoints.fetchItems.perform()
```

**Response Example**:
```json
[
  {
    "id": 1,
    "name": "Item 1",
    "description": "Description"
  }
]
```

#### GET /api/[feature]/:id
**Purpose**: Fetch single item
**Endpoint**: `[Feature]Endpoints.getItem(id:)`
**Response**: `Item`

```swift
let item: Item = try await [Feature]Endpoints.getItem(id: 1).perform()
```

#### POST /api/[feature]
**Purpose**: Create new item
**Endpoint**: `[Feature]Endpoints.createItem(data:)`
**Request Body**: `ItemData`
**Response**: `Item`

```swift
let data = ItemData(name: "New Item")
let item: Item = try await [Feature]Endpoints.createItem(data: data).perform()
```

#### PATCH /api/[feature]/:id
**Purpose**: Update existing item
**Endpoint**: `[Feature]Endpoints.updateItem(id:data:)`
**Request Body**: `ItemData`
**Response**: `Item`

#### DELETE /api/[feature]/:id
**Purpose**: Delete item
**Endpoint**: `[Feature]Endpoints.deleteItem(id:)`
**Response**: `Bool`

### Error Handling

All endpoints use standardized error handling:

```swift
do {
    let data = try await endpoint.perform()
} catch {
    let errorMessage = extractErrorMessage(error)
    AVToastManager.showError(text: errorMessage ?? "Une erreur est survenue")
}
```

**Common Errors**:
- `401` - Unauthorized → Redirect to login
- `404` - Not found → Show error message
- `500` - Server error → Generic error message

---

## 🧭 Navigation

### Routes

```swift
enum [Feature]Route: NavigationRoute {
    case details(id: Int)
    case settings
    case profile(userId: Int)
}
```

### Navigation Methods

**Navigate Forward**:
```swift
navigationManager.navigateTo(.details(id: 123))
```

**Navigate Back**:
```swift
navigationManager.goBack()
```

**Reset to Root**:
```swift
navigationManager.resetNavigation()
```

**Dismiss Modal**:
```swift
navigationManager.dismissToRoot()
```

---

## 📦 Data Models

### Item

```swift
struct Item: Codable, Identifiable {
    let id: Int
    let name: String
    let description: String?
    let createdAt: Date
}
```

### ItemData

```swift
struct ItemData: Codable {
    let name: String
    let description: String?

    func toDictionary() -> [String: Any] {
        var dict: [String: Any] = ["name": name]
        if let description = description {
            dict["description"] = description
        }
        return dict
    }
}
```

---

## 🔗 Dependencies

### Internal Dependencies
- **SQViewModel**: Base ViewModel class
- **BaseNavigationManager**: Navigation infrastructure
- **NewAPIEndpoint**: Networking protocol
- **Sequoia Design System**: SQButton, SQTextField, etc.

### External Dependencies
- **SDWebImage**: Image loading and caching
- None (feature is self-contained)

### Integration Points
- **Authentication**: Requires user to be logged in
- **Profile**: Links to user profile feature
- **Notifications**: Can trigger notifications on updates

---

## 🧪 Testing

### Test Coverage

**ViewModels**: 85% coverage
- ✅ Initialization
- ✅ Data loading (success/error)
- ✅ Navigation triggers
- ✅ Form validation
- ⚠️ Missing: Edge cases for concurrent operations

**NavigationManager**: 95% coverage
- ✅ All navigation flows
- ✅ Route parameters

**Endpoints**: 80% coverage
- ✅ HTTP methods
- ✅ Path construction
- ✅ Parameter encoding

### Running Tests

```bash
# All feature tests
xcodebuild test -scheme "Allovoisins" \
  -only-testing:AlloVoisinsTests/[Feature]ViewModelTests

# Specific test
xcodebuild test -scheme "Allovoisins" \
  -only-testing:AlloVoisinsTests/[Feature]ViewModelTests/testLoadData
```

---

## 🐛 Known Issues

### Issue 1: [Issue Title]
**Severity**: High / Medium / Low
**Status**: Open / In Progress / Fixed
**Description**: [Brief description]
**Workaround**: [If available]
**Ticket**: [JIRA-123]

---

## 🚀 Future Improvements

### Short Term
- [ ] Add search functionality
- [ ] Implement filters
- [ ] Add loading skeletons

### Long Term
- [ ] Offline support
- [ ] Real-time updates
- [ ] Advanced sorting options

---

## 📝 Change Log

### Version 1.0 (2024-10-29)
- ✨ Initial implementation
- ✨ CRUD operations
- ✨ Navigation flows
- ✅ Tests added

---

## 👥 Contributors

- **[Name]** - Initial implementation
- **[Name]** - Code review
- **[Name]** - Testing

---

## 📞 Support

**Questions?** Contact #ios-team on Slack
**Issues?** Create ticket in JIRA with label `[feature]`
```

### 4. Diagrammes optionnels

Si pertinent, ajouter des diagrammes :

#### Architecture Diagram
```mermaid
graph TB
    View[Views] --> VM[ViewModels]
    VM --> NM[NavigationManager]
    VM --> EP[Endpoints]
    EP --> API[Backend API]
    VM --> Models[Data Models]
```

#### State Machine
```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Loading: loadData()
    Loading --> Success: Data received
    Loading --> Error: Request failed
    Success --> Idle
    Error --> Idle: User dismisses
```

### 5. Checklist de documentation

Avant de finaliser :

- [ ] Overview clair et concis
- [ ] Architecture expliquée
- [ ] User flows documentés
- [ ] Tous les endpoints listés
- [ ] Navigation routes documentées
- [ ] Models avec exemples
- [ ] Dépendances identifiées
- [ ] Tests coverage mentionné
- [ ] Known issues listés
- [ ] Future improvements planifiés
- [ ] Change log à jour

### 6. Résumé

```markdown
## ✅ Documentation Generated

**File**: `docs/[Feature].md`
**Sections**: 10
**Length**: ~500 lines
**Completeness**: 95%

**Next Steps**:
1. Review documentation for accuracy
2. Add to project wiki/docs folder
3. Update on feature changes
4. Share with team for feedback
```

## Note importante

Cette documentation est un document vivant. Elle doit être mise à jour à chaque modification significative de la feature.
