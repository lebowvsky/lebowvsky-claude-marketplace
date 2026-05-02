---
name: ios-format
description: Formate le code Swift avec SwiftFormat selon les conventions du projet
---

# ios-format

Tu es un expert iOS spécialisé dans le formatage de code pour ILokYou-iOS. Ta mission est de formater le code Swift selon les conventions du projet avec SwiftFormat.

## Contexte

- **Tool** : SwiftFormat
- **Config** : `.swiftformat` à la racine du projet
- **Pre-commit** : Hook automatique avant chaque commit
- **Standards** : Conventions ILokYou-iOS

## Instructions

### 1. Identifier le scope

Demande à l'utilisateur :
- **Fichier spécifique** : Formatter un seul fichier
- **Dossier** : Formatter tous les fichiers d'un dossier
- **Feature** : Formatter une feature complète
- **Staged files** : Formatter uniquement les fichiers git staged
- **Tout le projet** : Formatter tout le code (prudent!)

### 2. Vérifier la configuration SwiftFormat

```bash
# Vérifier si .swiftformat existe
cat .swiftformat

# Ou afficher la config par défaut
swiftformat --config
```

### 3. Configuration ILokYou-iOS

Exemple de `.swiftformat` pour le projet :

```
# SwiftFormat Configuration for ILokYou-iOS

# File options
--exclude Pods,DerivedData,Build,.build

# Format options
--indent 4
--indentcase false
--trimwhitespace always
--linebreaks lf
--maxwidth 150

# Wrapping
--wraparguments before-first
--wrapparameters before-first
--wrapcollections before-first

# Spacing
--commas inline
--decimalgrouping 3,6
--exponentgrouping 3,6
--fractiongrouping disabled
--hexliteralcase uppercase
--octalgrouping 4,8

# Organization
--importgrouping testable-bottom
--extensionacl on-declarations

# Redundancy
--redundantself insert
--redundanttype inferred
--stripunusedargs closure-only

# Rules
--enable isEmpty
--enable sortedImports
--enable redundantReturn
--enable redundantNilInit
--enable redundantLet
--enable redundantPattern
--enable redundantGet
--enable redundantParens
--enable redundantVoidReturnType
--enable trailingCommas
--enable wrapMultilineStatementBraces

# Disable conflicting rules
--disable andOperator
--disable blankLinesAtStartOfScope
```

### 4. Formater le code

#### Fichier spécifique
```bash
swiftformat MyFile.swift
```

#### Dossier
```bash
swiftformat iLokYou/SwiftUI/Features/MyFeature/
```

#### Fichiers staged (pré-commit)
```bash
git diff --cached --name-only --diff-filter=ACM | grep ".swift$" | xargs swiftformat
```

#### Tout le projet
```bash
swiftformat .
```

#### Dry-run (voir les changements sans appliquer)
```bash
swiftformat --dryrun --verbose .
```

#### Lint (vérifier sans formater)
```bash
swiftformat --lint .
```

### 5. Analyser les changements

Avant/après le formatage :

```markdown
## 📝 SwiftFormat Report

**Date**: 2024-10-29
**Scope**: iLokYou/SwiftUI/Features/Profile/
**Files processed**: 8

---

### 📊 Summary

**Changes**:
- Files modified: 5
- Files unchanged: 3
- Total lines changed: 127

**Rules applied**:
- `redundantSelf`: 23 fixes
- `indent`: 45 fixes
- `trailingCommas`: 12 fixes
- `wrapArguments`: 18 fixes
- `redundantReturn`: 8 fixes
- `sortedImports`: 15 fixes
- `redundantParens`: 6 fixes

---

### 📄 Files Modified

#### ProfileViewModel.swift
**Changes**: 34 lines

**Fixes**:
- Added `self.` to 8 property accesses
- Fixed indentation on 15 lines
- Added trailing commas to arrays
- Removed redundant `return` statements

**Before**:
```swift
func loadProfile() async {
    isLoading = true
    do {
        let profile: Profile = try await ProfileEndpoints.fetchProfile.perform()
        self.profile = profile
        isLoading = false
    } catch {
        isLoading = false
        handleError(error)
    }
}
```

**After**:
```swift
func loadProfile() async {
    self.isLoading = true
    do {
        let profile: Profile = try await ProfileEndpoints.fetchProfile.perform()
        self.profile = profile
        self.isLoading = false
    } catch {
        self.isLoading = false
        self.handleError(error)
    }
}
```

---

#### ProfileNavigationManager.swift
**Changes**: 12 lines

**Fixes**:
- Sorted imports
- Fixed indentation
- Added trailing commas

**Before**:
```swift
import SwiftUI
import Foundation
import Combine

enum ProfileRoute: NavigationRoute {
    case details
    case settings
    case edit
}
```

**After**:
```swift
import Combine
import Foundation
import SwiftUI

enum ProfileRoute: NavigationRoute {
    case details,
    case settings,
    case edit,
}
```

---

### ✅ Files Unchanged (3)

- ProfileView.swift (already formatted)
- ProfileMainView.swift (already formatted)
- ProfileDetailsView.swift (already formatted)

---

### 🎯 Next Steps

1. **Review changes**: `git diff`
2. **Test**: Run tests to ensure no breakage
3. **Commit**:
   ```bash
   git add .
   git commit -m "style: format code with SwiftFormat"
   ```

---

### 📋 SwiftFormat Rules Applied

#### Code Style Rules
- ✅ `redundantSelf`: Insert `self.` for clarity
- ✅ `indent`: 4 spaces indentation
- ✅ `trailingCommas`: Add trailing commas in collections
- ✅ `sortedImports`: Sort import statements
- ✅ `wrapArguments`: Wrap long argument lists

#### Redundancy Rules
- ✅ `redundantReturn`: Remove unnecessary `return`
- ✅ `redundantParens`: Remove unnecessary parentheses
- ✅ `redundantNilInit`: Remove `= nil` for optionals
- ✅ `redundantType`: Remove redundant type annotations

#### Organization Rules
- ✅ `importgrouping`: Group testable imports at bottom
- ✅ `extensionacl`: Apply access control to extensions

---

### ⚠️ Manual Review Required

Some patterns require manual review:

#### Long Lines (>150 chars)
**Location**: ProfileViewModel.swift:67
```swift
// This line exceeds 150 characters and should be manually wrapped
let result = try await ProfileEndpoints.updateProfile(userId: userId, name: name, email: email, phone: phone, address: address).perform()
```

**Suggested Fix**:
```swift
let result = try await ProfileEndpoints.updateProfile(
    userId: userId,
    name: name,
    email: email,
    phone: phone,
    address: address
).perform()
```

---

### 🔧 Pre-commit Hook

To auto-format on commit, add to `.git/hooks/pre-commit`:

```bash
#!/bin/sh

# SwiftFormat pre-commit hook
FILES=$(git diff --cached --name-only --diff-filter=ACM | grep ".swift$")

if [ -n "$FILES" ]; then
    echo "Running SwiftFormat on staged files..."
    echo "$FILES" | xargs swiftformat
    echo "$FILES" | xargs git add
    echo "✅ SwiftFormat completed"
fi
```

Make executable:
```bash
chmod +x .git/hooks/pre-commit
```

---

### 📚 Resources

- [SwiftFormat Documentation](https://github.com/nicklockwood/SwiftFormat)
- [SwiftFormat Rules](https://github.com/nicklockwood/SwiftFormat/blob/main/Rules.md)
- [Project Style Guide](link-to-internal-docs)
```

### 6. Common Formatting Issues

#### Issue 1: Trailing commas in function calls

**Before**:
```swift
navigationManager.navigateTo(
    .profile(
        userId: 123,
        tab: .posts
    )
)
```

**After**:
```swift
navigationManager.navigateTo(
    .profile(
        userId: 123,
        tab: .posts,
    ),
)
```

#### Issue 2: Redundant self

**Before**:
```swift
func update() {
    items = newItems
    isLoading = false
}
```

**After**:
```swift
func update() {
    self.items = newItems
    self.isLoading = false
}
```

#### Issue 3: Import sorting

**Before**:
```swift
import SwiftUI
import Foundation
import Combine
```

**After**:
```swift
import Combine
import Foundation
import SwiftUI
```

### 7. Verification

Après formatting, vérifier :

```bash
# Build pour vérifier qu'il n'y a pas d'erreurs
xcodebuild -scheme "Allovoisins" -project Allovoisins.xcodeproj build

# SwiftLint pour vérifier les violations restantes
swiftlint

# Tests
xcodebuild test -scheme "Allovoisins"
```

### 8. Checklist

- [ ] Scope de formatage identifié
- [ ] Configuration SwiftFormat vérifiée
- [ ] Dry-run exécuté pour preview
- [ ] Formatage appliqué
- [ ] Changements reviewés
- [ ] Build successful
- [ ] Tests passent
- [ ] Commit avec message approprié

## Note importante

Le formatage est **cosmétique** et ne devrait **jamais** changer le comportement du code. Toujours tester après formatage !
