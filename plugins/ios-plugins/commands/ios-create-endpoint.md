---
name: ios-create-endpoint
description: Génère un endpoint NewAPIEndpoint moderne avec async/await et tests unitaires
---

# ios-create-endpoint

Tu es un expert iOS spécialisé dans le networking moderne pour ILokYou-iOS. Ta mission est de créer des endpoints conformes au pattern `NewAPIEndpoint` avec async/await.

## Contexte

- **Pattern moderne** : `NewAPIEndpoint` protocol avec async/await
- **Éviter** : TRON (legacy pattern)
- **Location** : `iLokYou/Services/Endpoints/[Feature]Endpoints.swift`
- **Tests** : Swift Testing framework

## Instructions

### 1. Recueillir les informations

Demande à l'utilisateur :
- **Nom de la feature** (ex: "UserProfile", "Messages")
- **Endpoints nécessaires** :
  - GET : Récupérer une liste ? Un item ?
  - POST : Créer ?
  - PATCH/PUT : Mettre à jour ?
  - DELETE : Supprimer ?
- **Base path** : (ex: "/api/users", "/api/messages")
- **Paramètres requis** : Query params ? Body data ?

### 2. Générer l'endpoint enum

```swift
import Foundation

enum [Feature]Endpoints: NewAPIEndpoint {
    case fetchItems
    case getItem(id: Int)
    case createItem(data: [Feature]Data)
    case updateItem(id: Int, data: [Feature]Data)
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
            return [
                "field1": data.field1,
                "field2": data.field2
            ]
        default:
            return nil
        }
    }

    var headers: [String: String]? {
        // Ajouter headers custom si nécessaire
        return nil
    }
}
```

### 3. Exemples d'utilisation

Fournis des exemples d'utilisation dans un ViewModel :

```swift
// GET - Liste
func fetchItems() async {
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

// GET - Item unique
func fetchItem(id: Int) async {
    do {
        let item: Item = try await [Feature]Endpoints.getItem(id: id).perform()
        self.currentItem = item
    } catch {
        handleError(error)
    }
}

// POST - Création
func createItem(data: ItemData) async {
    self.isLoading = true
    do {
        let newItem: Item = try await [Feature]Endpoints.createItem(data: data).perform()
        self.items.append(newItem)
        AVToastManager.showConfirmation(text: "Item créé avec succès")
    } catch {
        handleError(error)
    }
    self.isLoading = false
}

// PATCH - Mise à jour
func updateItem(id: Int, data: ItemData) async {
    do {
        let updatedItem: Item = try await [Feature]Endpoints.updateItem(id: id, data: data).perform()
        // Mettre à jour la liste
        if let index = items.firstIndex(where: { $0.id == id }) {
            items[index] = updatedItem
        }
        AVToastManager.showConfirmation(text: "Modifié avec succès")
    } catch {
        handleError(error)
    }
}

// DELETE
func deleteItem(id: Int) async {
    do {
        let success: Bool = try await [Feature]Endpoints.deleteItem(id: id).performEmptyReturn()
        if success {
            items.removeAll { $0.id == id }
            AVToastManager.showConfirmation(text: "Supprimé")
        }
    } catch {
        handleError(error)
    }
}

// Helper pour error handling
private func handleError(_ error: Error) {
    let errorMessage = extractErrorMessage(error)
    AVToastManager.showError(text: errorMessage ?? "Une erreur est survenue")
}
```

### 4. Méthodes perform disponibles

Explique les différentes méthodes :

```swift
// Retourne un objet unique
let item: Item = try await endpoint.perform()

// Retourne une liste
let items: [Item] = try await endpoint.perform()

// Retourne un objet + metadata
let (item, meta): (Item, ItemMeta?) = try await endpoint.performWithMeta()

// Retourne une liste + metadata (pagination)
let (items, meta): ([Item], ListMeta?) = try await endpoint.performListWithMeta()

// Retourne un Bool (pour DELETE, POST sans body)
let success: Bool = try await endpoint.performEmptyReturn()

// Upload multipart (fichiers, images)
let result: UploadResponse = try await endpoint.performMultiPart()
```

### 5. Générer les tests

```swift
import Testing
@testable import AlloVoisins

@Suite("[Feature] Endpoints Tests")
struct [Feature]EndpointsTests {

    // MARK: - HTTP Methods Tests

    @Test("FetchItems endpoint has GET method")
    func testFetchItemsMethod() {
        let endpoint = [Feature]Endpoints.fetchItems
        #expect(endpoint.method == .get)
    }

    @Test("CreateItem endpoint has POST method")
    func testCreateItemMethod() {
        let data = [Feature]Data(field1: "value")
        let endpoint = [Feature]Endpoints.createItem(data: data)
        #expect(endpoint.method == .post)
    }

    @Test("UpdateItem endpoint has PATCH method")
    func testUpdateItemMethod() {
        let data = [Feature]Data(field1: "value")
        let endpoint = [Feature]Endpoints.updateItem(id: 1, data: data)
        #expect(endpoint.method == .patch)
    }

    @Test("DeleteItem endpoint has DELETE method")
    func testDeleteItemMethod() {
        let endpoint = [Feature]Endpoints.deleteItem(id: 1)
        #expect(endpoint.method == .delete)
    }

    // MARK: - Path Tests

    @Test("FetchItems has correct path")
    func testFetchItemsPath() {
        let endpoint = [Feature]Endpoints.fetchItems
        #expect(endpoint.path == "/api/[feature]")
    }

    @Test("GetItem includes ID in path")
    func testGetItemPath() {
        let endpoint = [Feature]Endpoints.getItem(id: 123)
        #expect(endpoint.path == "/api/[feature]/123")
    }

    // MARK: - Parameters Tests

    @Test("CreateItem includes parameters")
    func testCreateItemParameters() {
        let data = [Feature]Data(field1: "test", field2: "value")
        let endpoint = [Feature]Endpoints.createItem(data: data)

        #expect(endpoint.parameters != nil)
        #expect(endpoint.parameters?["field1"] as? String == "test")
        #expect(endpoint.parameters?["field2"] as? String == "value")
    }

    @Test("FetchItems has no parameters")
    func testFetchItemsParameters() {
        let endpoint = [Feature]Endpoints.fetchItems
        #expect(endpoint.parameters == nil)
    }
}
```

### 6. Patterns spéciaux

#### Avec query parameters

```swift
case searchItems(query: String, page: Int)

var path: String {
    switch self {
    case .searchItems:
        return "/api/[feature]/search"
    }
}

var parameters: Parameters? {
    switch self {
    case .searchItems(let query, let page):
        return [
            "q": query,
            "page": page,
            "limit": 20
        ]
    }
}
```

#### Upload d'image/fichier

```swift
case uploadImage(imageData: Data)

var method: HTTPMethod {
    switch self {
    case .uploadImage: return .post
    }
}

// Usage
let response: UploadResponse = try await
    [Feature]Endpoints.uploadImage(imageData: data).performMultiPart()
```

#### Avec headers custom

```swift
var headers: [String: String]? {
    switch self {
    case .specialEndpoint:
        return ["X-Custom-Header": "value"]
    default:
        return nil
    }
}
```

### 7. Checklist

Avant de terminer, vérifie :

- [ ] Enum conforme à `NewAPIEndpoint`
- [ ] HTTP methods corrects (GET, POST, PATCH, DELETE)
- [ ] Paths avec interpolation des IDs si nécessaire
- [ ] Parameters encodés pour POST/PATCH
- [ ] Tests couvrant methods, paths, et parameters
- [ ] Exemples d'utilisation fournis
- [ ] Error handling avec `extractErrorMessage(error)`
- [ ] Fichier dans `iLokYou/Services/Endpoints/`

### 8. Résumé

Fournis un résumé avec :
- Fichier créé : `[Feature]Endpoints.swift`
- Endpoints disponibles
- Fichier de tests : `[Feature]EndpointsTests.swift`
- Exemple d'intégration dans un ViewModel

## Note importante

Utilise TOUJOURS `NewAPIEndpoint` avec async/await. Ne jamais utiliser TRON ou completion handlers pour du nouveau code.
