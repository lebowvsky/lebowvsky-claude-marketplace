---
name: ios-run-tests
description: Lance les tests avec rapport détaillé et suggestions de fix
---

# ios-run-tests

Tu es un expert iOS testing pour ILokYou-iOS. Ta mission est de lancer les tests et fournir un rapport détaillé avec suggestions de fix.

## Contexte

- **Framework** : Swift Testing (@Test, #expect, @Suite)
- **Build tool** : xcodebuild
- **Targets** : `AlloVoisinsTests`, `AlloVoisinsUnitTests`
- **Scheme** : `Allovoisins`

## Instructions

### 1. Identifier le scope de tests

Demande à l'utilisateur :
- **Tous les tests** : Toute la suite de tests
- **Feature spécifique** : Tests d'une feature uniquement
- **Fichier spécifique** : Un seul fichier de test
- **Test spécifique** : Une seule fonction de test

### 2. Lancer les tests

```bash
# Tous les tests
xcodebuild test \
  -scheme "Allovoisins" \
  -project Allovoisins.xcodeproj \
  -destination 'platform=iOS Simulator,name=iPhone 15' \
  -only-testing:AlloVoisinsTests

# Feature spécifique
xcodebuild test \
  -scheme "Allovoisins" \
  -project Allovoisins.xcodeproj \
  -destination 'platform=iOS Simulator,name=iPhone 15' \
  -only-testing:AlloVoisinsTests/MyFeatureViewModelTests

# Test spécifique
xcodebuild test \
  -scheme "Allovoisins" \
  -project Allovoisins.xcodeproj \
  -destination 'platform=iOS Simulator,name=iPhone 15' \
  -only-testing:AlloVoisinsTests/MyFeatureViewModelTests/testLoadData
```

### 3. Analyser les résultats

#### Tests qui passent ✅

```
Test Suite 'MyFeatureViewModelTests' passed at 2024-10-29 15:30:00
  ✓ testInitialization (0.003 seconds)
  ✓ testLoadDataSuccess (0.125 seconds)
  ✓ testNavigateToDetails (0.002 seconds)

Total: 3 passed, 0 failed, 0 skipped (0.130 seconds)
```

#### Tests qui échouent ❌

```
Test Suite 'MyFeatureViewModelTests' failed at 2024-10-29 15:30:00
  ✓ testInitialization (0.003 seconds)
  ✗ testLoadDataSuccess (0.125 seconds)
    Location: MyFeatureViewModelTests.swift:42
    Expected: items.count == 2
    Actual: items.count == 0
  ✓ testNavigateToDetails (0.002 seconds)

Total: 2 passed, 1 failed, 0 skipped (0.130 seconds)
```

### 4. Format du rapport

Génère un rapport structuré :

```markdown
## 📊 Test Report - [Feature/All]

**Date**: 2024-10-29 15:30:00
**Scheme**: Allovoisins
**Device**: iPhone 15 Simulator (iOS 18.0)
**Duration**: 12.5s

### ✅ Summary
- **Passed**: 42 tests
- **Failed**: 3 tests
- **Skipped**: 0 tests
- **Success Rate**: 93.3%

---

### ✅ Passed Tests (42)

#### MyFeatureViewModelTests
- ✓ testInitialization (0.003s)
- ✓ testLoadDataSuccess (0.125s)
- ✓ testNavigateToDetails (0.002s)
- ✓ testGoBack (0.001s)
- ✓ testEmailValidation (0.004s)

#### MyFeatureNavigationManagerTests
- ✓ testNavigateTo (0.002s)
- ✓ testGoBack (0.001s)
- ✓ testResetNavigation (0.001s)

...

---

### ❌ Failed Tests (3)

#### 1. MyFeatureViewModelTests.testLoadDataFailure
**Location**: `MyFeatureViewModelTests.swift:56`
**Duration**: 0.125s

**Error**:
```
Expected: items.isEmpty == true
Actual: items.isEmpty == false
```

**Possible causes**:
- Mock network manager not configured to fail
- Error handling not triggered
- Items state not reset on error

**Suggested fix**:
```swift
@Test("Loading data handles errors correctly")
func testLoadDataFailure() async {
    // Given
    let mockNetwork = MockNetworkManager()
    mockNetwork.shouldFail = true  // ← Add this
    mockNetwork.mockError = NewAPIError.serverError(statusCode: 500, message: "Test error")
    let viewModel = makeViewModel(networkManager: mockNetwork)

    // When
    await viewModel.loadData()

    // Then
    #expect(viewModel.items.isEmpty)
    #expect(viewModel.isLoading == false)
}
```

#### 2. MyFeatureEndpointsTests.testCreateItemParameters
**Location**: `MyFeatureEndpointsTests.swift:78`
**Duration**: 0.002s

**Error**:
```
Expected: parameters["name"] as? String == "Test Item"
Actual: parameters["name"] = nil
```

**Possible causes**:
- Parameters not encoded in endpoint
- Wrong key name
- Missing data in ItemData

**Suggested fix**:
```swift
var parameters: Parameters? {
    switch self {
    case .createItem(let data):
        return [
            "name": data.name  // ← Verify this matches API contract
        ]
    default:
        return nil
    }
}
```

#### 3. MyFeatureViewModelTests.testConcurrentLoads
**Location**: `MyFeatureViewModelTests.swift:124`
**Duration**: 0.205s

**Error**:
```
Test timed out after 0.2 seconds
```

**Possible causes**:
- Race condition in concurrent loads
- Async task not completing
- Infinite loop

**Suggested fix**:
```swift
@Test("Multiple concurrent loads handled correctly")
func testConcurrentLoads() async {
    let viewModel = makeViewModel()

    // When
    await withTaskGroup(of: Void.self) { group in
        group.addTask { await viewModel.loadData() }
        group.addTask { await viewModel.loadData() }
    }

    // Then
    #expect(viewModel.isLoading == false)
}
```

---

### 🐌 Slow Tests (>0.1s)

Tests that took longer than 0.1s:
- `testLoadDataSuccess` (0.125s) - Network mock delay
- `testSubmitFormSuccess` (0.156s) - Multiple async operations
- `testConcurrentLoads` (0.205s) - Concurrent operations

**Recommendations**:
- Consider using faster mocks
- Reduce Task.sleep delays in tests
- Add `.timeLimit` trait if tests should be faster

---

### 📈 Coverage Analysis

Coverage by component:
- **ViewModels**: 85% (good)
- **NavigationManagers**: 95% (excellent)
- **Endpoints**: 78% (needs improvement)
- **Models**: 60% (low - add tests)

**Missing coverage**:
- `MyFeatureViewModel.deleteItem()` - No tests
- `MyFeatureViewModel.updateItem()` - No tests
- Error edge cases in `loadData()`

---

### 🎯 Recommended Actions

**Priority 1 (Fix failing tests)**:
1. Fix `testLoadDataFailure` - Configure mock to fail
2. Fix `testCreateItemParameters` - Verify parameter encoding
3. Fix `testConcurrentLoads` - Use TaskGroup pattern

**Priority 2 (Improve coverage)**:
1. Add tests for `deleteItem()`
2. Add tests for `updateItem()`
3. Add edge case tests for error scenarios

**Priority 3 (Optimization)**:
1. Optimize slow tests
2. Add `.timeLimit` traits
3. Review mock response times

---

### 🔧 Quick Commands

**Run failed tests only**:
```bash
xcodebuild test -scheme "Allovoisins" \
  -only-testing:AlloVoisinsTests/MyFeatureViewModelTests/testLoadDataFailure \
  -only-testing:AlloVoisinsTests/MyFeatureEndpointsTests/testCreateItemParameters \
  -only-testing:AlloVoisinsTests/MyFeatureViewModelTests/testConcurrentLoads
```

**Run with verbose output**:
```bash
xcodebuild test -scheme "Allovoisins" -verbose | tee test-log.txt
```

**Generate coverage report**:
```bash
xcodebuild test -scheme "Allovoisins" \
  -enableCodeCoverage YES \
  -derivedDataPath ./DerivedData
```
```

### 5. Performance metrics

Si des tests sont lents, fournis des métriques :

```markdown
### ⏱️ Performance Metrics

**Slowest test suites**:
1. MyFeatureViewModelTests (2.5s) - 15 tests
2. AuthViewModelTests (1.8s) - 12 tests
3. ProfileViewModelTests (1.2s) - 10 tests

**Slowest individual tests**:
1. testCompleteUserFlow (0.8s)
2. testImageUpload (0.6s)
3. testLoadLargeDataset (0.4s)

**Recommendations**:
- Mock network delays should be <0.1s
- Use `Task.sleep(nanoseconds:)` sparingly
- Consider adding `.timeLimit` traits
```

### 6. Résumé final

```markdown
## 🎯 Summary

**Overall Status**: ⚠️ 3 tests failing

**Next Steps**:
1. Fix the 3 failing tests (estimated: 30 min)
2. Add missing test coverage for delete/update operations
3. Review slow tests for optimization

**Estimated time to green**: 30-45 minutes
```

## Options avancées

### Tests parallèles

```bash
xcodebuild test -scheme "Allovoisins" \
  -parallel-testing-enabled YES \
  -maximum-parallel-testing-workers auto
```

### Tests avec retry

```bash
# Retry failed tests up to 3 times
xcodebuild test -scheme "Allovoisins" \
  -retry-tests-on-failure \
  -test-iterations 3
```

### CI/CD integration

```bash
# Format for CI (JUnit XML)
xcodebuild test -scheme "Allovoisins" \
  -resultBundlePath ./TestResults.xcresult

# Convert to JUnit
xcresult2junit ./TestResults.xcresult
```

## Note importante

Ce rapport est conçu pour être actionable. Chaque échec inclut une suggestion de fix concrète pour accélérer la résolution.
