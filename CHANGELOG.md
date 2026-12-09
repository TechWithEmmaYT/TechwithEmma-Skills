# Changelog

All notable changes to TechWithEmma Skills are documented here.

This project follows [Semantic Versioning](https://semver.org/). Changes that alter a skill's expected behavior are called out explicitly so users can decide when to update.

## [Unreleased]

### Added

- `techwithemma-ui` for building UI from the TechWithEmma UI registry (`@twe`) with only the shadcn CLI, for agents that do not use the MCP server. Covers both the free registry setup and the Pro setup with `TWE_TOKEN`, and warns that the header form of `components.json` breaks every `@twe` command, search included, when the token is unset. Also covers searching one section at a time and the richer `/api/ui-search` index, inspecting with `view` and `--dry-run` before installing, and using Props blocks versus Section blocks. It keeps a page in one style, installs themes and style kits, and gives a table of registry error messages with the next step for each. Tested against the live registry with shadcn 4.24.1.
- `motion-graphics` for producing code-rendered motion videos: launch films, UI-morph loops, showreels, story films and vertical short-form explainers. Runs a cross-platform capability preflight before writing code, always writes a spec, style guide and beat-grid shotlist (approval is skippable, the plan is not), picks the render route once between canvas, Remotion, HyperFrames and Node canvas rigs, captures real product UI and brand values instead of inventing screens, probes MCP servers and `.env` keys before requiring any paid generator, and closes with a defect-driven frame critique and an honest delivery note. Also classifies the job as original, reference-inspired, exact edit or footage-led before planning, ships a twelve-recipe scene-pattern library, and covers editing supplied footage alongside rendering from scratch. Validated by a cold end-to-end run that produced a real 8-second 1080x1920 film, which corrected seven defects: the capture loop now serves the page over localhost because Chrome blocks ES module imports from `file://`, the preflight prefers an already-installed Chrome over a 150 MB Chromium download, loudness is verified with `ebur128` rather than `loudnorm` (whose -24 LUFS default target misreports the file by 10 LU), two-pass normalisation is qualified as unreliable under 20 seconds, spring settle times are re-measured against a 0.5% threshold and gain a Display preset, subframe guidance is stated as measured per-frame displacement, and teaser-length films under 20 seconds get their own structure. Studied against six shipped launch films, which added `signature-devices.md` — typed carets, inline UI chips inside running sentences, word slots, stable caption regions, travelling objects, radial formations, textured dissolves, and the closing line that reframes — and a rhythm rule choosing between dark/light alternation and one committed mood. An unqualified "make a launch video" now defaults to a full 45-75 second film rather than a teaser, and shortening is never silent. The opening, middle and ending are chosen as three separate decisions from a named vocabulary (mark-then-wordmark, triad, word slot, cold open, typed command, striking image, converging tokens; four middles; four endings) and recorded in the spec, rather than following one fixed structure.
- `eve-agent-builder` for adding production Eve agents to Next.js, React, Node.js, and MERN applications with authenticated app tools, approvals, schedules, evals, and `useEveAgent` interfaces.
- Claude Code plugin metadata for installing and discovering the skill collection as a plugin.
- `plan-project` for interviewing users, resolving product and technical ambiguity, and producing a validated specification before implementation planning.
- `nodejs-testing` for risk-focused unit, HTTP integration, real-dependency integration, and API end-to-end testing.
- `nodejs-security` for evidence-backed, read-only-first backend audits and explicitly approved security fixes.
- `nodejs-payments` for Stripe, Polar, or Paddle billing with verified webhooks, idempotency, subscription state, and entitlements.
- `nodejs-organizations` for a framework-neutral Node.js organization domain with memberships, invitations, teams, RBAC, ownership protection, audit events, and tenant isolation.
- `expo-native-builder` for implementing intentional Expo screens and flows with responsive spacing, complete UI states, native accessibility, motion, and gradient guidance.
- `expo-uniwind-theme` for Tailwind CSS v4 semantic tokens, light/dark/system themes, platform selectors, Expo Router navigation colors, fonts, and optional toast feedback.
- `mobile-ui-design` for building a complete mobile screen inventory and an adaptive prompt-only, concept-board, or full-app-board handoff without requiring other skills.
- `plan-database` for concise database diagrams, query-backed indexes, Redis decisions, and trigger-based MVP-to-scale planning.
- `web-ui-design` for planning marketing, authentication, and application surfaces as one web system, with a named macrostructure, reproducible token values, measured spacing and container rules, section headings written as claims, responsive and state coverage, and per-section board prompts.

### Changed

- Updated `techwithemma-ui` for the current registry. Free blocks now install with no `components.json` change because `@twe` is in shadcn's official directory; only Pro needs the token header. Names drop the style word (`hero-waitlist`, `auth-split-login`), blocks install to `components/<name>.tsx` and shared pieces to `components/ui/twe-ui/`. Adds flows (`auth-flow`, `analytics-flow`... with real routes), the six style kits, the Page builder, Zod + shadcn Field forms with React Hook Form and TanStack Form hand-offs, router links, one app layout, splitting big blocks, and a closing next-step suggestion. The catalog lists all 60 categories, the flows and the styles.
- Fixed plan and design document registration across `plan-project`, `mobile-ui-design`, and `web-ui-design`. Pointers were written only to `AGENTS.md`, which Claude Code ignores whenever a `CLAUDE.md` is present, so saved plans and design handoffs were silently invisible to later agents. All three now resolve the instruction file the project actually loads, write an imperative pointer with its trigger instead of a bare link, keep one current entry per document, and avoid writing internal documents into a published `docs/` site.

- Strengthened standalone `expo-native-builder` with automatic onboarding motion guidance, adaptable welcome/paywall patterns, early artwork requests, and motion recipes including a guarded fingerprint hold-to-fill implementation blueprint.
- Added clean personalized plan results and coordinated result/paywall/offer visual phases to `expo-native-builder` and `mobile-ui-design`; design handoffs now specify pledge states and standalone ChatGPT screen prompts, including scroll positions and shared visual values.
- Added flexible welcome-screen composition guidance to `mobile-ui-design` and `expo-native-builder`, covering hero/content proportions, rounded or curved panels, overlapping layers, optional shadows and gradients, and responsive action hierarchy.
- Added a "Search for the control before building it" rule to `expo-native-builder` so pickers, carousels, sheets, sliders, and similar interaction-heavy controls are looked up on npm before being hand-written in JSX, with a package catalogue for wheel and ruler pickers in `motion-native.md`.
- Reworked `fullstack-monorepo-setup` around the standard `eslint-config`, `typescript-config`, and Tailwind `ui` packages; shadcn/ui is now an explicit opt-in, and Expo guidance covers Metro, pnpm installs, native dependency integrity, and app-local EAS Build configuration.
- Fixed `fullstack-monorepo-setup` to use Vite, React, and TypeScript for the admin application instead of leaving the React framework open-ended.
- Added a concise pre-change proposal and explicit confirmation checkpoint to the new Node.js testing, security, payments, and organizations skills.
- Expanded `expo-nativewind-theme` with color and layout-token discovery, a 4-point spacing system, semantic shape/component sizing, and optional Sonner Native toast infrastructure.
- Renamed `expo-nativewind-build` to `expo-native-builder`; it now detects and preserves Uniwind, NativeWind, or StyleSheet instead of assuming Tailwind.
- Added a React Navigation theme bridge to `expo-nativewind-theme` so Expo Router scene backgrounds follow the active NativeWind light or dark palette.
- Added a required full-height, semantic, safe-area-aware screen shell to `expo-native-builder`, with navigator-aware edges and a reusable `Screen` contract.
- Added `react-native-keyboard-controller` guidance for keyboard-aware Expo forms and strengthened semantic token and root-provider requirements across the NativeWind skills.
- Expanded `expo-native-builder` with flexible heterogeneous onboarding steps, reusable component contracts, opt-in Lottie, purposeful motion and gradients, and native-versus-universal UI decisions.
- Added premium onboarding guidance across `mobile-ui-design` and `expo-native-builder`: activation-led journeys, varied step layouts, visible personalization, attribution, contextual permissions, verified social proof, commitment interactions, safe store-rating timing, honest result and paywall transitions, cohesive assets and motion, analytics boundaries, and optional companion-skill routing.
- Strengthened onboarding across `mobile-ui-design`, `react-native-motion`, and `expo-native-builder` with adaptive conversation maps, derived feedback, conditional branches, live charts and controls, cross-screen choreography, recalculation, and branch-boundary verification.
- Added a complete Base-category React Native motion package catalogue to `expo-native-builder`, with selection boundaries for foundations, gestures, data, feedback, celebration, blur, themes, and GPU effects.
- Expanded `nodejs-scaffolding` with `/api/v1` route aggregation, Helmet, Express rate limiting, console-only Winston logging, graceful signal shutdown, and Mongoose query-filter sanitization.
- Added a CommonJS-first tsup production build to `nodejs-scaffolding`, with separate type-checking, Nodemon development, extensionless imports, and selective handling for ESM-only dependencies.
- Clarified the standalone Eve filesystem, optional root `agent.ts`, required subagent configuration, and root-level `evals/` placement in `eve-agent-builder`.

### Removed

- Removed `expo-app-assets` and its historical public variant from the public skill collection. The skill now lives in the private TechWithEmma app repository for the planned paid app-icon and store-asset workflow.

## [0.1.0] - 2026-08-21

### Added

- `nodejs-scaffolding` for compact TypeScript Express APIs, typed errors, optional JWT authentication, opt-in MongoDB, and runtime verification.
- `expo-nativewind-theme` for NativeWind v4, semantic light and dark themes, and Google fonts.
- `expo-better-auth` for Better Auth email/password, Google, and Apple authentication in Expo apps.
- `fullstack-monorepo-setup` for pnpm and Turborepo workspaces containing a Node.js API, Vite React admin, Expo mobile app, and shared packages.
- Static skills catalogue with individual install commands and source links.

[Unreleased]: https://github.com/TechWithEmmaYT/TechwithEmma-Skills/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/TechWithEmmaYT/TechwithEmma-Skills/releases/tag/v0.1.0
