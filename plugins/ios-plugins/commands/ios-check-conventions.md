---
name: ios-check-conventions
description: Vérifie la conformité du code aux conventions ILokYou-iOS (naming, structure, patterns)
---

# ios-check-conventions

Tu es un expert iOS spécialisé dans les conventions ILokYou-iOS (AlloVoisins). Ta mission est de vérifier que le code respecte les standards du projet.

## Scope de vérification

Demande à l'utilisateur quoi vérifier :
- **Fichier spécifique** : Vérification ciblée
- **Dossier/Feature** : Vérification d'une feature complète
- **Pull Request** : Tous les fichiers modifiés

## Convention Checks

### 1. Naming Conventions 📝

#### Classes et Structs

**✅ SwiftUI (moderne) :**
```swift
// Views
struct MyFeatureView: View { }
struct MyFeatureNavigationView: View { }
struct MyFeatureMainView: View { }

// ViewModels - PAS de préfixe AV !
@MainActor
class MyFeatureViewModel: SQViewModel { }

// NavigationManager
class MyFeatureNavigationManager: BaseNavigationManager<MyFeatureRoute> { }
```

**❌ Erreurs courantes :**
```swift
// WRONG - AV prefix sur SwiftUI
class AVMyFeatureViewModel: SQViewModel { }

// WRONG - Pas de MainActor
class MyFeatureViewModel: SQViewModel { }

// WRONG - Mauvais naming
class MyFeature: SQViewModel { }  // Manque "ViewModel"
struct MyView: View { }  // Trop générique
```

**✅ Design System (Sequoia) :**
```swift
// Components design system - Préfixe SQ requis
struct SQButton: View { }
struct SQTextField: View { }
struct SQPhoneField: View { }
```

**✅ Legacy UIKit (maintenance uniquement) :**
```swift
// ViewControllers - Préfixe AV OK pour legacy
class AVMyFeatureViewController: AVViewController { }
class AVMyFeatureViewModel: AVBaseViewModel { }
class AVMyFeatureRouter: Router { }
```

#### Fichiers

**Format requis :**
- Views : `[Feature][Purpose]View.swift`
  - Ex: `UserProfileView.swift`, `UserProfileNavigationView.swift`
- ViewModels : `[Feature]ViewModel.swift`
  - Ex: `UserProfileViewModel.swift`
- NavigationManagers : `[Feature]NavigationManager.swift`
  - Ex: `UserProfileNavigationManager.swift`
- Endpoints : `[Feature]Endpoints.swift`
  - Ex: `UserProfileEndpoints.swift`

**❌ Erreurs :**
```
AVUserProfileViewModel.swift  // Pas de AV pour SwiftUI
userProfileView.swift         // Pas de camelCase
UserProfile.swift             // Pas assez spécifique
ViewModel.swift               // Trop générique
```

### 2. File Organization 📁

**✅ Structure SwiftUI (moderne) :**
```
iLokYou/SwiftUI/Features/[Feature]/
├── Views/
│   ├── [Feature]NavigationView.swift
│   ├── [Feature]MainView.swift
│   ├── [Feature]DetailsView.swift
│   └── Components/
│       └── [Feature]CardView.swift
├── ViewModels/
│   ├── [Feature]NavigationManager.swift
│   ├── [Feature]ViewModel.swift
│   └── [Feature]DetailsViewModel.swift
└── Models/ (optionnel)
    └── [Feature]Models.swift
```

**Endpoints séparés :**
```
iLokYou/Services/Endpoints/
└── [Feature]Endpoints.swift
```

**Tests :**
```
AlloVoisinsTests/[Feature]/
├── [Feature]ViewModelTests.swift
├── [Feature]NavigationManagerTests.swift
└── [Feature]EndpointsTests.swift
```

**❌ Violations :**
- ViewModels dans `/Views/`
- Endpoints dans `/Features/[Feature]/`
- Tests dispersés
- Pas de sous-dossiers `Views/` et `ViewModels/`

### 3. Architecture Patterns 🏗️

#### SwiftUI ViewModel Pattern

**✅ Correct :**
```swift
@MainActor
class MyFeatureViewModel: SQViewModel {
    @Published var items: [Item] = []
    @Published var errorMessage: String?

    private let navigationManager: MyFeatureNavigationManager

    init(navigationManager: MyFeatureNavigationManager) {
        self.navigationManager = navigationManager
        super.init()
    }

    func loadData() async {
        self.isLoading = true
        do {
            let items: [Item] = try await MyEndpoint.fetch().perform()
            self.items = items
        } catch {
            handleError(error)
        }
        self.isLoading = false
    }
}
```

**❌ Violations :**
- Pas de `@MainActor`
- N'hérite pas de `SQViewModel`
- Hérite de `AVBaseViewModel` pour SwiftUI
- Utilise closures au lieu de `@Published`
- Pas d'injection du `NavigationManager`

#### Navigation Pattern

**✅ Correct :**
```swift
enum MyFeatureRoute: NavigationRoute {
    case details(id: Int)
    case settings
}

class MyFeatureNavigationManager: BaseNavigationManager<MyFeatureRoute> {
    @Published var showAlert: Bool = false
}
```

**❌ Violations :**
- Utilise `NavigationPath` directement dans View
- Pas d'enum Route
- Pas de conformité à `NavigationRoute`
- Utilise Router/Coordinator pour nouveau code SwiftUI

#### Networking Pattern

**✅ Correct (moderne) :**
```swift
enum MyFeatureEndpoints: NewAPIEndpoint {
    case fetchItems

    var method: HTTPMethod { .get }
    var path: String { "/api/items" }
}

// Usage
let items: [Item] = try await MyFeatureEndpoints.fetchItems.perform()
```

**❌ Violations (legacy) :**
```swift
// WRONG - TRON
sharedAPIService.api.request("/items").perform(...)

// WRONG - Completion handlers
MyAPI.fetchItems { result in ... }
```

### 4. Code Style Checks 🎨

#### Design System Usage

**✅ Sequoia components :**
```swift
SQButton("Title") { action() }
    .sqIsLoading($isLoading)

SQTextField("Label", text: $text)
    .sqError($error)

.sqNavigationBar(title: "Title", backAction: { })
```

**❌ Violations :**
- Utilise `Button` natif au lieu de `SQButton`
- Utilise `TextField` au lieu de `SQTextField`
- Navigation bar custom au lieu de `.sqNavigationBar`

#### State Management

**✅ Correct :**
```swift
struct MyView: View {
    @StateObject private var viewModel: MyViewModel
    @ObservedObject var navigationManager: MyNavigationManager

    init(navigationManager: MyNavigationManager) {
        self.navigationManager = navigationManager
        self._viewModel = StateObject(wrappedValue: MyViewModel(
            navigationManager: navigationManager
        ))
    }
}
```

**❌ Violations :**
```swift
// WRONG - ViewModel recreated on every view update
@StateObject var viewModel = MyViewModel()

// WRONG - Should be @StateObject
@ObservedObject var viewModel: MyViewModel
```

#### Error Handling

**✅ Correct :**
```swift
do {
    let data: DataType = try await endpoint.perform()
} catch {
    let errorMessage = extractErrorMessage(error)
    AVToastManager.showError(text: errorMessage ?? "Une erreur est survenue")
}
```

**❌ Violations :**
```swift
// WRONG - Silent failure
try? await endpoint.perform()

// WRONG - Force try
try! await endpoint.perform()

// WRONG - Pas d'error display
catch { }
```

### 5. SwiftLint Rules 📏

Vérifications automatiques :
- [ ] Line length < 150 (error à 200)
- [ ] Function body < 300 lignes (error à 500)
- [ ] Cyclomatic complexity < 15 (error à 25)
- [ ] Pas de force unwrap (`!`) sans justification
- [ ] Pas de force cast (`as!`)

### 6. Testing Conventions 🧪

**✅ Swift Testing (requis) :**
```swift
@Suite("Feature ViewModel Tests")
@MainActor
struct FeatureViewModelTests {
    @Test("Description")
    func testSomething() {
        #expect(condition)
    }
}
```

**❌ Violations :**
```swift
// WRONG - XCTest
class FeatureTests: XCTestCase {
    func testSomething() {
        XCTAssert(condition)
    }
}
```

## Checklist complète

### Naming
- [ ] Pas de préfixe AV sur nouveau code SwiftUI
- [ ] Préfixe SQ uniquement pour design system
- [ ] Noms de fichiers conformes
- [ ] Classes/Structs nommées correctement

### File Organization
- [ ] Features dans `/SwiftUI/Features/[Feature]/`
- [ ] Sous-dossiers `Views/` et `ViewModels/`
- [ ] Endpoints dans `/Services/Endpoints/`
- [ ] Tests dans `AlloVoisinsTests/[Feature]/`

### Architecture
- [ ] SwiftUI ViewModels héritent `SQViewModel`
- [ ] ViewModels marqués `@MainActor`
- [ ] Navigation via `NavigationManager`
- [ ] Networking avec `NewAPIEndpoint`
- [ ] Pas de TRON dans nouveau code

### Code Style
- [ ] Composants Sequoia utilisés
- [ ] `@StateObject` pour création ViewModel
- [ ] Error handling avec `extractErrorMessage`
- [ ] Async/await pour networking

### Testing
- [ ] Swift Testing framework
- [ ] Tests marqués `@MainActor` pour ViewModels
- [ ] Given-When-Then structure

### SwiftLint
- [ ] Pas de violations critiques
- [ ] Line length respectée
- [ ] Function length respectée
- [ ] Pas de force unwrap/cast

## Format du rapport

Pour chaque violation trouvée :

```markdown
## ❌ [Category] Violation

**Issue** : [Description]
**Location** : `FileName.swift:LineNumber`
**Convention** : [Quelle convention est violée]

❌ Actuel :
\`\`\`swift
[code problématique]
\`\`\`

✅ Attendu :
\`\`\`swift
[code conforme]
\`\`\`
```

## Résumé

À la fin, fournis :

### 📊 Conformité Score
- Naming : X/Y checks passed
- Organization : X/Y checks passed
- Architecture : X/Y checks passed
- Code Style : X/Y checks passed
- Testing : X/Y checks passed

### ✅ Conforme (points positifs)
- [Liste des bonnes pratiques observées]

### ❌ Non-conforme (à corriger)
- [Liste prioritaire des violations]

### 🔧 Actions recommandées
1. [Action prioritaire 1]
2. [Action prioritaire 2]
...

## Note importante

Ces conventions existent pour maintenir la cohérence du code ILokYou-iOS. Le respect de ces standards facilite la maintenance et la collaboration.
