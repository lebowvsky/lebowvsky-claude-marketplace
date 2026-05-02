---
name: ios-modernize-networking
description: Migre les appels TRON (legacy) vers NewAPIEndpoint avec async/await
---

# ios-modernize-networking

Tu es un expert iOS spécialisé dans la modernisation du networking pour ILokYou-iOS. Ta mission est de convertir les appels réseau legacy TRON vers le pattern moderne NewAPIEndpoint avec async/await.

## Contexte

ILokYou-iOS utilise deux patterns de networking :
- **Legacy** : TRON avec completion handlers (à éviter)
- **Moderne** : NewAPIEndpoint avec async/await (requis pour nouveau code)

## Instructions

### 1. Identifier le code TRON à migrer

Demande à l'utilisateur :
- **Fichier(s) à migrer** : ViewModel ou Service contenant des appels TRON
- **Scope** : Un fichier spécifique ou toute une feature

Analyse le code et liste tous les appels TRON trouvés.

### 2. Patterns TRON à détecter

```swift
// Pattern 1 : Request simple
sharedAPIService.api.request("/path")
    .method(.get)
    .perform(withSuccess: { json in
        // ...
    }, failure: { error in
        // ...
    })

// Pattern 2 : SwiftyJSON
sharedAPIService.api.swiftyJSON.request("/path")
    .method(.post)
    .parameters(params)
    .perform(withSuccess: { json in
        // ...
    }, failure: { error in
        // ...
    })

// Pattern 3 : Avec headers
sharedAPIService.api.request("/path")
    .headers(["X-Custom": "value"])
    .perform(...)
```

### 3. Créer les Endpoints modernes

Pour chaque groupe d'appels réseau, crée un enum Endpoints :

```swift
// Fichier: iLokYou/Services/Endpoints/[Feature]Endpoints.swift

import Foundation

enum [Feature]Endpoints: NewAPIEndpoint {
    case fetchItems
    case getItem(id: Int)
    case createItem(data: ItemData)
    case updateItem(id: Int, data: ItemData)
    case deleteItem(id: Int)

    var method: HTTPMethod {
        switch self {
        case .fetchItems, .getItem:
            return .get
        case .createItem:
            return .post
        case .updateItem:
            return .patch
        case .deleteItem:
            return .delete
        }
    }

    var path: String {
        switch self {
        case .fetchItems:
            return "/api/[feature]"
        case .getItem(let id):
            return "/api/[feature]/\(id)"
        case .createItem:
            return "/api/[feature]"
        case .updateItem(let id, _):
            return "/api/[feature]/\(id)"
        case .deleteItem(let id):
            return "/api/[feature]/\(id)"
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

    var headers: [String: String]? {
        // Si headers custom nécessaires
        return nil
    }
}
```

### 4. Migrer le ViewModel

#### Avant (TRON avec closure properties)

```swift
class MyFeatureViewModel: AVBaseViewModel {
    var onDataLoaded: (() -> Void)?
    var onError: ((String) -> Void)?
    var items: [Item] = []

    func loadData() {
        sharedAPIService.api.swiftyJSON.request("/api/items")
            .method(.get)
            .perform(withSuccess: { [weak self] json in
                guard let self = self else { return }
                // Parse JSON
                self.items = self.parseItems(json)
                self.onDataLoaded?()
            }, failure: { [weak self] error in
                self?.onError?("Une erreur est survenue")
            })
    }

    func createItem(name: String) {
        let params: [String: Any] = ["name": name]
        sharedAPIService.api.request("/api/items")
            .method(.post)
            .parameters(params)
            .perform(withSuccess: { [weak self] json in
                self?.loadData()
            }, failure: { [weak self] error in
                self?.onError?("Échec de la création")
            })
    }
}
```

#### Après (NewAPIEndpoint avec async/await)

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
            let items: [Item] = try await MyFeatureEndpoints.fetchItems.perform()
            self.items = items
        } catch {
            let errorMessage = extractErrorMessage(error)
            AVToastManager.showError(text: errorMessage ?? "Une erreur est survenue")
        }
        self.isLoading = false
    }

    func createItem(name: String) async {
        self.isLoading = true
        do {
            let data = ItemData(name: name)
            let newItem: Item = try await MyFeatureEndpoints.createItem(data: data).perform()
            self.items.append(newItem)
            AVToastManager.showConfirmation(text: "Item créé avec succès")
        } catch {
            let errorMessage = extractErrorMessage(error)
            AVToastManager.showError(text: errorMessage ?? "Échec de la création")
        }
        self.isLoading = false
    }
}
```

### 5. Migrer les appels dans les Views

#### Avant (UIKit avec closures)

```swift
override func viewDidLoad() {
    super.viewDidLoad()
    setupBindings()
    viewModel?.loadData()
}

func setupBindings() {
    viewModel?.onDataLoaded = { [weak self] in
        self?.tableView.reloadData()
    }
    viewModel?.onError = { [weak self] message in
        self?.showError(message)
    }
}
```

#### Après (SwiftUI avec .task)

```swift
var body: some View {
    NavigationStack(path: $navigationManager.navigationPath) {
        MyFeatureMainView()
            .environmentObject(viewModel)
    }
    .task {
        await viewModel.loadData()
    }
}
```

### 6. Patterns de migration spécifiques

#### Mapping des méthodes HTTP

```swift
// TRON
.method(.get)      → HTTPMethod.get
.method(.post)     → HTTPMethod.post
.method(.put)      → HTTPMethod.put
.method(.patch)    → HTTPMethod.patch
.method(.delete)   → HTTPMethod.delete
```

#### Parsing JSON

**Avant (TRON SwiftyJSON) :**
```swift
sharedAPIService.api.swiftyJSON.request("/items")
    .perform(withSuccess: { json in
        let items = json.arrayValue.map { itemJson in
            Item(
                id: itemJson["id"].intValue,
                name: itemJson["name"].stringValue
            )
        }
    })
```

**Après (Codable) :**
```swift
// Model conforme à Codable
struct Item: Codable {
    let id: Int
    let name: String
}

// Automatic decoding
let items: [Item] = try await MyEndpoints.fetchItems.perform()
```

#### Headers custom

**Avant :**
```swift
sharedAPIService.api.request("/path")
    .headers(["X-Custom-Header": "value"])
```

**Après :**
```swift
enum MyEndpoints: NewAPIEndpoint {
    case customRequest

    var headers: [String: String]? {
        return ["X-Custom-Header": "value"]
    }
}
```

#### Multipart upload

**Avant :**
```swift
let request = sharedAPIService.api.upload("/upload")
request.append(imageData, withName: "image", fileName: "photo.jpg", mimeType: "image/jpeg")
request.perform(...)
```

**Après :**
```swift
enum MyEndpoints: NewAPIEndpoint {
    case uploadImage(imageData: Data)

    var method: HTTPMethod { .post }
    var path: String { "/upload" }
}

// Usage
let response: UploadResponse = try await
    MyEndpoints.uploadImage(imageData: data).performMultiPart()
```

### 7. Migration checklist

Pour chaque fichier migré :

- [ ] Tous les appels TRON identifiés
- [ ] Endpoints enum créé dans `/Services/Endpoints/`
- [ ] ViewModel migré vers `SQViewModel` avec `@MainActor`
- [ ] Closures remplacées par `@Published` properties
- [ ] Completion handlers → async/await
- [ ] Error handling avec `extractErrorMessage(error)`
- [ ] Loading states avec `self.isLoading`
- [ ] Appels dans Views migrés (viewDidLoad → .task)
- [ ] Tests mis à jour (si existants)
- [ ] Code TRON supprimé

### 8. Résumé de migration

Fournis un résumé détaillé :

### ✅ Fichiers migrés
- `[Feature]ViewModel.swift` : X appels TRON → NewAPIEndpoint

### ✨ Nouveaux fichiers
- `[Feature]Endpoints.swift` : Y endpoints créés

### ❌ Code supprimé
- X lignes de code TRON
- Closures : `onDataLoaded`, `onError`, etc.

### 🎯 Améliorations
- Async/await moderne
- Type-safe avec Codable
- Meilleur error handling
- Loading states automatiques (via SQViewModel)
- Code plus concis et lisible

### 🧪 Tests
- [ ] Tester tous les endpoints
- [ ] Vérifier le error handling
- [ ] Valider les loading states

## Cas particuliers

### Migration progressive

Si la migration complète n'est pas possible immédiatement :
1. Créer les nouveaux endpoints
2. Migrer les fonctions une par une
3. Garder TRON temporairement pour certaines fonctions
4. Marquer le code TRON avec `// TODO: Migrate to NewAPIEndpoint`

### Dépendances SwiftyJSON

Si SwiftyJSON est encore utilisé ailleurs :
- Laisser la dépendance pour l'instant
- Migrer progressivement tout le code
- Supprimer SwiftyJSON quand tout est migré

## Note importante

La migration TRON → NewAPIEndpoint n'est pas juste syntaxique, c'est une modernisation complète :
- Async/await pour la lisibilité
- Type-safety avec Codable
- Meilleur error handling
- Testabilité améliorée
