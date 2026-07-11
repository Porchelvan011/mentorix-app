# Mentorix AI – Native Android App QA & Testing Plan

This document serves as the official testing specification sheet for the **Android Native App Wrapper** codebase (`mentorix-app`). It details the release checks, launcher asset displays, and screen controls.

---

## 1. Functional Testing
Validates native Gradle configurations, SDK targets, and device orientations.

| Test ID | Scenario | Expected Result | Status |
| :--- | :--- | :--- | :--- |
| **APP-FUN-001** | Release compilation build. | Gradle successfully compiles signing-ready release APK/AAB bundle. | [ ] Pending |
| **APP-FUN-002** | APK installation on target device. | App installs and opens clean dashboard login gateway. | [ ] Pending |
| **APP-FUN-003** | Orientation shift handling. | Rotating device updates viewport layout dynamically without crashing. | [ ] Pending |

---

## 2. UI/UX & Native Assets Testing
Validates brand identity elements and icon alignments on Android.

| Test ID | Scenario | Expected Result | Status |
| :--- | :--- | :--- | :--- |
| **APP-UI-001** | Launcher icon display size. | Icon size matches system grid with 28% inset padding. | [ ] Pending |
| **APP-UI-002** | Launcher background blend. | Icon background is solid black (`#000000`) blending with logo. | [ ] Pending |
| **APP-UI-003** | Portrait / Landscape Splash. | Launcher splash logo renders centered in dark and light modes. | [ ] Pending |

---

## 3. Compatibility & Device OS Testing
Validates app behaviors across different Android SDK levels and brands.

| Test ID | Target SDK / Device | Focus | Expected Result | Status |
| :--- | :--- | :--- | :--- | :--- |
| **APP-COMP-001** | Android 14 (API 34) | System permissions | Notification prompts trigger correctly. | [ ] Pending |
| **APP-COMP-002** | Android 11 (API 30) | Legacy rendering | Webview fits screens without black bars. | [ ] Pending |
| **APP-COMP-003** | Samsung / Xiaomi skins | Dark mode syncs | UI theme respects native OS system settings. | [ ] Pending |

---

## 4. Accessibility Testing (Mobile Specific)
Validates mobile accessibility touch parameters and layout scaling.

| Test ID | Criteria | Mobile Standard | Expected Result | Status |
| :--- | :--- | :--- | :--- | :--- |
| **APP-ACC-001** | Touch target size | Min 48 x 48 dp | Buttons have sufficient padding for reliable tapping. | [ ] Pending |
| **APP-ACC-002** | Text scaling | System font size | UI containers auto-resize if system text is set to Large. | [ ] Pending |
| **APP-ACC-003** | TalkBack support | Focus outlines | Screen reader reads tab names and button prompts. | [ ] Pending |

---

## 5. End-to-End (E2E) Testing
Validates native bridge calls.

| Test ID | Scenario | Bridge Check | Expected Result | Status |
| :--- | :--- | :--- | :--- | :--- |
| **APP-E2E-001** | Native webview routing. | Tapping links in webview uses browser or in-app custom tabs. | Ext-links open in default external browser cleanly. | [ ] Pending |
| **APP-E2E-002** | App background sleep. | Putting app in background and resuming after 5 minutes. | App restores state without resetting login session. | [ ] Pending |
