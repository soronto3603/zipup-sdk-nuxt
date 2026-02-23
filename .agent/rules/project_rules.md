---
description: Zipup SDK Nuxt Project Rules
---

# Zipup SDK Nuxt Project Rules

1. **WebView First**: The application is primarily designed to run within RN (React Native) and Flutter WebViews.
2. **Mobile-First**: Design for mobile viewports (e.g., 375px - 430px width). Desktop view is secondary.
3. **SDK Bridge Communication**:
   - All communication with Native must go through the `useBridge` composable.
   - Do not use `window.alert` or `window.confirm`; use native bridge calls for UI interactions.
4. **No External Redirects**: The app must stay within the specific SDK domain.
5. **Aesthetics**: Follow high-end, premium design language (vibrant colors, glassmorphism, micro-animations).
6. **Interface Integrity**: Ensure both RN (PostMessage) and Flutter (JavaScriptChannel) interfaces are supported.
