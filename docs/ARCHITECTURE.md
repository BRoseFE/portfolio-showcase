# Application Architecture

## 1. Overview

The Branson Rose developer portfolio is a client-side React application built with TypeScript, Vite, and a custom CSS design system.

The architecture prioritizes maintainability, separation of concerns, reusable components, strongly typed data, and efficient static deployment.

## 2. Architecture Diagram

```mermaid
flowchart TD
    A[Browser] --> B[React Application]
    B --> C[Page Sections]
    C --> D[Reusable UI Components]
    C --> E[Typed Data Registries]
    D --> E
    E --> F[TypeScript Data Models]
    D --> G[Static Assets]
    C --> H[Obsidian Design System]
    D --> H
    B --> I[Vercel Analytics]
```

## 3. Technology Stack

| Layer           | Technology           |
| --------------- | -------------------- |
| Application     | React 19             |
| Language        | TypeScript           |
| Build tooling   | Vite                 |
| Styling         | Custom CSS           |
| Typography      | Geist and Geist Mono |
| Static analysis | ESLint               |
| Hosting         | Vercel               |
| Analytics       | Vercel Analytics     |
| Version control | Git and GitHub       |

## 4. Production Directory Structure

The following simplified structure represents the private production application.

```text
portfolio/
├── public/
│   ├── headshot.webp
│   ├── favicon.svg
│   ├── favicon.ico
│   ├── apple-touch-icon.png
│   ├── og-preview.jpg
│   ├── robots.txt
│   └── sitemap.xml
├── src/
│   ├── assets/
│   │   ├── certificates/
│   │   ├── resume/
│   │   ├── screenshots/
│   │   └── textures/
│   ├── components/
│   │   ├── ui/
│   │   ├── About.tsx
│   │   ├── Certifications.tsx
│   │   ├── Contact.tsx
│   │   ├── Footer.tsx
│   │   ├── Header.tsx
│   │   ├── Hero.tsx
│   │   ├── Projects.tsx
│   │   └── Skills.tsx
│   ├── data/
│   │   ├── caseStudies.ts
│   │   ├── certifications.ts
│   │   ├── projectImages.ts
│   │   ├── projects.ts
│   │   └── skills.ts
│   ├── types/
│   │   ├── caseStudy.ts
│   │   ├── certification.ts
│   │   ├── project.ts
│   │   └── skill.ts
│   ├── App.tsx
│   ├── index.css
│   └── main.tsx
├── index.html
├── package.json
├── package-lock.json
├── vercel.json
├── README.md
└── LICENSE
```

## 5. Application Composition

The application is organized into independent page sections.

| Component      | Responsibility                                     |
| -------------- | -------------------------------------------------- |
| Header         | Primary navigation and mobile menu                 |
| Hero           | Professional introduction and primary actions      |
| Projects       | Featured and supporting project presentations      |
| About          | Professional background and development experience |
| Skills         | Categorized technical capabilities                 |
| Certifications | Professional credentials and document access       |
| Contact        | Professional contact information                   |
| Footer         | Supporting navigation and external links           |

Each section is responsible for its own presentation while sharing reusable interface components and design tokens.

## 6. Reusable Component Architecture

Reusable components encapsulate common interface patterns.

| Component             | Responsibility                       |
| --------------------- | ------------------------------------ |
| SectionHeading        | Consistent section headings          |
| ProjectCard           | Project information and presentation |
| ProjectGallery        | Responsive screenshot galleries      |
| ProjectCaseStudy      | Expandable technical case studies    |
| CaseStudyArchitecture | Architecture visualization           |
| CaseStudyChallenge    | Engineering challenge presentation   |
| CertificationCard     | Professional credential presentation |
| CertificateViewer     | PDF document viewing                 |
| SkillCard             | Technical skill categorization       |

This structure reduces duplication and separates page composition from individual interface responsibilities.

## 7. Data Architecture

Application content is maintained through strongly typed data registries rather than being embedded directly throughout presentation components.

```mermaid
flowchart LR
    A[TypeScript Models] --> B[Data Registries]
    B --> C[Page Sections]
    C --> D[Reusable Components]
    D --> E[Rendered Interface]
```

### Data Registries

| Registry          | Responsibility                                        |
| ----------------- | ----------------------------------------------------- |
| projects.ts       | Project descriptions, technologies, links, and status |
| projectImages.ts  | Screenshot references and image metadata              |
| caseStudies.ts    | Technical architecture and engineering documentation  |
| certifications.ts | Credential metadata and document references           |
| skills.ts         | Categorized technical capabilities                    |

### Benefits

- Consistent application data structures.
- Compile-time type validation.
- Reduced presentation duplication.
- Simplified content maintenance.
- Clear separation between content and interface logic.

## 8. State Management

The application uses localized React state for interactive functionality.

Stateful features include:

- Mobile navigation.
- Screenshot gallery visibility.
- Credential document viewing.
- Interactive component behaviour.

Native HTML elements are used for expandable content where appropriate.

A global state management library is not required because the application does not contain complex shared application state.

## 9. Design System

The application uses a custom visual identity named Obsidian.

The design system is implemented through CSS custom properties and reusable component styles.

### Design Foundations

- Monochromatic dark backgrounds.
- Layered interface surfaces.
- Restrained silver accents.
- Consistent typography.
- Shared spacing and sizing conventions.
- Reusable border and shadow styles.
- Responsive layout rules.
- Accessible focus indicators.

The current implementation centralizes core design tokens within the main stylesheet.

A fully separated multi-theme architecture is reserved for future development.

## 10. Responsive Architecture

Responsive layouts are implemented using CSS Grid, Flexbox, fluid sizing, and media queries.

The application adapts its navigation, project presentations, galleries, credentials, typography, and spacing across desktop, tablet, and mobile viewport sizes.

The responsive architecture does not require separate device-specific application implementations.

## 11. Accessibility Architecture

Accessibility-oriented implementation includes:

- Semantic HTML landmarks.
- Structured heading hierarchy.
- Descriptive image alternative text.
- Keyboard-accessible navigation.
- Visible focus indicators.
- Skip navigation.
- Native expandable content.
- Native dialog-based document viewing.
- Reduced-motion preferences.
- Forced-colour support.
- Descriptive external link labels.

These features support accessible interaction without constituting formal accessibility certification.

## 12. Asset Architecture

Static assets are organized according to their application responsibilities.

### Image Assets

- WebP project screenshots.
- Optimized WebP headshot.
- Explicit image dimensions.
- Lazy-loaded supporting imagery.
- Descriptive image metadata.

### Document Assets

Professional credentials and resume documents are delivered as PDF files.

The credential viewer provides an integrated document viewing experience with options to access the original document.

### Typography

Geist and Geist Mono variable fonts are bundled locally through Fontsource packages, avoiding reliance on external font delivery services.

## 13. Performance Architecture

Performance-conscious implementation includes:

- Vite production bundling.
- Optimized image formats.
- Local variable fonts.
- Explicit image dimensions.
- Lazy-loaded supporting images.
- Conditional screenshot gallery rendering.
- Removal of obsolete production assets.

Performance decisions prioritize practical improvements without introducing unnecessary architectural complexity.

Formal Lighthouse benchmarking remains a future validation task.

## 14. SEO Architecture

Search engine optimization is implemented through static document metadata and public discovery assets.

The application includes:

- Descriptive page title and metadata.
- Canonical URL.
- Open Graph metadata.
- Social sharing metadata.
- JSON-LD structured data.
- XML sitemap.
- Robots.txt configuration.

## 15. Security Architecture

The application is primarily a static frontend and does not require a dedicated backend, authentication service, or database.

Security-oriented measures include:

- Production HTTP security header configuration.
- Safe external link handling.
- Dependency vulnerability auditing.
- Environment configuration exclusions.
- Private production source repository.
- Separate public technical showcase.

The production website and its delivered browser assets remain publicly accessible.

## 16. Deployment Architecture

```mermaid
flowchart TD
    A[Local Development] --> B[Git Commit]
    B --> C[Private GitHub Repository]
    C --> D[Vercel Build Pipeline]
    D --> E[Static Production Assets]
    E --> F[Vercel Hosting]
    F --> G[bransonrose.dev]
    G --> H[Vercel Analytics]
```

The production application is built using TypeScript and Vite and deployed through the GitHub integration with Vercel.

The public showcase repository is maintained separately and is not responsible for production deployment.

## 17. Repository Architecture

| Repository         | Visibility | Responsibility                          |
| ------------------ | ---------- | --------------------------------------- |
| portfolio          | Private    | Production application and source code  |
| portfolio-showcase | Public     | Technical documentation and screenshots |

This separation provides professional visibility into the application architecture while maintaining control over the production source repository.

## 18. Future Improvements

Potential future improvements include:

- Independent theme configuration files.
- Expanded semantic colour tokens.
- Additional automated testing.
- Formal accessibility auditing.
- Lighthouse performance benchmarking.
- Continued component and stylesheet refinement.

These improvements are intentionally deferred and are not required for the current production application.

## 19. Conclusion

The portfolio architecture balances maintainability, presentation quality, accessibility, performance, and deployment simplicity.

Its modular components, typed data registries, reusable design patterns, and static deployment architecture provide a practical foundation for continued professional development.

---

Copyright (c) 2026 Branson Rose. All rights reserved.
