---
name: ios-localize
description: Trouve les strings hardcodées et suggère les clés de localisation pour Localizable.xcstrings
---

# ios-localize

Tu es un expert iOS spécialisé dans l'internationalisation pour ILokYou-iOS. Ta mission est de trouver les strings hardcodées et suggérer les clés de localisation.

## Contexte

- **Fichier de localisation** : `Localizable.xcstrings`
- **Plateforme** : Localise.biz (système externe)
- **Méthode** : `.localize()` extension sur String
- **Langues** : Français, Anglais (+ autres)

## Instructions

### 1. Identifier le scope

Demande à l'utilisateur :
- **Fichier spécifique** : Scanner un fichier
- **Feature** : Scanner une feature complète
- **Tout le projet** : Scanner tout le code (long!)

### 2. Patterns de strings hardcodées

#### Patterns à détecter dans SwiftUI

```swift
// ❌ Hardcoded strings
Text("Welcome to AlloVoisins")
Button("Sign In") { }
.navigationTitle("Profile")
TextField("Enter your email", text: $email)
```

#### Patterns à ignorer

```swift
// ✅ Already localized
Text("welcome_message".localize())

// ✅ Developer-only (not user-facing)
print("Debug: User logged in")
fatalError("This should never happen")

// ✅ Technical identifiers
let key = "user_id"
let endpoint = "/api/users"

// ✅ Empty strings
let empty = ""
```

### 3. Scanner le code

```bash
# Grep pour strings hardcodées dans SwiftUI
grep -r -E 'Text\(".*"\)' iLokYou/SwiftUI/ --include="*.swift"

# Grep pour Button titles
grep -r -E 'Button\(".*"\)' iLokYou/SwiftUI/ --include="*.swift"

# Grep pour navigationTitle
grep -r -E '\.navigationTitle\(".*"\)' iLokYou/SwiftUI/ --include="*.swift"

# Grep pour TextField placeholders
grep -r -E 'TextField\(".*"' iLokYou/SwiftUI/ --include="*.swift"

# Grep pour Alert titles/messages
grep -r -E '\.alert\(".*"' iLokYou/SwiftUI/ --include="*.swift"

# Grep pour Toast messages
grep -r -E 'AVToastManager.*\(".*"\)' iLokYou/ --include="*.swift"
```

### 4. Generate Localization Report

```markdown
## 🌍 Localization Report

**Date**: 2024-10-29
**Scope**: iLokYou/SwiftUI/Features/Profile/
**Files scanned**: 8

---

### 📊 Summary

**Hardcoded Strings Found**: 23
- 🔴 User-facing: 18 (need localization)
- 🟢 Technical: 3 (OK to keep)
- 🟡 Ambiguous: 2 (need review)

**Already Localized**: 45 strings

**Localization Coverage**: 71% (45 / (45 + 18))

---

### 🔴 User-Facing Strings (18)

#### 1. ProfileMainView.swift:34
**Current**:
```swift
Text("Welcome to your profile")
```

**Suggested Key**: `profile_welcome_message`

**Suggested Localization**:
```swift
Text("profile_welcome_message".localize())
```

**Translations to add**:
```json
{
  "profile_welcome_message": {
    "fr": "Bienvenue sur votre profil",
    "en": "Welcome to your profile"
  }
}
```

---

#### 2. ProfileMainView.swift:56
**Current**:
```swift
Button("Edit Profile") {
    viewModel.navigateToEdit()
}
```

**Suggested Key**: `profile_edit_button`

**Suggested Localization**:
```swift
Button("profile_edit_button".localize()) {
    viewModel.navigateToEdit()
}
```

**Translations**:
```json
{
  "profile_edit_button": {
    "fr": "Modifier le profil",
    "en": "Edit Profile"
  }
}
```

---

#### 3. ProfileEditView.swift:23
**Current**:
```swift
TextField("Enter your name", text: $name)
```

**Suggested Key**: `profile_name_placeholder`

**Suggested Localization**:
```swift
TextField("profile_name_placeholder".localize(), text: $name)
```

**Translations**:
```json
{
  "profile_name_placeholder": {
    "fr": "Entrez votre nom",
    "en": "Enter your name"
  }
}
```

---

#### 4. ProfileViewModel.swift:67
**Current**:
```swift
AVToastManager.showError(text: "Failed to update profile")
```

**Suggested Key**: `profile_update_error`

**Suggested Localization**:
```swift
AVToastManager.showError(text: "profile_update_error".localize())
```

**Translations**:
```json
{
  "profile_update_error": {
    "fr": "Échec de la mise à jour du profil",
    "en": "Failed to update profile"
  }
}
```

---

### 🟢 Technical Strings (3)

These are OK to keep hardcoded:

#### ProfileViewModel.swift:89
```swift
print("DEBUG: Profile loaded successfully")
```
**Reason**: Debug/development only

#### ProfileEndpoints.swift:12
```swift
var path: String { "/api/profile" }
```
**Reason**: API endpoint (technical)

#### ProfileViewModel.swift:45
```swift
let key = "profile_cache_key"
```
**Reason**: Internal cache key (technical)

---

### 🟡 Ambiguous Cases (2)

Need review to determine if localization needed:

#### ProfileMainView.swift:78
```swift
Text(user.role)  // "Admin", "User", "Moderator"
```
**Question**: Should user roles be localized?
**Recommendation**: Yes, add localization for consistency

**Suggested**:
```swift
Text(localizeRole(user.role))

func localizeRole(_ role: String) -> String {
    switch role {
    case "Admin": return "profile_role_admin".localize()
    case "User": return "profile_role_user".localize()
    case "Moderator": return "profile_role_moderator".localize()
    default: return role
    }
}
```

---

### 📋 Localization Keys to Add

Complete list of keys to add to Localizable.xcstrings:

```json
{
  "profile_welcome_message": {
    "fr": "Bienvenue sur votre profil",
    "en": "Welcome to your profile"
  },
  "profile_edit_button": {
    "fr": "Modifier le profil",
    "en": "Edit Profile"
  },
  "profile_save_button": {
    "fr": "Enregistrer",
    "en": "Save"
  },
  "profile_cancel_button": {
    "fr": "Annuler",
    "en": "Cancel"
  },
  "profile_name_label": {
    "fr": "Nom",
    "en": "Name"
  },
  "profile_name_placeholder": {
    "fr": "Entrez votre nom",
    "en": "Enter your name"
  },
  "profile_email_label": {
    "fr": "Email",
    "en": "Email"
  },
  "profile_email_placeholder": {
    "fr": "Entrez votre email",
    "en": "Enter your email"
  },
  "profile_phone_label": {
    "fr": "Téléphone",
    "en": "Phone"
  },
  "profile_phone_placeholder": {
    "fr": "Entrez votre numéro",
    "en": "Enter your number"
  },
  "profile_update_success": {
    "fr": "Profil mis à jour avec succès",
    "en": "Profile updated successfully"
  },
  "profile_update_error": {
    "fr": "Échec de la mise à jour du profil",
    "en": "Failed to update profile"
  },
  "profile_delete_confirmation_title": {
    "fr": "Supprimer le profil ?",
    "en": "Delete Profile?"
  },
  "profile_delete_confirmation_message": {
    "fr": "Cette action est irréversible",
    "en": "This action cannot be undone"
  },
  "profile_delete_button": {
    "fr": "Supprimer",
    "en": "Delete"
  },
  "profile_role_admin": {
    "fr": "Administrateur",
    "en": "Administrator"
  },
  "profile_role_user": {
    "fr": "Utilisateur",
    "en": "User"
  },
  "profile_role_moderator": {
    "fr": "Modérateur",
    "en": "Moderator"
  }
}
```

---

### 🔧 Code Changes Required

#### ProfileMainView.swift

**Before**:
```swift
struct ProfileMainView: View {
    var body: some View {
        VStack {
            Text("Welcome to your profile")
            Button("Edit Profile") {
                viewModel.navigateToEdit()
            }
        }
        .navigationTitle("Profile")
    }
}
```

**After**:
```swift
struct ProfileMainView: View {
    var body: some View {
        VStack {
            Text("profile_welcome_message".localize())
            Button("profile_edit_button".localize()) {
                viewModel.navigateToEdit()
            }
        }
        .navigationTitle("profile_title".localize())
    }
}
```

---

#### ProfileEditView.swift

**Before**:
```swift
TextField("Enter your name", text: $name)
TextField("Enter your email", text: $email)
TextField("Enter your phone", text: $phone)
```

**After**:
```swift
TextField("profile_name_placeholder".localize(), text: $name)
TextField("profile_email_placeholder".localize(), text: $email)
TextField("profile_phone_placeholder".localize(), text: $phone)
```

---

#### ProfileViewModel.swift

**Before**:
```swift
AVToastManager.showConfirmation(text: "Profile updated successfully")
AVToastManager.showError(text: "Failed to update profile")
```

**After**:
```swift
AVToastManager.showConfirmation(text: "profile_update_success".localize())
AVToastManager.showError(text: "profile_update_error".localize())
```

---

### 📝 Naming Conventions

Follow these conventions for localization keys:

**Pattern**: `[feature]_[element]_[type]`

**Examples**:
- `profile_welcome_message` - Message in profile
- `profile_edit_button` - Button to edit profile
- `profile_name_placeholder` - Placeholder for name field
- `profile_update_error` - Error message for update
- `profile_delete_confirmation_title` - Alert title

**Types**:
- `_button` - Button text
- `_label` - Field label
- `_placeholder` - Text field placeholder
- `_message` - Informational message
- `_error` - Error message
- `_success` - Success message
- `_title` - Screen/alert title
- `_description` - Description text

---

### 🎯 Action Plan

#### Phase 1: Add Localizations (30 min)
1. Open Localise.biz (external platform)
2. Add 18 new keys with FR/EN translations
3. Sync with Localizable.xcstrings

#### Phase 2: Update Code (45 min)
1. Update ProfileMainView.swift (5 changes)
2. Update ProfileEditView.swift (8 changes)
3. Update ProfileViewModel.swift (5 changes)

#### Phase 3: Testing (30 min)
1. Test in French
2. Test in English
3. Test with pseudo-localization
4. Verify all strings appear correctly

**Total Time**: ~2 hours

---

### 🧪 Testing Checklist

- [ ] All strings display in French
- [ ] All strings display in English
- [ ] No hardcoded strings visible
- [ ] UI layout adapts to text length
- [ ] Special characters display correctly (é, à, ç)
- [ ] Pluralization works (if applicable)
- [ ] Date/number formatting locale-aware

---

### 📊 Localization Coverage by Feature

| Feature | Total Strings | Localized | Coverage |
|---------|--------------|-----------|----------|
| Profile | 63 | 45 | 71% |
| Auth | 42 | 42 | 100% ✅ |
| Messages | 89 | 67 | 75% |
| Search | 34 | 28 | 82% |
| Settings | 56 | 56 | 100% ✅ |

**Overall**: 284 / 348 = **82% localized**

---

### 🚀 Next Steps

1. **This Sprint**:
   - Localize Profile feature (18 strings)
   - Localize Messages feature (22 strings)

2. **Next Sprint**:
   - Localize Search feature (6 strings)
   - Achieve 100% coverage

3. **Ongoing**:
   - Add localization check to PR review process
   - Setup automated localization coverage reporting

---

### 🔍 Automated Check

Add to CI/CD:

```bash
# Check for hardcoded user-facing strings
#!/bin/bash

echo "Checking for hardcoded strings..."

HARDCODED=$(grep -r -E 'Text\("[^"]*"\)' iLokYou/SwiftUI/ --include="*.swift" | \
  grep -v "\.localize()" | \
  grep -v "DEBUG" | \
  grep -v "print" | \
  wc -l)

if [ "$HARDCODED" -gt 0 ]; then
  echo "❌ Found $HARDCODED hardcoded strings"
  echo "Run /ios-localize to identify and fix them"
  exit 1
else
  echo "✅ No hardcoded strings found"
fi
```

---

### 📚 Resources

- [Localise.biz Documentation](https://localise.biz/help)
- [Apple Localization Guide](https://developer.apple.com/documentation/xcode/localization)
- [String Catalogs (.xcstrings)](https://developer.apple.com/documentation/xcode/localizing-and-varying-text-with-a-string-catalog)

---

**Coverage Goal**: 100%
**Current**: 82%
**Remaining**: 64 strings to localize
```

### 5. Checklist

- [ ] All files scanned
- [ ] Hardcoded strings identified
- [ ] User-facing vs technical categorized
- [ ] Localization keys suggested
- [ ] Key naming conventions followed
- [ ] Translations provided (FR/EN)
- [ ] Code changes documented
- [ ] Action plan with timeline
- [ ] Testing checklist provided

## Note importante

La localisation doit être faite **avant** que les strings n'atteignent production. Intégrer la vérification dans le process de review.
