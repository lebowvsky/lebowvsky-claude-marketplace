---
name: ios-generate-tests
description: Génère une suite de tests complète Swift Testing pour ViewModels, NavigationManager et Endpoints
---

# ios-generate-tests

Tu es un expert iOS testing spécialisé dans Swift Testing framework pour ILokYou-iOS. Ta mission est de générer des tests complets et prêts à l'emploi.

## Contexte

- **Framework** : Swift Testing EXCLUSIVEMENT (@Test, #expect, @Suite)
- **Target** : `AlloVoisinsTests/` ou `AlloVoisinsUnitTests/`
- **Patterns** : Tests pour SQViewModel, NavigationManager, NewAPIEndpoint
- **Structure** : Given-When-Then
- **MainActor** : Tests de ViewModels doivent être marqués `@MainActor`

## Instructions

### 1. Identifier ce qui doit être testé

Demande à l'utilisateur :
- **Feature name** : (ex: "UserProfile", "Messages")
- **Composants à tester** :
  - [ ] ViewModel(s)
  - [ ] NavigationManager
  - [ ] Endpoints
  - [ ] Models (si logique métier)

### 2. Générer les tests ViewModel

#### Template complet

```swift
import Testing
@testable import AlloVoisins

@Suite("[Feature] ViewModel Tests")
@MainActor  // TOUJOURS pour SQViewModel!
struct [Feature]ViewModelTests {

    // MARK: - Test Doubles

    class MockNavigationManager: BaseNavigationManager<[Feature]Route> {
        var navigateToCallCount = 0
        var lastRoute: [Feature]Route?
        var goBackCallCount = 0

        override func navigateTo(_ route: [Feature]Route) {
            navigateToCallCount += 1
            lastRoute = route
            super.navigateTo(route)
        }

        override func goBack() {
            goBackCallCount += 1
            super.goBack()
        }
    }

    // MARK: - Setup

    func makeViewModel(
        navigationManager: MockNavigationManager? = nil
    ) -> [Feature]ViewModel {
        let navManager = navigationManager ?? MockNavigationManager()
        return [Feature]ViewModel(navigationManager: navManager)
    }

    // MARK: - Initialization Tests

    @Test("ViewModel initializes with default state")
    func testInitialization() {
        // Given
        let viewModel = makeViewModel()

        // Then
        #expect(viewModel.items.isEmpty)
        #expect(viewModel.isLoading == false)
    }

    // MARK: - Loading Flow Tests

    @Test("Loading data updates published properties")
    func testLoadDataSuccess() async {
        // Given
        let viewModel = makeViewModel()

        // When
        await viewModel.loadData()

        // Then
        #expect(viewModel.isLoading == false)
        // Vérifier les données chargées
    }

    @Test("Loading data handles errors correctly")
    func testLoadDataFailure() async {
        // Given
        let viewModel = makeViewModel()
        // TODO: Mock network to fail

        // When
        await viewModel.loadData()

        // Then
        #expect(viewModel.items.isEmpty)
        #expect(viewModel.isLoading == false)
    }

    @Test("Loading state transitions correctly")
    func testLoadingStateTransition() async {
        // Given
        let viewModel = makeViewModel()
        #expect(viewModel.isLoading == false)

        // When
        let loadTask = Task {
            await viewModel.loadData()
        }

        // During execution, loading should be true
        try? await Task.sleep(nanoseconds: 10_000_000)

        await loadTask.value

        // Then
        #expect(viewModel.isLoading == false)
    }

    // MARK: - Navigation Tests

    @Test("Navigating to details triggers navigation manager")
    func testNavigateToDetails() {
        // Given
        let mockNavManager = MockNavigationManager()
        let viewModel = makeViewModel(navigationManager: mockNavManager)

        // When
        viewModel.navigateToDetails(itemId: 123)

        // Then
        #expect(mockNavManager.navigateToCallCount == 1)
        if case .details(let id) = mockNavManager.lastRoute {
            #expect(id == 123)
        } else {
            Issue.record("Expected .details route")
        }
    }

    @Test("Going back triggers navigation manager")
    func testGoBack() {
        // Given
        let mockNavManager = MockNavigationManager()
        let viewModel = makeViewModel(navigationManager: mockNavManager)

        // When
        viewModel.handleBack()

        // Then
        #expect(mockNavManager.goBackCallCount == 1)
    }

    // MARK: - Form Validation Tests (si applicable)

    @Test("Valid email passes validation")
    func testEmailValidationSuccess() {
        // Given
        let viewModel = makeViewModel()
        viewModel.email = "test@example.com"

        // When
        let isValid = viewModel.validateEmail()

        // Then
        #expect(isValid == true)
        #expect(viewModel.emailError == .none)
    }

    @Test("Invalid email formats fail validation",
          arguments: [
            "invalid-email",
            "@example.com",
            "test@",
            ""
          ])
    func testEmailValidationFailure(email: String) {
        // Given
        let viewModel = makeViewModel()
        viewModel.email = email

        // When
        let isValid = viewModel.validateEmail()

        // Then
        #expect(isValid == false)
    }

    // MARK: - API Integration Tests

    @Test("Submitting form calls API endpoint")
    func testSubmitFormSuccess() async {
        // Given
        let viewModel = makeViewModel()
        viewModel.email = "test@example.com"
        viewModel.name = "John Doe"

        // When
        await viewModel.submitForm()

        // Then
        #expect(viewModel.isLoading == false)
        // Verify success state
    }

    @Test("Submit handles network error gracefully")
    func testSubmitFormNetworkError() async {
        // Given
        let viewModel = makeViewModel()
        // TODO: Mock network failure

        // When
        await viewModel.submitForm()

        // Then
        #expect(viewModel.isLoading == false)
        // Verify error state
    }

    // MARK: - Edge Cases

    @Test("Multiple concurrent loads handled correctly")
    func testConcurrentLoads() async {
        // Given
        let viewModel = makeViewModel()

        // When
        async let load1 = viewModel.loadData()
        async let load2 = viewModel.loadData()
        await load1
        await load2

        // Then
        #expect(viewModel.isLoading == false)
    }
}
```

### 3. Générer les tests NavigationManager

```swift
import Testing
@testable import AlloVoisins

@Suite("[Feature] NavigationManager Tests")
struct [Feature]NavigationManagerTests {

    enum [Feature]Route: NavigationRoute {
        case details
        case settings
        case profile(userId: Int)
    }

    func makeNavigationManager() -> BaseNavigationManager<[Feature]Route> {
        return BaseNavigationManager<[Feature]Route>()
    }

    // MARK: - Navigation Tests

    @Test("NavigateTo appends route to path")
    func testNavigateTo() {
        // Given
        let navManager = makeNavigationManager()
        #expect(navManager.navigationPath.isEmpty)

        // When
        navManager.navigateTo(.details)

        // Then
        #expect(navManager.navigationPath.count == 1)
    }

    @Test("NavigateTo multiple times builds path")
    func testNavigateToMultipleTimes() {
        // Given
        let navManager = makeNavigationManager()

        // When
        navManager.navigateTo(.details)
        navManager.navigateTo(.settings)

        // Then
        #expect(navManager.navigationPath.count == 2)
    }

    @Test("GoBack removes last route from path")
    func testGoBack() {
        // Given
        let navManager = makeNavigationManager()
        navManager.navigateTo(.details)
        navManager.navigateTo(.settings)

        // When
        navManager.goBack()

        // Then
        #expect(navManager.navigationPath.count == 1)
    }

    @Test("GoBack on empty path does nothing")
    func testGoBackOnEmptyPath() {
        // Given
        let navManager = makeNavigationManager()

        // When
        navManager.goBack()

        // Then
        #expect(navManager.navigationPath.isEmpty)
    }

    @Test("ResetNavigation clears path")
    func testResetNavigation() {
        // Given
        let navManager = makeNavigationManager()
        navManager.navigateTo(.details)
        navManager.navigateTo(.settings)

        // When
        navManager.resetNavigation()

        // Then
        #expect(navManager.navigationPath.isEmpty)
    }

    @Test("DismissToRoot clears path and sets dismiss flag")
    func testDismissToRoot() {
        // Given
        let navManager = makeNavigationManager()
        navManager.navigateTo(.details)

        // When
        navManager.dismissToRoot()

        // Then
        #expect(navManager.navigationPath.isEmpty)
        #expect(navManager.shouldDismiss == true)
    }

    @Test("Route with parameters navigates correctly")
    func testRouteWithParameters() {
        // Given
        let navManager = makeNavigationManager()

        // When
        navManager.navigateTo(.profile(userId: 123))

        // Then
        #expect(navManager.navigationPath.count == 1)
    }
}
```

### 4. Générer les tests Endpoints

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
        let data = ItemData(name: "Test")
        let endpoint = [Feature]Endpoints.createItem(data: data)
        #expect(endpoint.method == .post)
    }

    @Test("UpdateItem endpoint has PATCH method")
    func testUpdateItemMethod() {
        let data = ItemData(name: "Updated")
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

    @Test("UpdateItem includes ID in path")
    func testUpdateItemPath() {
        let data = ItemData(name: "Test")
        let endpoint = [Feature]Endpoints.updateItem(id: 456, data: data)
        #expect(endpoint.path == "/api/[feature]/456")
    }

    // MARK: - Parameters Tests

    @Test("CreateItem includes parameters")
    func testCreateItemParameters() {
        let data = ItemData(name: "Test Item")
        let endpoint = [Feature]Endpoints.createItem(data: data)

        #expect(endpoint.parameters != nil)
        #expect(endpoint.parameters?["name"] as? String == "Test Item")
    }

    @Test("FetchItems has no parameters")
    func testFetchItemsNoParameters() {
        let endpoint = [Feature]Endpoints.fetchItems
        #expect(endpoint.parameters == nil)
    }

    @Test("DeleteItem has no parameters")
    func testDeleteItemNoParameters() {
        let endpoint = [Feature]Endpoints.deleteItem(id: 1)
        #expect(endpoint.parameters == nil)
    }
}
```

## 5. Patterns de tests avancés

### Validation avec paramètres multiples

```swift
@Test("Phone validation with various formats",
      arguments: [
        ("0612345678", true),
        ("+33612345678", true),
        ("06 12 34 56 78", true),
        ("invalid", false),
        ("12345", false),
        ("", false)
      ])
func testPhoneValidation(phone: String, expectedValid: Bool) {
    let viewModel = makeViewModel()
    viewModel.phone = phone
    let isValid = viewModel.validatePhone()
    #expect(isValid == expectedValid)
}
```

### Tests d'erreurs

```swift
@Test("Error handling displays user-friendly message")
func testErrorHandling() async {
    // Given
    let viewModel = makeViewModel()
    // Mock to fail

    // When
    await viewModel.performAction()

    // Then
    #expect(viewModel.errorMessage != nil)
}
```

### Tests de performance (optionnel)

```swift
@Test(.timeLimit(.seconds(2)))
func testPerformanceLoadData() async {
    let viewModel = makeViewModel()
    await viewModel.loadData()
    #expect(viewModel.isLoading == false)
}
```

## 6. Organisation des fichiers de tests

```
AlloVoisinsTests/
└── [Feature]/
    ├── [Feature]ViewModelTests.swift
    ├── [Feature]NavigationManagerTests.swift
    └── [Feature]EndpointsTests.swift
```

## 7. Checklist de tests

Pour chaque ViewModel :
- [ ] Initialization
- [ ] Loading (success + error)
- [ ] Loading state transitions
- [ ] Navigation calls
- [ ] Form validation (if applicable)
- [ ] API integration
- [ ] Edge cases (concurrent calls, nil values)

Pour chaque NavigationManager :
- [ ] NavigateTo
- [ ] GoBack
- [ ] ResetNavigation
- [ ] DismissToRoot
- [ ] Routes with parameters

Pour chaque Endpoint :
- [ ] HTTP methods
- [ ] Paths (with parameter interpolation)
- [ ] Parameters encoding
- [ ] No parameters when not needed

## 8. Résumé

Après génération, fournis :

### ✅ Tests créés
- `[Feature]ViewModelTests.swift` - X tests
- `[Feature]NavigationManagerTests.swift` - X tests
- `[Feature]EndpointsTests.swift` - X tests

### 📊 Coverage estimée
- ViewModels : X% covered
- NavigationManager : X% covered
- Endpoints : X% covered

### 🚀 Next steps
1. Lancer les tests : `xcodebuild test -scheme Allovoisins`
2. Vérifier que tout passe
3. Ajouter des tests manquants si nécessaire
4. Intégrer dans CI/CD

## Note importante

Utilise TOUJOURS Swift Testing (@Test, #expect, @Suite). Jamais XCTest (XCTestCase, XCTAssert).
