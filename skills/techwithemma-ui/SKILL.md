---
name: techwithemma-ui
description: Build React and Next.js UI from TechWithEmma UI, a shadcn/ui registry (@twe) of blocks, components, themes and style kits, using only the shadcn CLI. No MCP server needed. Use when the user mentions TechWithEmma UI, @twe or twe blocks, or asks for a landing page, hero, pricing, auth screens, dashboard or another product section in a project that uses (or can use) shadcn/ui and Tailwind.
---

# TechWithEmma UI

TechWithEmma UI (https://techwithemma.com/ui) is a shadcn/ui registry under the `@twe` namespace. It holds:

- **blocks**: finished sections such as heroes, pricing, auth screens, features, FAQ, footers and dashboards;
- **components**: shared pieces the blocks need, such as marquee, number ticker, device frames and frame lines;
- **themes** and **style kits**: these keep a whole app in one look.

The shadcn CLI does all the work: `search`, `view` and `add`. Blocks import the project's own shadcn components from `@/components/ui`, and they work on Radix, Base UI and React Aria bases.

Do the work yourself with the commands below. Ask the user only for what you cannot decide: which style they want, or a Pro token when a block needs one.

## 1. Set up once per project

1. **Check the project.** Read `package.json` and `components.json`.
   - If there is no `components.json`, run `npx shadcn@latest init` and accept the defaults unless the project shows otherwise.
   - TechWithEmma UI expects React, Tailwind CSS v4 and shadcn/ui CSS variables.
2. **Add the registry.** Pick the form that matches what the user has.
   - **Free blocks only, no token:**
     ```bash
     npx shadcn@latest registry add "@twe=https://techwithemma.com/r/{name}.json"
     ```
   - **All-Access members (Pro blocks):** put the token header in `components.json`:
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
     The user creates the token at https://techwithemma.com/user/registry-token and adds `TWE_TOKEN=<token>` to `.env.local` (or `.env`) themselves.
     - Never ask them to paste the token into the chat.
     - Never print the token, and never commit it. Check that `.env*` is in `.gitignore`.
3. **Do not use the header form without a token.** When `components.json` has the header form and `TWE_TOKEN` is not set, every `@twe` command fails with "requires the following environment variables", even search. If that happens, either have the user set the token or switch back to the plain URL form.

## 2. Find the right item

Block names follow `{category}-{style}-{screen}`, for example `hero-minimal-waitlist`, `pricing-minimal-three-tier` or `auth-minimal-login`.

```bash
npx shadcn@latest search @twe -q "pricing" -t block
npx shadcn@latest search @twe -q "hero-minimal" -t block --json
npx shadcn@latest search @twe -t ui
```

- **Search one section at a time.** A landing page is several searches: navbar, hero, logos, features, testimonials, pricing, FAQ, CTA, footer.
- **Match by name.** The CLI matches words in descriptions too, so a pricing search also returns other blocks that mention pricing. Prefer results whose name starts with the category you want.
- **Use the richer index when you need it.** `https://techwithemma.com/api/ui-search` has every block, component, page, template, theme and kit, with these fields:
  - `kind` and `category`;
  - `isPro`;
  - `registryName`, the name to install;
  - `href`, the preview page path. Prefix it with `https://techwithemma.com`.

  ```bash
  curl -s https://techwithemma.com/api/ui-search | node -e '
    const items = JSON.parse(require("fs").readFileSync(0, "utf8"));
    for (const i of items.filter((i) => i.kind === "block" && /pricing/i.test(i.category)))
      console.log(i.registryName, i.isPro ? "Pro" : "Free", "https://techwithemma.com" + i.href);'
  ```
- **Show preview links.** When you choose between several blocks, give the user the preview links (`https://techwithemma.com/ui/blocks/<category>/<screen>-<style>`) so they can see each one live.
- Never invent a name. Install only names that search or the index returned.

The categories, styles and theme presets are listed in [references/catalog.md](references/catalog.md).

## 3. Look before installing

```bash
npx shadcn@latest view @twe/hero-minimal-waitlist
npx shadcn@latest add @twe/hero-minimal-waitlist --dry-run
```

- **`view`** prints the item JSON: `dependencies`, `registryDependencies` and the file source.
  - Read the `DEFAULT_*` constants at the top of the file. That is the content you will replace.
  - Check the props interface, if the block has one.
- **`--dry-run`** lists every file the install would create or change.
  - A shadcn component the project already has, such as `components/ui/button.tsx`, shows as changed. If you see that, keep the user's file: install without `--overwrite`, which skips existing files.

## 4. Install

```bash
npx shadcn@latest add @twe/hero-minimal-waitlist
```

What the CLI does:

- It installs the block's shadcn components (`button`, `input`...) and our shared components (`@twe/frame-lines`...).
- It installs the npm packages the block needs.
- Blocks land in `components/twe-element/<name>.tsx`. Components land in `components/ui/<name>.tsx`.
- Several blocks can go in one command: `npx shadcn@latest add @twe/navbars-minimal-floating @twe/hero-minimal-centered`.
- Do not pass `--overwrite` unless the user agrees. It replaces their own `components/ui` files.

## 5. Use and adapt a block

- **Render it.** Each block has one default export: import it and render it.
  - In the Next.js App Router, files that use state or motion already start with `"use client"`.
  - Render the block inside a page; don't turn the page itself into a client component.
- **Know which kind of block it is.**
  - **Props blocks** (logos, pricing, testimonials, FAQ, team, navbars, footers, CTA, contact): every piece of content is a prop with demo content as its default. Pass the user's real content as props rather than editing the file, so updates stay easy.
  - **Section blocks** (heroes, bento features, dashboards, empty states, effects): these have no props. Edit the `DEFAULT_*` constants at the top of the installed file.
- **Write the user's real content.** Use their product name, copy, prices, logos and links. Don't ship the demo brands, people or numbers.
- **Images and logos** take a plain `src`. Use the user's assets, or keep the defaults only as clearly temporary placeholders and say so.
- **Style through theme tokens** (`bg-background`, `text-muted-foreground`, `bg-primary`...). Never add hex colors or Tailwind palette colors to restyle a block.
- **Don't fork shared pieces.** Keep the installed shadcn and `@twe` components as they are. If a block needs a different look, change the block, not the shared component.

## 6. Build a whole page

1. **Pick one style for the page.** Blocks with the same style word in their name are built to sit together, and mixing styles on one page looks broken. Most blocks today are `minimal`. Check search before you promise another style.
2. **Install the blocks in order**, one per section: navbar, hero, social proof, features, testimonials, pricing, FAQ, CTA, footer. Skip sections the product doesn't need.
3. **Compose them** in the page file and write real content for every section.
4. **Pages and templates are previews, not installs.** On the site, `kind: page` and `kind: template` items have no single `add` command. Build them from their blocks: read the page's description for its sections, then search for each.

## 7. Themes and style kits

- **Themes** recolor the whole app.
  - Each theme in the index has an `href` like `/ui/themes?primary=2563eb&base=slate&radius=0.5&font=geist&shadow=layered`. Install it with the same query string:
    ```bash
    npx shadcn@latest add "https://techwithemma.com/r/theme.json?primary=2563eb&base=slate&radius=0.5&font=geist&shadow=layered"
    ```
  - This rewrites the CSS variables in the global stylesheet, so confirm with the user before applying it to an existing app.
- **Style kits** (Pro) bundle three things:
  - the style's theme;
  - a skin for every core component;
  - a style rules skill.

  ```bash
  npx shadcn@latest add @twe/kit-minimal
  ```
  - The kit writes its rules skill to `~/.claude/skills/twe-minimal/SKILL.md`. Tell the user it lands outside the project.
  - After it installs, follow that skill for every screen you build in the project.
  - It replaces `components/ui` files with the kit's skins, so confirm first.

## 8. Pro access and errors

The CLI prints the registry's message after `[error]`. Act on it:

| Message | What to do |
| --- | --- |
| `"<name>" is a Pro block. Create a registry token…` (401) | The block needs All-Access. Offer a free alternative from search, or have the user create a token at https://techwithemma.com/user/registry-token, set `TWE_TOKEN` and switch to the header form. |
| `Your TWE_TOKEN is not valid` (401) | The token was revoked or mistyped. The user makes a new one on the same page. |
| `"<name>" is part of All-Access` (403) | The token is valid but the account has no All-Access. Point to https://techwithemma.com/pricing. |
| `requires the following environment variables: TWE_TOKEN` | The header form is in `components.json` but the token isn't set. See step 1.3. |
| `was not found` (404) | The name is wrong. Search again; never guess. |

Gating happens on the server. Never try to get Pro code another way, such as copying from preview pages or screenshots. If the user has no All-Access, use free blocks or build the section from the project's own shadcn components.

## 9. Check your work

- Run the project's typecheck and build.
- Open the page and look at it at desktop and phone widths, in light and dark mode.
- Fix anything you can see before handing over:
  - leftover demo content;
  - broken image URLs;
  - overflow at narrow widths;
  - two primary buttons in one view.
- Tell the user which `@twe` items you installed, which files you changed, and anything still marked as placeholder.

## MCP or skill?

TechWithEmma UI also has an MCP server (https://techwithemma.com/ui/docs/mcp) with search, item, style and guide tools. This skill does the same work through the shadcn CLI, so it needs no MCP setup and works in any agent with a terminal. If both are available, either is fine. Don't configure the MCP server unless the user asks.
