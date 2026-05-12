# Changelog - AdGuard Browser Extension

All notable changes to the AdGuard Browser Extension are documented in this file.

---

## [5.4.2.0] - 2026-05-08

### Status Review
- Chrome MV3 ✅
- Chrome MV2 ✅
- AMO MV2 ✅
- Opera MV2 ✅
- Edge MV2 ✅

### Fixed
- Fixed settings import from other mirror domains #3517

---

## [5.4.1.3] - 2026-05-07

### Overview
This update improves filtering, makes it easier to share settings, and adds helpful pop-ups for better clarity and predictability.

### Filtering: Faster, Stronger, Better
- Custom filters in MV3 can now be updated independently from extension updates
- Fixed issue where extension mistakenly accepted HTML pages as filter lists
- Refined Allowlist to properly handle full URLs copied from browser address bar

### Settings Import: Show, Don't Tell
- Generate URL containing entire extension configuration
- Import settings directly from GitHub Issues
- Share configuration with friends, colleagues, or support team

### Interface Improvements
- Added warning for Opera users about search page access permission
- Added confirmation modal for "Invert allowlist" feature

### Libraries Updated
- @adguard/agtree v4.1.1
- @adguard/tsurlfilter v5.0.1
- @adguard/tswebextension v4.1.1
- Scriptlets v2.4.2

---

## [5.3.0.8] - 2026-02-10

### Overview
This release strengthens the extension's foundation, focusing on speed, reliability, and smooth performance in the new MV3 environment.

### Filtering Engine Startup Optimization
- Engine now initializes 2x faster
- Extension remains stable even after background reinitializations

### Native :has Support
- Utilizes browser's native :has selector when compatible
- Makes filtering more stable and predictable
- Reduces system load

### Libraries Updated
- @adguard/tsurlfilter v4.0.0
- @adguard/tswebextension v4.0.0

---

## [5.2.77] - 2025-09-22

### Major Updates

#### Custom Filters
- Custom filters now supported in MV3 extension
- Utilizes Chrome's new User Scripts API
- Allows adding custom rules not 


cat > CHANGELOG.md << 'EOF'
# Changelog - AdGuard Browser Extension

All notable changes to the AdGuard Browser Extension are documented in this file.

---

## [5.4.2.0] - 2026-05-08

### Status Review
- Chrome MV3 ✅
- Chrome MV2 ✅
- AMO MV2 ✅
- Opera MV2 ✅
- Edge MV2 ✅

### Fixed
- Fixed settings import from other mirror domains #3517

---

## [5.4.1.3] - 2026-05-07

### Overview
This update improves filtering, makes it easier to share settings, and adds helpful pop-ups for better clarity and predictability.

### Filtering: Faster, Stronger, Better
- Custom filters in MV3 can now be updated independently from extension updates
- Fixed issue where extension mistakenly accepted HTML pages as filter lists
- Refined Allowlist to properly handle full URLs copied from browser address bar

### Settings Import: Show, Don't Tell
- Generate URL containing entire extension configuration
- Import settings directly from GitHub Issues
- Share configuration with friends, colleagues, or support team

### Interface Improvements
- Added warning for Opera users about search page access permission
- Added confirmation modal for "Invert allowlist" feature

### Libraries Updated
- @adguard/agtree v4.1.1
- @adguard/tsurlfilter v5.0.1
- @adguard/tswebextension v4.1.1
- Scriptlets v2.4.2

---

## [5.3.0.8] - 2026-02-10

### Overview
This release strengthens the extension's foundation, focusing on speed, reliability, and smooth performance in the new MV3 environment.

### Filtering Engine Startup Optimization
- Engine now initializes 2x faster
- Extension remains stable even after background reinitializations

### Native :has Support
- Utilizes browser's native :has selector when compatible
- Makes filtering more stable and predictable
- Reduces system load

### Libraries Updated
- @adguard/tsurlfilter v4.0.0
- @adguard/tswebextension v4.0.0

---

## [5.2.77] - 2025-09-22

### Major Updates

#### Custom Filters
- Custom filters now supported in MV3 extension
- Utilizes Chrome's new User Scripts API
- Allows adding custom rules not included by default

#### Check for Updates
- Filters now update together with extension in MV3
- Added "Check for updates" button for manual updates
- Improved build process to skip Chrome Web Store review when possible

#### Block Page
- Redesigned block pages in MV2 extension
- Added block pages to MV3 version
- Clearer warning page when $document blocking rule triggered

### Libraries Updated
- @adguard/dnr-rulesets v3.2.0
- @adguard/filters-downloader v2.4.2
- @adguard/scriptlets v2.2.10
- @adguard/tsurlfilter v3.4.6
- @adguard/tswebextension v3.2.11

---

## [5.1.62] - 2025-03-05

### Overview
This update synchronizes MV2 and MV3 extensions to version 5.1, ensuring both versions update simultaneously.

### Major Changes
- MV2 extension updated to v5.1 with MV3 design
- Bug fixes and new features deployed more efficiently to both extensions
- Internal optimizations for Chrome Web Store Quick Review process
- Faster filter updates without waiting for policy review

### Libraries Updated
- @adguard/agtree v3.0.0-alpha.5
- @adguard/scriptlets v2.1.4
- @adguard/tsurlfilter v3.1.0-alpha.8
- @adguard/tswebextension v3.0.0-alpha.1

---

## [5.0.91] - 2024-09-19

### 🎉 Major Milestone: Full MV3 Compatibility

Chrome extension replaced with MV3 version. New users can install from Chrome Web Store.

### Features and Capabilities

#### Statistics Screen
- Similar to AdGuard DNS query log
- URLs categorized by companies and sorted by type
- All data processed on device for maximum privacy

#### Network Rules and Limitations
- Network rules primarily applied by browser
- Cosmetic rules still managed by AdGuard engine

#### Quick Fixes Filter
- New AdGuard Quick Fixes filter introduced
- Uses dynamic rules for real-time adjustments
- Efficient and perfect for smooth MV3 filtering

---

## Version Index

Key versions:

- **2026**: v5.4.x (Current)
- **2025**: v5.1.x - v5.3.x (MV2/MV3 synchronization)
- **2024**: v5.0.x (MV3 migration complete)

---

**Note**: This changelog includes major releases and significant updates. For complete release history, visit [AdGuard Official Releases](https://adguard.com/releases/browser-extension/release.html).
