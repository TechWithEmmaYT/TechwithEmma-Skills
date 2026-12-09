# TechWithEmma UI catalog

The registry changes often. This file explains how the catalog is organised. To see what actually exists right now,
run `npx shadcn@latest search @twe` or read `https://techwithemma.com/api/ui-search`.

## Names

| Kind | Name | Example | Installs to |
| --- | --- | --- | --- |
| Block | `{category}-{screen}` | `pricing-three-tier`, `hero-waitlist` | `components/{category}-{screen}.tsx` |
| Block in a layout group | `{category}-{layout}-{screen}` | `auth-split-login` | `components/<name>.tsx` |
| Flow (a set of app screens) | `{flow}-flow` | `auth-flow`, `analytics-flow` | every screen's block + one page per route |
| Shared component | `<name>` | `marquee`, `number-ticker`, `password-strength` | `components/ui/twe-ui/<name>.tsx` |
| Style kit | `kit-{style}` | `kit-soft` | theme, `components/ui` skins, style skill |
| One kit skin | `kit-{style}-{component}` | `kit-soft-button` | `components/ui/<component>.tsx` |
| Theme | `theme.json?{query}` | see below | CSS variables in the global stylesheet |

- Names carry no style word. A block is written once and every style restyles the shadcn components it uses.
- Old names such as `hero-minimal-centered` still resolve, but use the new ones.
- **Preview page of a block:** `https://techwithemma.com/ui/blocks/<category>/<name without the category>`. For
  example, `auth-split-login` previews at `/ui/blocks/auth/split-login`. The `href` field of `/api/ui-search` gives it.
- **Preview page of a flow:** `https://techwithemma.com/ui/flows/<flow>`.

## Flows

A flow installs every screen of a path in one command, with real routes between them (Next.js pages under
`app/<group>/<route>/page.tsx`). Each screen is also a block you can install alone.

| Name | Flow | What it covers |
| --- | --- | --- |
| `auth-flow` | Auth | Sign up, sign in with 2FA, and reset a forgotten password. |
| `onboarding-flow` | Onboarding | Take a new user from an empty account to a set-up workspace. |
| `settings-flow` | Account settings | The settings pages every account needs, from profile to API keys. |
| `upgrade-flow` | Upgrade | Free to paid: pick a plan, manage billing, find old invoices. |
| `team-flow` | Team | See who's on the team, invite more people, set the workspace rules. |
| `ai-chat-flow` | AI chat | Start a chat, keep it going, hand the big jobs to an agent. |
| `analytics-flow` | Web analytics | Add a site, paste one script, then watch traffic and revenue come in. |
| `social-scheduler-flow` | Social scheduler | Connect your accounts, plan the week, write once and post everywhere. |
| `link-in-bio-flow` | Link in bio | Claim a name, build your page, sell a product and get paid. |
| `calendar-flow` | Calendar | A team calendar you can plan in, and a page people book time on. |
| `support-flow` | Support | Help people find answers, then reach a human, then answer them. |

## Block categories

### Marketing

| Slug | Title | What it holds |
| --- | --- | --- |
| `hero` | Hero | Above-the-fold sections that explain the product in one look. |
| `features` | Features | Feature grids, bento layouts and product showcases. |
| `pricing` | Pricing | Plans, billing toggles and comparison tables that convert. |
| `testimonials` | Testimonials | Quotes, walls of love and review cards. |
| `logos` | Logos | Trusted-by rows and logo marquees. |
| `cta` | Call to action | Closing sections that turn readers into sign-ups. |
| `faq` | FAQ | Accordions and two-column question lists. |
| `team` | Team | About us, team grids, portraits and careers-style rosters. |
| `contact` | Contact | Contact forms, sales pages and support sections. |
| `navbars` | Navbars | Sticky, floating and resizable navigation bars. |
| `stats` | Stats | Numbers that count up: rows, grids, KPI cards and gradient panels. |
| `footers` | Footers | Link columns, newsletters and brand footers. |
| `integrations` | Integrations | Logo grid, a hub with beams and a filterable marketplace. |
| `changelog` | Changelog | Sticky date list, release feed and a public roadmap. |
| `gallery` | Gallery | Masonry wall, focus cards and a parallax scroll. |
| `error-pages` | Error pages | 404 with links or search, a 500 with status, and maintenance. |
| `blog` | Blog | Post grid, a magazine front page with search, and an article with contents. |
| `announcements` | Announcements | Top banner, launch countdown bar and a what's-new card. |
| `comparison` | Comparison | Us vs them table, before and after slider, old way vs new way. |

### App

| Slug | Title | What it holds |
| --- | --- | --- |
| `auth` | Authentication | Login, register, password reset and email verification screens, ready to drop into your app. |
| `dashboards` | Dashboards | Overview screens with charts, KPIs and activity. |
| `charts` | Charts | Analytics cards on shadcn/ui charts: revenue, attribution, heatmaps, funnels and live visitors. |
| `app-shells` | App shells | Whole app layouts: project tracker, AI chat, console, top nav, inset, inbox, studio and mobile tabs. |
| `sidebars` | Sidebars | App sidebars on the shadcn Sidebar: workspaces, grouped products, icon rails, modes and docs. |
| `settings` | Settings | Profile, billing, team and notification settings. |
| `onboarding` | Onboarding | Multi-step welcome flows and setup checklists. |
| `tables` | Tables | Data tables with filters, sorting and bulk actions. |
| `kanban` | Kanban | Drag-and-drop boards for issues, deals and content, with keyboard moves. |
| `ai-chat` | AI chat | Chat layouts, prompt inputs and streaming messages. |
| `empty-states` | Empty states | First-run, no-results and all-caught-up screens for apps and dashboards. |
| `notifications` | Notifications | Inbox popover, notification center and per-channel preferences. |
| `file-uploads` | File uploads | Dropzone, live upload list with retry and avatar upload. |
| `command-palette` | Command palette | Grouped search, actions with shortcuts and an AI ask mode. |
| `modals` | Modals | Confirm delete, share and invite teammates dialogs. |
| `calendars` | Calendars | Month view, week schedule and a booking picker. |
| `profiles` | Profiles | Public profile, user hover card and a profile header with tabs. |
| `inbox` | Inbox | Messages, a support inbox and a comments panel. |
| `analytics` | Web analytics | Add a site, install the script, and dashboards for traffic, live visitors and revenue. |
| `social` | Social scheduler | Connect channels, a post calendar, a composer with previews and post analytics. |
| `link-in-bio` | Link in bio | Claim a name, store editor, add product, public page, checkout and income. |

### Components

| Slug | Title | What it holds |
| --- | --- | --- |
| `buttons` | Buttons | Flip, stateful, moving border and gradient border buttons built on shadcn Button. |
| `tabs` | Tabs | Sliding pill, underline and 3D stacked tabs built on shadcn Tabs. |
| `avatars` | Avatars | Avatar stacks, hover tooltips and presence built on shadcn Avatar. |
| `text-effects` | Text effects | Typewriter, flipping words, word-by-word reveals and shimmer text. |
| `marquees` | Marquees | Logo strips, review walls, tech stacks and tickers on one shared Marquee component. |
| `devices` | Devices | iPhone, Android, iPad, browser and MacBook frames drawn to scale, around your screenshots. |
| `terminal` | Terminal | Terminals that type commands, stream logs and run agent sessions as they scroll into view. |
| `cards` | Cards | 3D tilt, glare, spotlight, wobble, hover grid and expandable cards, all on one page. |
| `timeline` | Timeline | Changelogs, order tracking, activity feeds, roadmaps and company stories on one Timeline component. |
| `backgrounds` | Backgrounds | Dot, grid, light-band, beam, ripple and noise backgrounds for heroes and CTAs, in your theme colours. |
| `inputs` | Inputs | Rotating placeholders, floating labels, one-time codes, ⌘K search, tags and password strength. |
| `loaders` | Loaders | Multi-step loaders, skeletons, upload progress, AI thinking and button loading states. |
| `badges` | Badges | Status dots, shining announcements, unread counts and moving gradient borders. |
| `accordions` | Accordions | Bordered, plus-to-cross and image accordions on native details, one open at a time. |
| `steppers` | Steppers | Checkout, setup and onboarding steps that show progress. |
| `toasts` | Toasts | Stacked toasts, undo with a countdown and a toast that follows a promise. |
| `docks` | Docks | A magnifying desktop dock and a floating app dock. |
| `cursors` | Cursors | A following name tag, live collaborative cursors and a pointer highlight. |
| `carousels` | Carousels | Apple-style story cards, a center-focus slider and a product gallery with thumbnails. |
| `tooltips` | Tooltips | Animated name tags, link previews and shortcut tooltip cards. |

Some categories have only a block or two so far. Search before you plan a page around one.

## Styles

A style is a kit, not a separate set of blocks: the same block looks different depending on the shadcn components
it renders with. Install a style with `npx shadcn@latest add @twe/kit-<style>` (Pro), or preview each one with the
style switch on the site.

| Slug | Look |
| --- | --- |
| `minimal` | Clean white cards, soft shadows and one confident brand color. Calm, fast and easy to adapt. |
| `soft` | Glossy brand buttons, white raised secondaries, big radius and layered soft shadows. |
| `editorial` | Serif titles, warm paper, hairline rules and flat ink buttons, like Claude and ElevenLabs. |
| `bold` | Heavy type, thick borders, solid fills and pressable buttons, like Cloudflare and Stripe. |
| `technical` | Mono labels, dense controls, hairline and dashed rules, like Vercel and Linear. |
| `retro` | Thick black outlines, hard offset shadows and bright flat fills, like Gumroad. |

Pick by product: developer tools and analytics lean Technical, consumer and creator products Soft or Retro, content
and AI writing products Editorial, bold launches Bold, and anything unsure Minimal.

## Theme presets

Install a preset by adding its query to the theme endpoint:

```bash
npx shadcn@latest add "https://techwithemma.com/r/theme.json?<query>"
```

- `primary` is a hex color without `#`.
- `base` is the neutral scale: `slate`, `zinc`, `neutral`, `stone` or `cream`.
- `radius` is in rem.
- `font` is one of the preset fonts.
- `shadow` is `none`, `soft` or `layered`.
- `mode=dark` makes the preset dark-first.
- To match a brand, start from the closest preset and change `primary`. The theme editor at https://techwithemma.com/ui/themes builds the same URL.

| Preset | Look | Query |
| --- | --- | --- |
| TWE Blue | A slate theme with a geist font and layered shadows. | `primary=2563eb&base=slate&radius=0.5&font=geist&shadow=layered` |
| Graphite | A zinc theme with a geist font and soft shadows. | `primary=18181b&base=zinc&radius=0.5&font=geist&shadow=soft` |
| Violet | A zinc theme with an inter font and layered shadows. | `primary=7c3aed&base=zinc&radius=0.75&font=inter&shadow=layered` |
| Emerald | A zinc theme with a dm-sans font and soft shadows. | `primary=059669&base=zinc&radius=0.5&font=dm-sans&shadow=soft` |
| Sunset | A stone theme with a jakarta font and layered shadows. | `primary=ea580c&base=stone&radius=0.75&font=jakarta&shadow=layered` |
| Rose | A neutral theme with an inter font and soft shadows. | `primary=e11d48&base=neutral&radius=1&font=inter&shadow=soft` |
| Ocean | A slate theme with a space-grotesk font and soft shadows. | `primary=0891b2&base=slate&radius=0.5&font=space-grotesk&shadow=soft` |
| Editorial | A stone theme with a source-serif font and none shadows. | `primary=7c2d12&base=stone&radius=0.25&font=source-serif&shadow=none` |
| Terminal | A neutral theme with a jetbrains-mono font and none shadows. | `primary=16a34a&base=neutral&radius=0&font=jetbrains-mono&shadow=none` |
| Terracotta | A cream theme with a source-serif font, inspired by Anthropic. | `primary=d97757&base=cream&radius=0.5&font=source-serif&shadow=none` |
| Blurple | A slate theme with an inter font, inspired by Stripe. | `primary=635bff&base=slate&radius=0.5&font=inter&shadow=layered` |
| Midnight Indigo | A zinc theme with an inter font, inspired by Linear. | `primary=5e6ad2&base=zinc&radius=0.5&font=inter&shadow=soft&mode=dark` |
| Signal Yellow | A neutral theme with a geist font, inspired by Ramp. | `primary=e4f222&base=neutral&radius=0.5&font=geist&shadow=none` |
| Deep Night | A slate theme with an inter font, inspired by Mercury. | `primary=5266eb&base=slate&radius=0.75&font=inter&shadow=soft&mode=dark` |
| Vermilion | A stone theme with a space-grotesk font, inspired by Whop. | `primary=fa4616&base=stone&radius=0.5&font=space-grotesk&shadow=soft` |
| Hot Pink | A cream theme with an inter font, inspired by Lovable. | `primary=ff0178&base=cream&radius=0.75&font=inter&shadow=soft` |
| Craft | A cream theme with a jakarta font, inspired by Clay. | `primary=1a3a3a&base=cream&radius=0.75&font=jakarta&shadow=soft` |
| Hog Orange | A stone theme with a dm-sans font, inspired by PostHog. | `primary=f54e00&base=stone&radius=0.25&font=dm-sans&shadow=layered` |
| Olive | A cream theme with a source-serif font, inspired by Granola. | `primary=b2c248&base=cream&radius=0.75&font=source-serif&shadow=soft` |
| Paper Blue | A neutral theme with an inter font, inspired by Notion. | `primary=0075de&base=neutral&radius=0.25&font=inter&shadow=none` |
| Espresso | A cream theme with a geist font, inspired by Grok Build. | `primary=c7b299&base=cream&radius=0.5&font=geist&shadow=none&mode=dark` |
| Lilac | A cream theme with a dm-sans font, inspired by Wispr Flow. | `primary=7c5cd6&base=cream&radius=0.75&font=dm-sans&shadow=soft` |
| Ultraviolet | A zinc theme with a jakarta font, inspired by Superhuman. | `primary=714cb6&base=zinc&radius=0.75&font=jakarta&shadow=layered` |
| Black Frame | A neutral theme with an inter font, inspired by A24. | `primary=000000&base=neutral&radius=0&font=inter&shadow=none` |
| Flatpack | A neutral theme with a dm-sans font, inspired by IKEA. | `primary=0058a3&base=neutral&radius=0.5&font=dm-sans&shadow=soft` |
| Mint | A zinc theme with an inter font, inspired by Shopify. | `primary=36f4a4&base=zinc&radius=0.75&font=inter&shadow=soft&mode=dark` |
