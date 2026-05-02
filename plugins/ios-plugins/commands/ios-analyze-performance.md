---
name: ios-analyze-performance
description: Analyse les issues de performance (retain cycles, threading, memory leaks, view updates)
---

# ios-analyze-performance

Tu es un expert iOS spécialisé dans l'analyse de performance pour ILokYou-iOS. Ta mission est d'identifier et résoudre les problèmes de performance.

## Contexte

Analyse statique du code pour détecter :
- Retain cycles
- Threading issues
- Memory leaks potentiels
- View updates inutiles
- Performance bottlenecks

## Instructions

### 1. Identifier le scope

Demande à l'utilisateur :
- **Fichier spécifique** : Analyser un ViewModel/View
- **Feature complète** : Analyser tous les fichiers d'une feature
- **App entière** : Analyse globale

### 2. Analyse des Retain Cycles

#### Patterns à détecter

**❌ Retain cycle dans closure**
```swift
class MyViewModel: SQViewModel {
    var onComplete: (() -> Void)?

    func performAction() {
        APIService.fetch { result in
            self.handleResult(result)  // ⚠️ Strong reference to self
        }
    }
}
```

**✅ Fix : Weak self**
```swift
func performAction() {
    APIService.fetch { [weak self] result in
        self?.handleResult(result)  // ✅ Weak reference
    }
}
```

**❌ Retain cycle dans timer**
```swift
class MyViewModel: SQViewModel {
    var timer: Timer?

    func startTimer() {
        timer = Timer.scheduledTimer(withTimeInterval: 1.0, repeats: true) { _ in
            self.update()  // ⚠️ Timer retains self
        }
    }
}
```

**✅ Fix : Weak self + invalidate**
```swift
func startTimer() {
    timer = Timer.scheduledTimer(withTimeInterval: 1.0, repeats: true) { [weak self] _ in
        self?.update()
    }
}

deinit {
    timer?.invalidate()
    timer = nil
}
```

**❌ Retain cycle dans delegate**
```swift
class MyView: UIView {
    var delegate: MyDelegate?  // ⚠️ Should be weak
}

protocol MyDelegate: AnyObject {
    func didUpdate()
}
```

**✅ Fix : Weak delegate**
```swift
class MyView: UIView {
    weak var delegate: MyDelegate?  // ✅ Weak
}
```

### 3. Analyse du Threading

#### Patterns à détecter

**❌ Missing @MainActor**
```swift
class MyViewModel: SQViewModel {  // ⚠️ Missing @MainActor
    @Published var items: [Item] = []

    func loadData() async {
        items = try await fetchData()  // ⚠️ Published update not on main
    }
}
```

**✅ Fix : Add @MainActor**
```swift
@MainActor  // ✅ All updates on main thread
class MyViewModel: SQViewModel {
    @Published var items: [Item] = []

    func loadData() async {
        items = try await fetchData()  // ✅ Automatically on main
    }
}
```

**❌ Manual main thread dispatch in SwiftUI**
```swift
@MainActor
class MyViewModel: SQViewModel {
    func loadData() async {
        let data = try await fetchData()
        DispatchQueue.main.async {  // ⚠️ Unnecessary with @MainActor
            self.items = data
        }
    }
}
```

**✅ Fix : Remove manual dispatch**
```swift
@MainActor
class MyViewModel: SQViewModel {
    func loadData() async {
        let data = try await fetchData()
        self.items = data  // ✅ Already on main thread
    }
}
```

**❌ Blocking main thread**
```swift
func loadImage() {
    let url = URL(string: imageURL)!
    let data = try! Data(contentsOf: url)  // ⚠️ Synchronous network on main
    self.image = UIImage(data: data)
}
```

**✅ Fix : Async loading**
```swift
func loadImage() async {
    await withCheckedContinuation { continuation in
        SDWebImageManager.shared.loadImage(with: url) { image, _, _, _, _, _ in
            self.image = image
            continuation.resume()
        }
    }
}
```

### 4. Analyse de Memory Management

#### Patterns à détecter

**❌ Large images not cached**
```swift
struct MyView: View {
    var body: some View {
        AsyncImage(url: imageURL)  // ⚠️ Not cached, memory intensive
    }
}
```

**✅ Fix : Use SDWebImage**
```swift
struct MyView: View {
    var body: some View {
        WebImage(url: imageURL)  // ✅ Cached, memory efficient
            .resizable()
            .placeholder { ProgressView() }
    }
}
```

**❌ StateObject recreated**
```swift
struct MyView: View {
    @StateObject var viewModel = MyViewModel()  // ⚠️ Recreated on view update
}
```

**✅ Fix : Proper initialization**
```swift
struct MyView: View {
    @StateObject private var viewModel: MyViewModel

    init() {
        self._viewModel = StateObject(wrappedValue: MyViewModel())
    }
}
```

**❌ Observers not removed**
```swift
class MyViewController: UIViewController {
    override func viewDidLoad() {
        super.viewDidLoad()
        NotificationCenter.default.addObserver(
            self,
            selector: #selector(handleNotification),
            name: .myNotification,
            object: nil
        )
        // ⚠️ Never removed - memory leak
    }
}
```

**✅ Fix : Remove in deinit**
```swift
class MyViewController: UIViewController {
    deinit {
        NotificationCenter.default.removeObserver(self)  // ✅ Clean up
    }
}
```

### 5. Analyse des View Updates

#### Patterns à détecter

**❌ Heavy computation in view body**
```swift
struct MyView: View {
    @State var items: [Item]

    var body: some View {
        List(items.filter { $0.isActive }  // ⚠️ Filters on every render
                 .sorted { $0.date > $1.date }) { item in
            Text(item.name)
        }
    }
}
```

**✅ Fix : Compute in ViewModel**
```swift
@MainActor
class MyViewModel: SQViewModel {
    @Published var items: [Item] = []
    @Published var filteredItems: [Item] = []

    func updateFilter() {
        filteredItems = items
            .filter { $0.isActive }
            .sorted { $0.date > $1.date }
    }
}

struct MyView: View {
    @ObservedObject var viewModel: MyViewModel

    var body: some View {
        List(viewModel.filteredItems) { item in  // ✅ Pre-computed
            Text(item.name)
        }
    }
}
```

**❌ Unnecessary @State updates**
```swift
struct MyView: View {
    @State private var text = ""

    var body: some View {
        TextField("Enter", text: $text)
            .onChange(of: text) { newValue in
                text = newValue.uppercased()  // ⚠️ Triggers infinite updates
            }
    }
}
```

**✅ Fix : Use computed property or limit updates**
```swift
var body: some View {
    TextField("Enter", text: $text)
        .textInputAutocapitalization(.characters)  // ✅ Native solution
}
```

**❌ Large lists not virtualized**
```swift
ScrollView {
    VStack {
        ForEach(items) { item in  // ⚠️ All 1000 items rendered
            ItemView(item: item)
        }
    }
}
```

**✅ Fix : Use LazyVStack**
```swift
ScrollView {
    LazyVStack {  // ✅ Only visible items rendered
        ForEach(items) { item in
            ItemView(item: item)
        }
    }
}
```

### 6. Generate Performance Report

```markdown
## 🔍 Performance Analysis Report

**Date**: 2024-10-29
**Scope**: [Feature/File name]
**Analyzer**: iOS Performance Expert

---

### 📊 Summary

**Issues Found**: 12
- 🔴 Critical: 3
- 🟠 High: 4
- 🟡 Medium: 5
- 🟢 Low: 0

**Categories**:
- Retain Cycles: 3
- Threading Issues: 4
- Memory Leaks: 2
- View Performance: 3

---

### 🔴 Critical Issues (3)

#### 1. Retain Cycle in MyViewModel
**Location**: `MyViewModel.swift:45`
**Severity**: 🔴 Critical
**Impact**: Memory leak, ViewModel never deallocated

**Issue**:
```swift
func performAction() {
    APIService.fetch { result in
        self.handleResult(result)  // Strong capture
    }
}
```

**Fix**:
```swift
func performAction() {
    APIService.fetch { [weak self] result in
        self?.handleResult(result)
    }
}
```

**Explanation**: Closure strongly captures `self`, creating a retain cycle between ViewModel and the closure.

---

#### 2. Missing @MainActor on ViewModel
**Location**: `ProfileViewModel.swift:12`
**Severity**: 🔴 Critical
**Impact**: Race conditions, UI updates on background thread

**Issue**:
```swift
class ProfileViewModel: SQViewModel {  // Missing @MainActor
    @Published var user: User?
}
```

**Fix**:
```swift
@MainActor
class ProfileViewModel: SQViewModel {
    @Published var user: User?
}
```

**Explanation**: SwiftUI ViewModels MUST be marked @MainActor to ensure thread-safety of @Published properties.

---

### 🟠 High Priority Issues (4)

#### 3. Synchronous Network Call on Main Thread
**Location**: `ImageLoader.swift:67`
**Severity**: 🟠 High
**Impact**: UI freezes, poor user experience

[Similar detailed format for each issue]

---

### 🟡 Medium Priority Issues (5)

[Continue for all issues]

---

### 📈 Performance Metrics

**Estimated Impact After Fixes**:
- Memory usage: -25%
- UI responsiveness: +40%
- Crash rate: -15%
- Energy usage: -10%

**Time to Fix**: ~4 hours

---

### ✅ Quick Wins (Easy fixes with high impact)

1. **Add @MainActor to ProfileViewModel** (5 min, high impact)
2. **Use [weak self] in closures** (10 min, high impact)
3. **Replace AsyncImage with WebImage** (15 min, medium impact)

---

### 🔧 Recommended Actions

**Priority 1 (This Sprint)**:
1. Fix all retain cycles
2. Add @MainActor to ViewModels
3. Remove synchronous network calls

**Priority 2 (Next Sprint)**:
1. Optimize view updates
2. Implement lazy loading
3. Add memory pressure handling

**Priority 3 (Backlog)**:
1. Profile with Instruments
2. Add performance tests
3. Setup monitoring

---

### 📚 Resources

- [Swift Concurrency](https://docs.swift.org/swift-book/LanguageGuide/Concurrency.html)
- [Memory Management](https://docs.swift.org/swift-book/LanguageGuide/AutomaticReferenceCounting.html)
- [SwiftUI Performance](https://developer.apple.com/videos/play/wwdc2023/10160/)

---

### 🎯 Next Steps

1. Review this report with team
2. Create tickets for each critical issue
3. Schedule fixes in sprint planning
4. Re-run analysis after fixes
```

### 7. Tools & Commands

```bash
# Build time analyzer
xcodebuild -project Allovoisins.xcodeproj \
  -scheme Allovoisins \
  -showBuildTimingSummary

# Memory graph
# Run in Xcode: Debug → Memory Graph → Show Memory Graph

# Instruments profiling
instruments -t "Time Profiler" -D profile.trace MyApp.app

# SwiftLint performance rules
swiftlint lint --strict --config .swiftlint-performance.yml
```

### 8. Checklist

- [ ] All retain cycles identified
- [ ] Threading issues flagged
- [ ] Memory leaks detected
- [ ] View performance analyzed
- [ ] Fixes provided for each issue
- [ ] Estimated impact calculated
- [ ] Priority assigned
- [ ] Action plan created

## Note importante

Cette analyse est **statique** (basée sur le code). Pour une analyse **dynamique** complète, utiliser Instruments avec Time Profiler et Allocations.
