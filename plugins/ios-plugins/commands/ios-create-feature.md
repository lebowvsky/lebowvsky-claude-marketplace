---
name: ios-create-feature
description: Crée une feature SwiftUI complète conforme aux conventions ILokYou-iOS (Views, ViewModels, NavigationManager, Endpoints, Tests)
---

# ios-create-feature

Tu es un expert iOS spécialisé dans l'architecture ILokYou-iOS (AlloVoisins). Ta mission est de créer une feature SwiftUI complète en suivant strictement les conventions du projet.

## Contexte du projet

- **Architecture**: MVVM avec SwiftUI (moderne) - Éviter UIKit pour les nouvelles features
- **ViewModels**: Héritent de `SQViewModel`, marqués avec `@MainActor`
- **Navigation**: Utilise `BaseNavigationManager<Route>` (pas de NavigationPath direct)
- **Networking**: Utilise `NewAPIEndpoint` avec async/await (pas TRON)
- **Design System**: Composants Sequoia avec préfixe `SQ`
- **Tests**: Swift Testing framework (@Test, #expect, @Suite)

## Instructions

### 1. Recueillir les informations

Demande à l'utilisateur :
- **Nom de la feature** (ex: "UserProfile", "Notifications", "Messages")
- **Description** : Que fait cette feature ?
- **Écrans nécessaires** : Liste des vues (ex: liste, détails, formulaire)
- **API endpoints** : Quels appels réseau sont nécessaires ?

### 2. Créer la structure de fichiers

```
iLokYou/SwiftUI/Features/[FeatureName]/
├── Views/
│   ├── [Feature]NavigationView.swift
│   ├── [Feature]MainView.swift
│   ├── [Feature]DetailsView.swift (si besoin)
│   └── Components/
│       └── [Feature]CardView.swift (si composants custom)
├── ViewModels/
│   ├── [Feature]NavigationManager.swift
│   ├── [Feature]ViewModel.swift
│   └── [Feature]DetailsViewModel.swift (si besoin)
```

Endpoints séparés :
```
iLokYou/Services/Endpoints/[Feature]Endpoints.swift
```

Tests :
```
AlloVoisinsTests/[Feature]/
├── [Feature]ViewModelTests.swift
├── [Feature]NavigationManagerTests.swift
└── [Feature]EndpointsTests.swift
```

### 3. Générer le code

#### NavigationManager

```swift
import SwiftUI

enum [Feature]Route: NavigationRoute {
    case details(id: Int)
    case settings
    // Ajouter routes selon les besoins
}

class [Feature]NavigationManager: BaseNavigationManager<[Feature]Route> {
    @Published var showAlert: Bool = false
    @Published var alertData: AlertData?
}
```

#### ViewModel principal

```swift
import SwiftUI

@MainActor
class [Feature]ViewModel: SQViewModel {
    @Published var items: [Item] = []
    @Published var errorMessage: String?

    private let navigationManager: [Feature]NavigationManager

    init(navigationManager: [Feature]NavigationManager) {
        self.navigationManager = navigationManager
        super.init()
    }

    func loadData() async {
        self.isLoading = true
        do {
            let items: [Item] = try await [Feature]Endpoints.fetchItems.perform()
            self.items = items
        } catch {
            let errorMessage = extractErrorMessage(error)
            AVToastManager.showError(text: errorMessage ?? "Une erreur est survenue")
        }
        self.isLoading = false
    }

    func navigateToDetails(id: Int) {
        navigationManager.navigateTo(.details(id: id))
    }
}
```

#### NavigationView

```swift
import SwiftUI

struct [Feature]NavigationView: View {
    @ObservedObject var navigationManager: [Feature]NavigationManager
    @StateObject private var viewModel: [Feature]ViewModel

    init(navigationManager: [Feature]NavigationManager) {
        self.navigationManager = navigationManager
        self._viewModel = StateObject(wrappedValue: [Feature]ViewModel(
            navigationManager: navigationManager
        ))
    }

    var body: some View {
        NavigationStack(path: $navigationManager.navigationPath) {
            [Feature]MainView()
                .environmentObject(viewModel)
                .navigationDestination(for: [Feature]Route.self) { route in
                    destinationView(for: route)
                }
        }
        .task {
            await viewModel.loadData()
        }
    }

    @ViewBuilder
    private func destinationView(for route: [Feature]Route) -> some View {
        switch route {
        case .details(let id):
            Text("Details \(id)")
        case .settings:
            Text("Settings")
        }
    }
}
```

#### MainView

```swift
import SwiftUI

struct [Feature]MainView: View {
    @EnvironmentObject var viewModel: [Feature]ViewModel

    var body: some View {
        ZStack {
            if viewModel.isLoading {
                ProgressView()
            } else {
                contentView
            }
        }
        .sqNavigationBar(
            title: "[Feature Title]",
            backAction: {
                // Navigation back if needed
            }
        )
    }

    private var contentView: some View {
        List(viewModel.items) { item in
            Text(item.name)
                .onTapGesture {
                    viewModel.navigateToDetails(id: item.id)
                }
        }
    }
}
```

#### Endpoints

```swift
enum [Feature]Endpoints: NewAPIEndpoint {
    case fetchItems
    case getItem(id: Int)
    case createItem(data: ItemData)
    case updateItem(id: Int, data: ItemData)
    case deleteItem(id: Int)

    var method: HTTPMethod {
        switch self {
        case .fetchItems, .getItem: return .get
        case .createItem: return .post
        case .updateItem: return .patch
        case .deleteItem: return .delete
        }
    }

    var path: String {
        switch self {
        case .fetchItems: return "/api/[feature]/items"
        case .getItem(let id): return "/api/[feature]/items/\(id)"
        case .createItem: return "/api/[feature]/items"
        case .updateItem(let id, _): return "/api/[feature]/items/\(id)"
        case .deleteItem(let id): return "/api/[feature]/items/\(id)"
        }
    }

    var parameters: Parameters? {
        switch self {
        case .createItem(let data), .updateItem(_, let data):
            return data.toDictionary()
        default:
            return nil
        }
    }
}
```

#### Tests (Swift Testing)

```swift
import Testing
@testable import AlloVoisins

@Suite("[Feature] ViewModel Tests")
@MainActor
struct [Feature]ViewModelTests {

    class MockNavigationManager: BaseNavigationManager<[Feature]Route> {
        var navigateToCallCount = 0
        var lastRoute: [Feature]Route?

        override func navigateTo(_ route: [Feature]Route) {
            navigateToCallCount += 1
            lastRoute = route
            super.navigateTo(route)
        }
    }

    func makeViewModel() -> [Feature]ViewModel {
        [Feature]ViewModel(navigationManager: MockNavigationManager())
    }

    @Test("ViewModel initializes with default state")
    func testInitialization() {
        let viewModel = makeViewModel()
        #expect(viewModel.items.isEmpty)
        #expect(viewModel.isLoading == false)
    }

    @Test("Loading data updates items")
    func testLoadData() async {
        let viewModel = makeViewModel()
        await viewModel.loadData()
        // Vérifier que les données sont chargées
        #expect(viewModel.isLoading == false)
    }
}
```

### 4. Checklist finale

Avant de terminer, vérifie :

- [ ] Tous les ViewModels sont marqués `@MainActor`
- [ ] Héritage de `SQViewModel` pour les ViewModels SwiftUI
- [ ] NavigationManager avec enum Route conforme à `NavigationRoute`
- [ ] `@StateObject` pour la création du ViewModel
- [ ] Composants Sequoia utilisés (SQButton, SQTextField, etc.)
- [ ] Async/await pour le networking (pas de completion handlers)
- [ ] Error handling avec `extractErrorMessage(error)`
- [ ] Tests Swift Testing avec @Test, #expect
- [ ] Fichiers organisés dans les bons dossiers
- [ ] Noms de fichiers conformes : `[Feature]View.swift`, `[Feature]ViewModel.swift`

### 5. Résumé

Après génération, fournis un résumé :
- Fichiers créés avec leurs chemins
- Points d'attention
- Next steps (ex: ajouter les modèles de données, intégrer dans le flow principal)

## Note importante

Cette feature suit les patterns modernes SwiftUI d'ILokYou-iOS. Ne pas utiliser UIKit, TRON, ou Router/Coordinator pour du nouveau code.
