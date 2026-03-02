# Calendar App

A Flutter calendar application with month, week, and day planning views.

## Setup Instructions

### 1. Prerequisites
- Flutter SDK installed and available in `PATH`
- Dart SDK (bundled with Flutter)
- Androi
- d Studio / Xcode / VS Code (any one development environment)
- A connected device or emulator/simulator

### 2. Install dependencies
```bash
flutter pub get
```

### 3. Run the app
```bash
flutter run
```

## Explanation of Fixes

### Issue 1: Inconsistent Font Size in Month View

**Problem**
Date numbers in the Month view had inconsistent visual sizing/alignment across cells and states.

**Fix implemented**
Increase the font size of day and event name to improve the visual appeal of the app

### Issue 2: Event Name Visibility (Text Cut-Off Issue)

**Problem**
Events displayed on specific dates are getting cut off, and the full event name is not visible.

**Fix implemented**
Added maxLine as 1 and wraped it in Tooltip widget for better visibility. When long pressed
tooltip is visible with full event name.

## Assumptions

No assumptions made