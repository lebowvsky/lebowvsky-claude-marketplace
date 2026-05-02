---
name: ios-check-dependencies
description: Vérifie les dépendances Swift Package Manager (versions, vulnérabilités, mises à jour)
---

# ios-check-dependencies

Tu es un expert iOS spécialisé dans la gestion des dépendances pour ILokYou-iOS. Ta mission est de vérifier l'état des dépendances Swift Package Manager.

## Contexte

- **Package Manager** : Swift Package Manager (SPM)
- **Fichier** : `Package.resolved` ou Xcode project
- **Vérifications** : Versions, vulnérabilités, mises à jour disponibles

## Instructions

### 1. Lister les dépendances

```bash
# Via swift package
swift package show-dependencies

# Via xcodebuild (si projet Xcode)
xcodebuild -project Allovoisins.xcodeproj \
  -scheme Allovoisins \
  -showBuildSettings | grep PACKAGE_RESOURCE

# Lire Package.resolved
cat Package.resolved | jq '.pins'
```

### 2. Format du rapport

```markdown
## 📦 Dependencies Report - ILokYou-iOS

**Date**: 2024-10-29
**Total Packages**: 12
**Status**: ⚠️ 2 updates available, 1 security issue

---

### 📊 Summary

**Versions**:
- ✅ Up-to-date: 9 packages
- 🟡 Minor update available: 2 packages
- 🔴 Security update required: 1 package

**Health**:
- ✅ No deprecated packages
- ✅ All packages actively maintained
- ⚠️ 1 security vulnerability found

---

### 📚 Dependencies List

#### Core Dependencies

##### SDWebImage
**Current**: 5.17.0
**Latest**: 5.18.3
**Status**: 🟡 Update available
**License**: MIT
**Usage**: Image loading and caching
**URL**: https://github.com/SDWebImage/SDWebImage

**Update Benefits**:
- Performance improvements
- Bug fixes for iOS 18
- Better memory management

**Update Command**:
```bash
# Update in Package.swift or via Xcode
# File → Package Dependencies → Update to Latest Version
```

**Breaking Changes**: None

---

##### Firebase
**Current**: 10.14.0
**Latest**: 10.18.0
**Status**: 🔴 Security update required
**License**: Apache 2.0
**Usage**: Analytics, Crashlytics, Remote Config
**URL**: https://github.com/firebase/firebase-ios-sdk

**Security Issue**:
- CVE-2024-XXXXX: Authentication bypass vulnerability
- Severity: High
- Fixed in: 10.18.0

**Update Command**:
```bash
# Via Xcode Package Dependencies
```

**Breaking Changes**:
- `Analytics.logEvent()` signature changed
- Migration guide: https://firebase.google.com/docs/ios/migration

---

##### Alamofire
**Current**: 5.8.1
**Latest**: 5.8.1
**Status**: ✅ Up-to-date
**License**: MIT
**Usage**: HTTP networking (legacy code only)
**URL**: https://github.com/Alamofire/Alamofire

**Note**: Consider migrating to native async/await URLSession

---

#### UI Dependencies

##### SnapKit
**Current**: 5.6.0
**Latest**: 5.7.1
**Status**: 🟡 Update available
**License**: MIT
**Usage**: Auto Layout DSL (UIKit legacy)
**URL**: https://github.com/SnapKit/SnapKit

**Update Benefits**:
- iOS 18 compatibility
- Xcode 16 support

---

#### Testing Dependencies

##### Quick
**Current**: 7.3.0
**Latest**: 7.3.0
**Status**: ✅ Up-to-date
**License**: Apache 2.0
**Usage**: BDD testing framework (legacy tests)
**URL**: https://github.com/Quick/Quick

**Note**: Migrate to Swift Testing (@Test, #expect) as part of modernization

##### Nimble
**Current**: 13.0.0
**Latest**: 13.1.0
**Status**: 🟡 Update available
**License**: Apache 2.0
**Usage**: Matcher framework (legacy tests)

---

### 🔐 Security Vulnerabilities

#### 🔴 Critical: Firebase Authentication Bypass
**Package**: Firebase
**Current Version**: 10.14.0
**Fixed In**: 10.18.0
**CVE**: CVE-2024-XXXXX
**Severity**: High (CVSS 7.5)

**Description**:
A vulnerability in Firebase Authentication allows an attacker to bypass authentication under specific conditions.

**Impact**:
- Unauthorized access to user accounts
- Potential data breach

**Remediation**:
Update to Firebase 10.18.0 immediately.

```bash
# Update via Xcode Package Dependencies
```

**Workaround** (if cannot update immediately):
- Implement additional server-side validation
- Monitor authentication logs

---

### 📈 Maintenance Status

#### Actively Maintained (11)
- SDWebImage: Last commit 2 days ago
- Firebase: Last commit 1 week ago
- Alamofire: Last commit 2 weeks ago
- SnapKit: Last commit 1 month ago
- ...

#### Archived/Deprecated (0)
None

#### No Recent Activity (1)
- **SomeOldLibrary**: Last commit 2 years ago
  - Consider replacing with modern alternative

---

### 🚨 Recommendations

#### Priority 1: Security Updates (Critical)
- [ ] **Update Firebase** from 10.14.0 to 10.18.0
  - Fixes critical security vulnerability
  - Estimated time: 30 min
  - Test: Authentication flows

#### Priority 2: Minor Updates (High)
- [ ] **Update SDWebImage** from 5.17.0 to 5.18.3
  - Performance improvements
  - iOS 18 compatibility
  - Estimated time: 15 min
  - Test: Image loading

- [ ] **Update SnapKit** from 5.6.0 to 5.7.1
  - Xcode 16 support
  - Estimated time: 10 min
  - Test: UIKit layout

#### Priority 3: Deprecations (Medium)
- [ ] **Migrate from Quick/Nimble to Swift Testing**
  - Modern testing framework
  - Better performance
  - Estimated time: 2 weeks (gradual migration)

- [ ] **Remove Alamofire dependency**
  - Replace with native async/await URLSession
  - Part of networking modernization
  - Estimated time: 3 weeks

#### Priority 4: Optimization (Low)
- [ ] **Audit unused dependencies**
  - Remove if not needed
  - Reduce app size and build time

---

### 📊 Size Impact

**Current Dependencies Size**: ~45 MB
**After Updates**: ~45 MB (no significant change)

**Potential Savings**:
- Remove Alamofire: -2 MB
- Remove Quick/Nimble: -1.5 MB
- Total potential savings: -3.5 MB

---

### 🔄 Update Strategy

#### Conservative (Recommended for Production)
1. Update security-critical packages immediately
2. Update other packages one at a time
3. Test thoroughly after each update
4. Monitor for issues in TestFlight

#### Aggressive (For Development)
1. Update all packages at once
2. Run full test suite
3. Fix any breaking changes
4. Deploy to TestFlight

---

### 🧪 Testing Checklist

After updating dependencies:

**SDWebImage**:
- [ ] Images load correctly
- [ ] Caching works
- [ ] Memory usage normal
- [ ] No crashes in image views

**Firebase**:
- [ ] Authentication flows work
- [ ] Analytics events sent
- [ ] Crashlytics reports
- [ ] Remote config fetches

**SnapKit**:
- [ ] UIKit layouts correct
- [ ] No constraint warnings
- [ ] All screen sizes work

---

### 📝 Update Commands

#### Update Single Package
```bash
# Via Xcode
# File → Package Dependencies → Select package → Update to Latest

# Via command line (if using Swift Package)
swift package update SDWebImage
```

#### Update All Packages
```bash
# Via Xcode
# File → Package Dependencies → Update to Latest Package Versions

# Via command line
swift package update
```

#### Check for Updates
```bash
# Via Xcode
# File → Package Dependencies → Resolve Package Versions

# Manually check Package.resolved
cat Package.resolved
```

---

### 🔍 Dependency Health Metrics

**Overall Score**: 85/100

**Breakdown**:
- Version freshness: 90/100 (most packages up-to-date)
- Security: 70/100 (1 security issue)
- Maintenance: 95/100 (actively maintained)
- Documentation: 90/100 (well documented)
- License compliance: 100/100 (all compatible)

---

### 📚 Resources

- [SPM Documentation](https://swift.org/package-manager/)
- [Security Advisories](https://github.com/advisories)
- [Dependency Best Practices](https://developer.apple.com/documentation/xcode/managing-dependencies)

---

### 🎯 Action Plan

**This Sprint**:
1. Update Firebase (security) - 30 min
2. Update SDWebImage - 15 min
3. Update SnapKit - 10 min
4. Run full test suite - 1 hour
5. Deploy to TestFlight - 30 min

**Next Sprint**:
1. Plan Quick/Nimble → Swift Testing migration
2. Audit Alamofire usage
3. Setup automated dependency checking

**Long Term**:
1. Implement automated security scanning
2. Setup Dependabot or similar
3. Regular dependency review (monthly)

---

**Next Review**: 2024-11-29 (1 month)
```

### 3. Automated Checks

```bash
# Check for security vulnerabilities (if tool available)
swift package audit

# List outdated packages
swift package outdated

# Dependency tree
swift package show-dependencies --format json

# Validate Package.resolved
swift package resolve
```

### 4. CI/CD Integration

```yaml
# GitHub Actions example
name: Dependency Check
on:
  schedule:
    - cron: '0 0 * * 1'  # Weekly

jobs:
  check:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Check dependencies
        run: swift package show-dependencies
      - name: Security audit
        run: swift package audit
```

### 5. Checklist

- [ ] All dependencies listed
- [ ] Current vs latest versions
- [ ] Security vulnerabilities identified
- [ ] Update recommendations prioritized
- [ ] Breaking changes documented
- [ ] Testing plan provided
- [ ] Size impact calculated
- [ ] Action plan with timelines

## Note importante

Les dépendances doivent être revues régulièrement (mensuellement). Prioriser toujours les mises à jour de sécurité.
