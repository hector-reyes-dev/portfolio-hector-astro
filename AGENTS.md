# AGENTS.md

This guide is for agentic coding assistants working in this repo.
Keep changes focused, avoid unrelated edits, and follow existing Astro + Tailwind
patterns already used in the codebase.

Saludo importante para: Nataly.

## Project Overview
- Framework: Astro 5 + React (islands) + Tailwind CSS
- Language: TypeScript (strict config) + Astro templates
- Styling: Tailwind utility classes + global CSS variables in `src/styles/global.css`
- Content: Astro Content Collections in `src/content`
- Deployment: Netlify adapter (see `astro.config.mjs`)

## Required Local Setup
- Node + pnpm (packageManager: `pnpm@9`)
- Install dependencies: `pnpm install`

## Commands (Build, Dev, Preview)
- Dev server: `pnpm run dev`
- Build: `pnpm run build`
- Preview: `pnpm run preview`
- Astro CLI (direct): `pnpm run astro`

## Linting / Formatting
- No lint script configured in `package.json`.
- No Prettier or ESLint config detected.
- Follow existing formatting in each file.
- If you add linting or formatting, update this file accordingly.

## Tests
- No test runner or test scripts configured.
- No single-test command is available yet.
- If tests are added, document:
  - how to run all tests
  - how to run a single test
  - how to run tests in watch mode

## Repository Rules
- Cursor rules: none found in `.cursor/rules/` or `.cursorrules`.
- Copilot rules: none found in `.github/copilot-instructions.md`.

## Coding Conventions

### General
- Prefer TypeScript over JavaScript for new logic.
- Keep components small and composable; follow the atomic structure.
- Keep Spanish copy consistent where the UI is already Spanish.
- Avoid introducing new dependencies without a clear need.
- Favor readable code over clever code; align with existing patterns.

### Imports
- Use path aliases from `tsconfig.json` where appropriate:
  - `@components/*`, `@atoms/*`, `@molecules/*`, `@organisms/*`, `@layouts/*`
  - `@features/*`, `@lib/*`, `@constants/*`, `@styles/*`, `@assets/*`
- Group imports by type:
  1) external packages
  2) internal modules (aliases)
  3) relative paths
- Use `type` imports for type-only symbols when it improves clarity.
- Keep import order stable; avoid reordering if you are not touching a file.

### Formatting
- Use double quotes for strings, matching existing files.
- Keep line length readable; wrap long JSX/HTML props like current components do.
- Use trailing commas where already present in surrounding code.
- In `.astro` files, prefer `class` attributes (not `className`).
- Keep Tailwind class lists readable; group related utilities (layout, spacing, color).

### TypeScript and Types
- Prefer explicit types for props and exported functions.
- In React components, use typed props and `React.FC` only if already used nearby.
- Use union types for constrained values (example: `type Theme = "light" | "dark" | null`).
- Avoid `any` unless it is already used in that area and is truly unavoidable.
- Prefer `const` and immutable data; avoid mutating props or shared state.

### Astro Components
- Use the frontmatter block for imports and local helpers.
- Define `interface Props` in `.astro` components when props are required.
- Destructure `Astro.props` once and pass props directly to child components.
- Keep HTML/JSX clean: avoid unnecessary wrappers and inline logic.
- Use content collections for blog/projects data when possible.

### React Components (TSX)
- Prefer functional components with hooks.
- Keep state minimal; derive values when possible.
- Use `useEffect` only for side effects (DOM, timers, storage).
- Clean up side effects (intervals, timeouts) properly.
- Avoid side effects during render; guard against missing props.

### Styling
- Prefer Tailwind utility classes for layout, spacing, and typography.
- Use CSS variables in `src/styles/global.css` for theme colors.
- For dark mode, rely on the `dark` class on `document.documentElement`.
- Avoid inline styles unless a value is dynamic and not reasonable in Tailwind.

### Accessibility
- Provide `aria-label` for icon-only buttons (see theme toggle).
- Keep headings in a logical order; avoid skipping levels.
- Use semantic elements (`main`, `section`, `nav`, `footer`) before divs.
- Ensure interactive elements are keyboard accessible.

### Performance
- Prefer static content in Astro when interactivity is not required.
- Lazy-load images where appropriate and keep dimensions explicit.
- Avoid large client-side bundles; keep React islands focused.

### Assets and Media
- Keep images in `src/assets` and use relative or aliased imports.
- Use consistent sizing and aspect ratios for project imagery.
- Prefer SVG icons in `src/assets/icons` for UI controls.

### Content and SEO
- Keep SEO defaults in `src/constants/seo.ts`.
- Update metadata when adding new pages or collections.
- Use descriptive link text; avoid generic "click here" labels.

### Content Collections
- Content lives in `src/content/*` and is validated by `src/content/config.ts`.
- When adding frontmatter, match the schema (required fields and types).
- For blog posts, keep categories within the enum defined in the schema.

### Naming
- Components: PascalCase (`ProjectGrid`, `ThemeToggle`).
- Files: PascalCase for components (`Hero.astro`, `ThemeToggle.tsx`).
- Functions and variables: camelCase.
- Constants: SCREAMING_SNAKE_CASE when exported as global constants.

### Error Handling
- Prefer early returns for invalid input (see `ProjectImageSwitcher.tsx`).
- Keep user-facing UI stable; avoid throwing errors in components unless necessary.
- For async helpers, let errors bubble only if upstream handles them.
- Validate optional content collection data before rendering.

## Architecture Notes
- Pages live in `src/pages` and map to routes.
- Layouts live in `src/components/layouts`.
- Features live in `src/features` and may contain Astro + React.
- Shared utilities live in `src/lib`.
- Constants live in `src/constants`.

## When Adding New Work
- Match existing patterns before introducing new ones.
- Keep Spanish copy consistent and professional.
- Avoid heavy refactors unless requested.
- Update this file if you add new commands or tooling.
