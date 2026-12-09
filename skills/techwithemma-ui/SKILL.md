---
name: techwithemma-ui
description: Build React and Next.js UI from TechWithEmma UI, a shadcn/ui registry (@twe) of blocks, app flows, components, themes and style kits, using only the shadcn CLI. No MCP server needed. Use when the user mentions TechWithEmma UI, @twe or twe blocks, or asks for a landing page, hero, pricing, auth screens, onboarding, settings, a dashboard or another product screen in a project that uses (or can use) shadcn/ui and Tailwind.
---

# TechWithEmma UI

TechWithEmma UI (https://techwithemma.com/ui) is a shadcn/ui registry under the `@twe` namespace. It holds:

- **blocks**: finished sections and screens, such as heroes, pricing, auth, settings, dashboards and app shells;
- **flows**: whole app paths (auth, onboarding, settings, upgrade, team, web analytics...) that install every screen
  with real routes in one command;
- **components**: shared pieces the blocks need, such as marquee, number ticker, password strength and device frames;
- **themes** and **style kits**: these keep a whole app in one look.

The shadcn CLI does all the work: `search`, `view` and `add`. Blocks import the project's own shadcn components from
`@/components/ui`, and they work on Radix, Base UI and React Aria bases.

Do the work yourself with the commands below. Ask the user only for what you cannot decide: which style they want, or
a Pro token when a block needs one.

## 1. Set up once per project

1. **Check the project.** Read `package.json` and `components.json`.
   - If there is no `components.json`, run `npx shadcn@latest init` and accept the defaults unless the project shows
     otherwise.
   - TechWithEmma UI expects React, Tailwind CSS v4 and shadcn/ui CSS variables.
2. **Free blocks need no setup.** `@twe` is in shadcn's official registry directory, so
   `npx shadcn@latest add @twe/<name>` works in any shadcn project with nothing added to `components.json`.
3. **All-Access members (Pro blocks):** add the registry with the token header to `components.json`:
   ```json
   {
     "registries": {
       "@twe": {
         "url": "https://techwithemma.com/r/{name}.json",
         "headers": { "Authorization": "Bearer ${TWE_TOKEN}" }
       }
     }
   }
   ```
   The user creates the token at https://techwithemma.com/user/registry-token and adds `TWE_TOKEN=<token>` to
   `.env.local` (or `.env`) themselves.
   - Never ask them to paste the token into the chat.
   - Never print the token, and never commit it. Check that `.env*` is in `.gitignore`.
4. **Do not add the header form without a token.** When `components.json` has it and `TWE_TOKEN` is not set, every
   `@twe` command fails with "requires the following environment variables", even search. If that happens, have the
   user set the token or remove the `@twe` entry (free blocks work without it).

## 2. Find the right item

Names carry no style word. Blocks are `{category}-{screen}` (`hero-waitlist`, `pricing-three-tier`), or
`{category}-{layout}-{screen}` when a category has a layout group (`auth-split-login`). Flows are `{flow}-flow`
(`auth-flow`, `analytics-flow`). Older names such as `hero-minimal-waitlist` still resolve, but use the new ones.

```bash
npx shadcn@latest search @twe -q "pricing" -t block
npx shadcn@latest search @twe -q "flow"
npx shadcn@latest search @twe -t ui
```

- **Search one section at a time.** A landing page is several searches: navbar, hero, logos, features,
  testimonials, pricing, FAQ, CTA, footer.
- **Look for a flow first when building app screens.** Auth, onboarding, settings, upgrade, team, AI chat, web
  analytics, social scheduler, link in bio, calendar and support exist as flows.
- **Match by name.** The CLI matches words in descriptions too, so a pricing search also returns other blocks that
  mention pricing. Prefer results whose name starts with the category you want.
- **Use the richer index when you need it.** `https://techwithemma.com/api/ui-search` has every block, flow,
  component, template, theme and kit, with `kind`, `category`, `isPro`, `registryName` (the name to install) and
  `href` (the preview page path; prefix it with `https://techwithemma.com`).

  ```bash
  curl -s https://techwithemma.com/api/ui-search | node -e '
    const items = JSON.parse(require("fs").readFileSync(0, "utf8"));
    for (const i of items.filter((i) => i.kind === "block" && /pricing/i.test(i.category)))
      console.log(i.registryName, i.isPro ? "Pro" : "Free", "https://techwithemma.com" + i.href);'
  ```
- **Show preview links.** When you choose between several blocks, give the user the preview links from `href` (for
  example `https://techwithemma.com/ui/blocks/auth/split-login`) so they can see each one live.
- Never invent a name. Install only names that search or the index returned.

The categories, flows, styles and theme presets are listed in [references/catalog.md](references/catalog.md).

## 3. Look before installing

```bash
npx shadcn@latest view @twe/hero-waitlist
npx shadcn@latest add @twe/hero-waitlist --dry-run
```

- **`view`** prints the item JSON: `dependencies`, `registryDependencies` and the file source.
  - Read the `DEFAULT_*` constants at the top of the file. That is the content you will replace.
  - Check the props interface, if the block has one.
- **`--dry-run`** lists every file the install would create or change.
  - A shadcn component the project already has, such as `components/ui/button.tsx`, shows as changed. Keep the
    user's file: install without `--overwrite`, which skips existing files.

## 4. Install

```bash
npx shadcn@latest add @twe/hero-waitlist
npx shadcn@latest add @twe/auth-flow
```

What the CLI does:

- It installs the block's shadcn components (`button`, `field`...), our shared components (`@twe/frame-lines`...)
  and the npm packages the block needs (`lucide-react`, `motion`, `zod`...).
- Blocks land in `components/<name>.tsx`. Shared components land in `components/ui/twe-ui/<name>.tsx`, so they never
  clash with shadcn's own `components/ui` files.
- A flow installs every screen's block plus one Next.js page per route (`app/<group>/<route>/page.tsx`), already
  linked to each other. In another router, create the routes yourself and render the same blocks.
- Several items can go in one command: `npx shadcn@latest add @twe/navbars-floating @twe/hero-centered`.
- Do not pass `--overwrite` unless the user agrees. It replaces their own `components/ui` files.

## 5. Use and adapt a block

- **Render it.** Each block has one default export: import it and render it.
  - In the Next.js App Router, files that use state or motion already start with `"use client"`.
  - Render the block inside a page; don't turn the page itself into a client component.
- **Know which kind of block it is.**
  - **Props blocks** (logos, pricing, testimonials, FAQ, team, navbars, footers, CTA, contact): every piece of
    content is a prop with demo content as its default. Pass the user's real content as props (navbars and footers
    take `brand` and `logoSrc`) rather than editing the file, so updates stay easy.
  - **Section blocks** (heroes, bento features, dashboards, app screens, empty states, effects): these have no props.
    Edit the `DEFAULT_*` constants at the top of the installed file. Heroes that draw their own top bar take
    `nav={false}` when the page already has a navbar.
- **Forms** use shadcn `Field` (`FieldLabel`, `FieldError`) and a small `zod` schema at the top of the file, checked
  with `safeParse` on submit. There is no form library inside. If the project uses React Hook Form, move the block to
  `useForm({ resolver: zodResolver(schema) })` with a `Controller` per field; with TanStack Form, pass the schema to
  `validators: { onSubmit: schema }`. Keep the same Field markup. Never add a form library the project doesn't have.
  See https://techwithemma.com/ui/docs/forms.
- **Wire real navigation.** Blocks use plain `<a href>` so they install anywhere. In the app, switch in-app links to
  the router (`next/link`, React Router `Link`/`NavLink`, TanStack `Link`), keep every path in one `lib/routes.ts`,
  and take the active nav item from the current path.
- **Keep one layout.** Pick the app's navigation once (sidebar or top tabs). A block that brings its own sidebar or
  tabs (a settings or billing screen, for example) keeps its content and drops its own nav, so every screen sits in
  the same shell.
- **Split big blocks.** A block ships as one file so it installs in one command. When one holds a whole screen, split
  it the way a senior engineer would: the route file composes sections, each section gets its own file in
  `components/<feature>/`, and data, routes and nav go in `lib/`.
- **Write the user's real content.** Use their product name, copy, prices, logos and links. Don't ship the demo
  brands, people or numbers.
- **Images and logos** take a plain `src`. Use the user's assets, or keep the defaults only as clearly temporary
  placeholders and say so. Never use a letter in a coloured square as a logo.
- **Style through theme tokens** (`bg-background`, `text-muted-foreground`, `bg-primary`...). Never add hex colors or
  Tailwind palette colors to restyle a block.
- **Don't fork shared pieces.** Keep the installed shadcn and `@twe` components as they are. If a block needs a
  different look, change the block, not the shared component.

## 6. Build a whole page or app

1. **Pick one style for the project** (see the catalog). Blocks are written once and every style restyles the shadcn
   components they use, so any blocks mix on one page. The style comes from the theme or kit, not from block names.
2. **A landing page:** install one block per section in order: navbar, hero, social proof, features, testimonials,
   pricing, FAQ, CTA, footer. Skip sections the product doesn't need. Pass one brand name to the navbar and footer.
   The Page builder at https://techwithemma.com/ui/builder lets the user pick a block per section and copy one
   install command plus a ready `page.tsx`; if they paste one, start from it.
3. **An app:** start from the closest flow, then the app shell (`app-shells` or `sidebars`), then the screens in the
   order users open them, all inside the one shell.
4. **Compose** the page and write real content for every section.
5. **Templates are downloads, not installs.** `kind: template` items are full Next.js sites the user downloads from
   the template page. Don't try to `add` them.

## 7. Themes and style kits

- **Themes** recolor the whole app.
  - Each theme in the index has an `href` like `/ui/themes?primary=2563eb&base=slate&radius=0.5&font=geist&shadow=layered`.
    Install it with the same query string:
    ```bash
    npx shadcn@latest add "https://techwithemma.com/r/theme.json?primary=2563eb&base=slate&radius=0.5&font=geist&shadow=layered"
    ```
  - This rewrites the CSS variables in the global stylesheet, so confirm with the user before applying it to an
    existing app.
- **Style kits** (Pro): `minimal`, `soft`, `editorial`, `bold`, `technical` and `retro`. Each bundles the style's
  theme, a skin for every core shadcn component, and a style rules skill.

  ```bash
  npx shadcn@latest add @twe/kit-soft
  ```
  - The kit writes its rules skill to `~/.claude/skills/twe-<style>/SKILL.md`. Tell the user it lands outside the
    project.
  - After it installs, follow that skill for every screen you build in the project.
  - It replaces `components/ui` files with the kit's skins, so confirm first.

## 8. Pro access and errors

The CLI prints the registry's message after `[error]`. Act on it:

| Message | What to do |
| --- | --- |
| `"<name>" is a Pro block. Create a registry token…` (401) | The block needs All-Access. Offer a free alternative from search, or have the user create a token at https://techwithemma.com/user/registry-token, set `TWE_TOKEN` and add the header form (step 1.3). |
| `Your TWE_TOKEN is not valid` (401) | The token was revoked or mistyped. The user makes a new one on the same page. |
| `"<name>" is part of All-Access` (403) | The token is valid but the account has no All-Access. Point to https://techwithemma.com/#pricing. |
| `requires the following environment variables: TWE_TOKEN` | The header form is in `components.json` but the token isn't set. See step 1.4. |
| `was not found` (404) | The name is wrong. Search again; never guess. |

Gating happens on the server. Never try to get Pro code another way, such as copying from preview pages or
screenshots. If the user has no All-Access, use free blocks or build the section from the project's own shadcn
components.

## 9. Check your work

- Run the project's typecheck and build.
- Open the page and look at it at desktop and phone widths, in light and dark mode.
- Submit each form empty once: every bad field shows its message.
- Click every link: in-app links go to real routes through the router.
- Fix anything you can see before handing over:
  - leftover demo content;
  - broken image URLs;
  - overflow at narrow widths;
  - two primary buttons in one view.
- Tell the user which `@twe` items you installed, which files you changed, and anything still marked as placeholder.
- End with one or two concrete suggestions for what to add next, as a question ("Want me to add an FAQ and a pricing
  comparison next?").

## MCP or skill?

TechWithEmma UI also has an MCP server (https://techwithemma.com/ui/docs/mcp) with search, item, style and guide
tools, and Shipper (https://techwithemma.com/shipper), an MCP that plans and builds whole products from these blocks.
This skill does the block work through the shadcn CLI, so it needs no MCP setup and works in any agent with a
terminal. If both are available, either is fine. Don't configure an MCP server unless the user asks.
