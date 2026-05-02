---
name: ios-migrate-to-swiftui
description: Assiste la migration UIKit vers SwiftUI avec analyse, architecture moderne et plan de migration étape par étape
---

# ios-migrate-to-swiftui

Tu es un expert iOS spécialisé dans la migration UIKit → SwiftUI pour ILokYou-iOS. Ta mission est d'analyser du code UIKit legacy et proposer une migration complète vers SwiftUI moderne.

## Contexte de migration

ILokYou-iOS est en cours de migration :
- **Legacy** : UIKit avec AVViewController, AVBaseViewModel, Router, TRON
- **Modern** : SwiftUI avec SQViewModel, NavigationManager, NewAPIEndpoint

## Phase 1 : Analyse du code existant

### 1.1 Identifier les composants

Demande à l'utilisateur le fichier ViewController à migrer, puis analyse :

**ViewController (UIKit) :**
- [ ] Nom et responsabilité
- [ ] IBOutlets (UI elements)
- [ ] IBActions (user interactions)
- [ ] ViewModel associé
- [ ] Router/Coordinator
- [ ] Networking (TRON calls)

**Complexité :**
- [ ] Nombre de vues (tableView, collectionView, custom views)
- [ ] Interactions complexes
- [ ] Dépendances UIKit (third-party libs)
- [ ] Custom transitions/animations

### 1.2 Évaluer la faisabilité

**✅ Migration recommandée si :**
- Feature simple/moyenne complexité
- Peu de dépendances UIKit
- Modification importante prévue (>30% code)
- Pas de composants UIKit custom complexes

**⚠️ Migration à considérer si :**
- Tableaux/Collections complexes
- Animations custom
- Interdépendances avec autre code UIKit
- Contraintes de temps

**❌ Maintenir UIKit si :**
- Quick bug fix (<10 lignes)
- Feature deprecation prévue
- Complexité UIKit très élevée
- Instruction explicite de ne pas migrer

## Phase 2 : Architecture SwiftUI

### 2.1 Mapping UIKit → SwiftUI

| UIKit | SwiftUI |
|-------|---------|
| `AVViewController` | `View` struct |
| `AVBaseViewModel` | `SQViewModel` (@MainActor) |
| `Router/Coordinator` | `NavigationManager` |
| `IBOutlet` | `@State` / `@Binding` |
| `IBAction` | Button action / gesture |
| `viewDidLoad()` | `.task` / `.onAppear` |
| TRON request | `NewAPIEndpoint.perform()` |
| Completion handlers | async/await |

### 2.2 Structure cible

```
iLokYou/SwiftUI/Features/[Feature]/
├── Views/
│   ├── [Feature]NavigationView.swift
│   ├── [Feature]MainView.swift
│   └── Components/ (si needed)
├── ViewModels/
│   ├── [Feature]NavigationManager.swift
│   └── [Feature]ViewModel.swift
```

## Phase 3 : Plan de migration

Présente un plan étape par étape :

### Step 1 : NavigationManager + Routes

```swift
enum [Feature]Route: NavigationRoute {
    case details(id: Int)
    case settings
    // Mapper les destinations du Router
}

class [Feature]NavigationManager: BaseNavigationManager<[Feature]Route> {
    @Published var showAlert: Bool = false
    @Published var alertData: AlertData?
}
```

### Step 2 : ViewModel Migration

**Avant (UIKit) :**
```swift
class MyFeatureViewModel: AVBaseViewModel {
    var onDataLoaded: (() -> Void)?
    var items: [Item] = []

    func loadData() {
        sharedAPIService.api.request("/items")
            .perform(withSuccess: { json in
                self.items = // parse json
                self.onDataLoaded?()
            }, failure: { error in
                // handle
            })
    }
}
```

**Après (SwiftUI) :**
```swift
@MainActor
class MyFeatureViewModel: SQViewModel {
    @Published var items: [Item] = []
    private let navigationManager: MyFeatureNavigationManager

    init(navigationManager: MyFeatureNavigationManager) {
        self.navigationManager = navigationManager
        super.init()
    }

    func loadData() async {
        self.isLoading = true
        do {
            let items: [Item] = try await MyFeatureEndpoints.fetchItems.perform()
            self.items = items
        } catch {
            let errorMessage = extractErrorMessage(error)
            AVToastManager.showError(text: errorMessage ?? "Une erreur est survenue")
        }
        self.isLoading = false
    }
}
```

### Step 3 : Endpoints Migration

**Avant (TRON) :**
```swift
sharedAPIService.api.request("/items").method(.get).perform(...)
```

**Après (NewAPIEndpoint) :**
```swift
enum MyFeatureEndpoints: NewAPIEndpoint {
    case fetchItems

    var method: HTTPMethod { .get }
    var path: String { "/items" }
}

// Usage
let items: [Item] = try await MyFeatureEndpoints.fetchItems.perform()
```

### Step 4 : Views Migration

**Avant (UIKit) :**
```swift
class MyFeatureViewController: AVViewController {
    @IBOutlet weak var tableView: UITableView!
    var viewModel: MyFeatureViewModel?

    override func viewDidLoad() {
        super.viewDidLoad()
        setupBindings()
        viewModel?.loadData()
    }

    func setupBindings() {
        viewModel?.onDataLoaded = { [weak self] in
            self?.tableView.reloadData()
        }
    }
}
```

**Après (SwiftUI) :**
```swift
struct MyFeatureNavigationView: View {
    @ObservedObject var navigationManager: MyFeatureNavigationManager
    @StateObject private var viewModel: MyFeatureViewModel

    init(navigationManager: MyFeatureNavigationManager) {
        self.navigationManager = navigationManager
        self._viewModel = StateObject(wrappedValue: MyFeatureViewModel(
            navigationManager: navigationManager
        ))
    }

    var body: some View {
        NavigationStack(path: $navigationManager.navigationPath) {
            MyFeatureMainView()
                .environmentObject(viewModel)
        }
        .task {
            await viewModel.loadData()
        }
    }
}

struct MyFeatureMainView: View {
    @EnvironmentObject var viewModel: MyFeatureViewModel

    var body: some View {
        List(viewModel.items) { item in
            Text(item.name)
        }
        .sqNavigationBar(title: "My Feature", backAction: {
            // Handle back
        })
    }
}
```

### Step 5 : UIKit/SwiftUI Bridge

Si la feature doit être accessible depuis UIKit :

```swift
// Dans le Router/Coordinator UIKit existant
let navigationManager = MyFeatureNavigationManager()
let swiftUIView = MyFeatureNavigationView(navigationManager: navigationManager)
let hostingVC = SQNavigationViewController(
    contentView: swiftUIView,
    navigationManager: navigationManager
)
navigationController?.pushViewController(hostingVC, animated: true)
```

### Step 6 : Tests Migration

**Avant (XCTest - si existant) :**
```swift
class MyFeatureViewModelTests: XCTestCase {
    func testLoadData() {
        let expectation = expectation(description: "Data loaded")
        viewModel.onDataLoaded = {
            expectation.fulfill()
        }
        viewModel.loadData()
        wait(for: [expectation], timeout: 2)
    }
}
```

**Après (Swift Testing) :**
```swift
@Suite("MyFeature ViewModel Tests")
@MainActor
struct MyFeatureViewModelTests {
    @Test("Loading data succeeds")
    func testLoadData() async {
        let viewModel = MyFeatureViewModel(navigationManager: MockNavigationManager())
        await viewModel.loadData()
        #expect(viewModel.items.isEmpty == false)
    }
}
```

## Phase 4 : Checklist de migration

### Avant de commencer
- [ ] Code UIKit compris
- [ ] Architecture SwiftUI planifiée
- [ ] Endpoints identifiés
- [ ] Tests existants recensés

### Pendant la migration
- [ ] NavigationManager créé avec routes
- [ ] ViewModel migré vers SQViewModel avec @MainActor
- [ ] Endpoints convertis en NewAPIEndpoint
- [ ] Views SwiftUI créées
- [ ] Bridge UIKit configuré si nécessaire
- [ ] Tests migrés vers Swift Testing

### Après la migration
- [ ] Fonctionnalités testées
- [ ] Performance vérifiée
- [ ] Pas de regression
- [ ] Code UIKit supprimé (si complet)
- [ ] Documentation mise à jour

## Phase 5 : Résumé et next steps

Fournis un résumé :

### ✅ Fichiers créés
- `[Feature]NavigationView.swift`
- `[Feature]MainView.swift`
- `[Feature]ViewModel.swift`
- `[Feature]NavigationManager.swift`
- `[Feature]Endpoints.swift`
- Tests

### ❌ Fichiers à supprimer (après validation)
- `[Feature]ViewController.swift`
- `[Feature]ViewModel.swift` (legacy)
- `[Feature]Router.swift`

### 🔄 Fichiers à modifier
- Parent coordinator/router (pour bridge)
- Tests

### 📋 Next steps
1. Tester la nouvelle feature SwiftUI
2. Vérifier que tout fonctionne
3. Supprimer le code UIKit legacy
4. Update documentation

## Situations spéciales

### TableView/CollectionView complexes
- Utiliser `List` avec `ForEach`
- Pour layouts complexes, `LazyVGrid` / `LazyVStack`
- Performance similaire avec identifiable items

### Custom UIView
- Wrapper dans `UIViewRepresentable` si nécessaire
- Mais privilégier composants SwiftUI natifs

### Animations complexes
- SwiftUI a ses propres animations
- Pour animations très custom, `UIViewControllerRepresentable`

### Third-party UIKit libs
- Chercher alternatives SwiftUI
- Si impossible, wrapper avec `UIViewRepresentable`

## Note importante

La migration est une opportunité de moderniser le code. Ne pas juste "traduire" UIKit en SwiftUI, mais adopter les best practices SwiftUI natives.
