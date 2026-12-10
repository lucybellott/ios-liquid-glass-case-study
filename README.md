# iOS 26 Liquid Glass Adoption — Tripadvisor

## Overview

As a Software Engineer on Tripadvisor's Native Platform / Core UX team, I independently led the iOS 26 Liquid Glass adoption, from initial investigation and planning through implementation, testing, and release.

The objective was to modernize the app's core UI infrastructure, reduce reliance on legacy custom implementations, and align the user experience with Apple's new native design language.

![Liquid Glass before and after overview](./overview.png)

## My Contributions

- Scoped the migration, defined technical requirements, and broke down the work into actionable engineering tickets.
- Replaced a legacy custom navigation bar used across approximately 134 call sites with native iOS navigation, without requiring changes at individual call sites.
- Modernized shared UI components and standardized bottom sheet presentation.
- Removed thousands of lines of legacy UI code.
- Presented the implementation to the iOS engineering guild.
- Tested and delivered Phase 1 ahead of the SDK deadline.

## Before & After

### Home Screen

Adoption of the native floating tab bar and updated Liquid Glass UI surfaces.

![Home screen comparison](./home-comparison.png)

### Navigation Bar

Migration from custom navigation to native iOS navigation, enabling translucent toolbar controls and more seamless integration with underlying content.

![Hotel details comparison](./hotel-comparison.png)

### Bottom Sheet

Standardization of sheet presentation to align with iOS 26 native styling and behavior.

![Bottom sheet comparison](./sheet-comparison.png)

## Technical Impact

- Reduced technical debt and reliance on custom UI infrastructure.
- Improved maintainability through shared, native implementations.
- Modernized navigation across the app without requiring individual call-site migrations.
- Delivered the first phase of the migration ahead of the SDK deadline.

## Technologies

Swift · SwiftUI · UIKit · iOS 26 · Liquid Glass

---

*This case study documents my engineering contributions to the Tripadvisor iOS app. Screenshots are from released versions of the application. The proprietary source code is not included. Other product and content differences visible in the screenshots are outside the scope of this migration.*
