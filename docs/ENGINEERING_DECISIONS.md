# Engineering Decisions

## Overview

This document outlines the principal engineering decisions behind the Branson Rose developer portfolio, including implementation rationale, architectural trade-offs, and maintainability considerations.

## 1. React and TypeScript

**Decision:** Use React and TypeScript as the application foundation.

**Rationale:**

- Reusable component architecture.
- Strongly typed application data.
- Compile-time error detection.
- Maintainable application interfaces.
- Established development ecosystem.

**Trade-off:** Additional development tooling compared with a traditional static HTML website.

## 2. Vite Build Architecture

**Decision:** Use Vite for development and production builds.

**Rationale:**

- Fast development feedback.
- Efficient production bundling.
- TypeScript integration.
- Straightforward static deployment.

**Trade-off:** Production assets require a build process before deployment.

## 3. Custom CSS Design System

**Decision:** Implement the Obsidian design system using custom CSS rather than a third-party component framework.

**Rationale:**

- Complete control over visual identity.
- Centralized design tokens.
- Consistent interface styling.
- Reduced reliance on external UI dependencies.
- Flexible responsive layouts.

**Trade-off:** Custom interface styles require direct maintenance.

A fully separated multi-theme architecture remains a potential future improvement.

## 4. Data-Driven Content

**Decision:** Separate application content into strongly typed data registries.

**Rationale:**

- Consistent project and credential structures.
- Reduced component duplication.
- Simplified content updates.
- Clear separation between content and presentation.

**Trade-off:** Additional data modelling is required when introducing new content structures.

## 5. Modular Component Architecture

**Decision:** Separate page sections from reusable interface components.

**Rationale:**

- Clear component responsibilities.
- Improved maintainability.
- Consistent presentation patterns.
- Reduced implementation duplication.

**Trade-off:** Additional files and interfaces compared with a monolithic implementation.

## 6. Localized State Management

**Decision:** Use localized React state and native browser functionality rather than a global state management library.

**Rationale:**

- Limited shared application state.
- Reduced architectural complexity.
- Fewer external dependencies.
- Straightforward interaction management.

**Trade-off:** More complex shared interactions may require reconsideration of this approach in the future.

## 7. Native Browser Functionality

**Decision:** Use native HTML elements for expandable content and document viewing where appropriate.

**Rationale:**

- Established browser interaction behaviour.
- Reduced custom JavaScript requirements.
- Improved keyboard interaction foundations.
- Simplified implementation.

**Trade-off:** Native browser behaviour and presentation may vary between platforms.

## 8. Static Deployment Architecture

**Decision:** Deploy the portfolio as a static frontend through Vercel.

**Rationale:**

- No dedicated backend infrastructure required.
- Simplified deployment and maintenance.
- Efficient static asset delivery.
- GitHub-integrated deployment workflow.

**Trade-off:** Content changes require rebuilding and redeploying the application.

## 9. Optimized Image Assets

**Decision:** Use WebP for project screenshots and portrait imagery.

**Rationale:**

- Reduced image file sizes.
- Efficient browser delivery.
- Suitable visual quality.
- Improved asset management.

Supporting images use lazy loading where appropriate, while explicit dimensions help maintain layout stability.

**Trade-off:** Image conversion introduces an additional asset preparation step.

## 10. Locally Hosted Typography

**Decision:** Bundle Geist and Geist Mono variable fonts locally.

**Rationale:**

- Consistent typography.
- Reduced reliance on external font services.
- Flexible font weights.
- Predictable asset delivery.

**Trade-off:** Font files contribute to the production asset footprint.

## 11. Accessibility-Oriented Development

**Decision:** Incorporate accessibility considerations into component and stylesheet implementation.

**Rationale:**

- Keyboard-accessible interactions.
- Semantic document structure.
- Visible focus indicators.
- Reduced-motion support.
- Responsive interface behaviour.
- Descriptive image and link information.

**Trade-off:** Accessible interactions require additional implementation and validation effort.

Formal accessibility certification has not been conducted.

## 12. Technical Case Study Presentation

**Decision:** Present featured projects through structured engineering case studies rather than screenshots and descriptions alone.

**Rationale:**

- Demonstrate architectural understanding.
- Explain implementation decisions.
- Communicate engineering challenges.
- Present technical accomplishments in context.

**Trade-off:** Technical documentation requires ongoing maintenance as projects evolve.

## 13. Search Engine Optimization

**Decision:** Implement static metadata, structured data, and public discovery assets.

**Rationale:**

- Clear search engine context.
- Consistent social sharing information.
- Explicit canonical URL configuration.
- Improved content discoverability foundations.

**Trade-off:** Metadata must be maintained alongside changes to professional information and branding.

## 14. Security Configuration

**Decision:** Configure production security headers and maintain safe external link practices.

**Rationale:**

- Establish browser security protections.
- Reduce unnecessary browser permissions.
- Restrict unauthorized framing.
- Improve repository configuration hygiene.

**Trade-off:** Security policies require review when introducing additional integrations or application capabilities.

These measures represent practical security precautions rather than a comprehensive security certification.

## 15. Repository Separation

**Decision:** Maintain a private production repository and a separate public technical showcase.

**Rationale:**

- Preserve control over production source code.
- Provide publicly accessible technical documentation.
- Present professional engineering experience.
- Avoid publishing private repository history.

**Trade-off:** Documentation and screenshots must be maintained across separate repositories.

Compiled browser assets remain publicly accessible through the deployed website.

## 16. Development Scope Management

**Decision:** Prioritize functional, maintainable production improvements over unnecessary architectural expansion.

**Rationale:**

- Maintain development momentum.
- Avoid premature optimization.
- Allocate development time toward new projects.
- Preserve a stable production application.

**Deferred improvements:**

- Independent theme configuration files.
- Expanded semantic colour tokens.
- Additional automated testing.
- Formal accessibility auditing.
- Lighthouse benchmarking.
- Further stylesheet refinement.

## Conclusion

The portfolio prioritizes practical engineering, maintainability, professional presentation, and deployment simplicity.

Technical decisions are guided by application requirements rather than unnecessary framework adoption or architectural complexity.

---

Copyright (c) 2026 Branson Rose. All rights reserved.
