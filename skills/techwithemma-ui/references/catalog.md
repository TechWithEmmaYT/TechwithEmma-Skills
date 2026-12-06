# TechWithEmma UI catalog

The registry changes often. This file explains how the catalog is organised. To see what actually exists right now,
run `npx shadcn@latest search @twe` or read `https://techwithemma.com/api/ui-search`.

## Names

| Kind | Name | Example | Installs to |
| --- | --- | --- | --- |
| Block | `{category}-{style}-{screen}` | `pricing-minimal-three-tier` | `components/twe-element/<name>.tsx` |
| Shared component | `<name>` | `marquee`, `number-ticker`, `frame-lines` | `components/ui/<name>.tsx` |
| Style kit | `kit-{style}` | `kit-minimal` | theme, `components/ui` skins, style skill |
| One kit skin | `kit-{style}-{component}` | `kit-minimal-button` | `components/ui/<component>.tsx` |
| Theme | `theme.json?{query}` | see below | CSS variables in the global stylesheet |

- **Preview page of a block:** `https://techwithemma.com/ui/blocks/<category>/<screen>-<style>`. For example, `pricing-minimal-three-tier` previews at `/ui/blocks/pricing/three-tier-minimal`.
- **Style groups with a suffix:** some groups carry an extra word, such as `minimal-split` in `auth-minimal-split-login`. They belong to the same style family.

## Block categories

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
| `auth` | Authentication | Login, register, password reset and email verification screens, ready to drop into your app. |
| `dashboards` | Dashboards | Overview screens with charts, KPIs and activity. |
| `settings` | Settings | Profile, billing, team and notification settings. |
| `onboarding` | Onboarding | Multi-step welcome flows and setup checklists. |
| `tables` | Tables | Data tables with filters, sorting and bulk actions. |
| `ai-chat` | AI chat | Chat layouts, prompt inputs and streaming messages. |
| `empty-states` | Empty states | First-run, no-results and all-caught-up screens for apps and dashboards. |
| `buttons` | Buttons | Flip, stateful, moving border and gradient border buttons built on shadcn Button. |
| `tabs` | Tabs | Sliding pill, underline and 3D stacked tabs built on shadcn Tabs. |
| `avatars` | Avatars | Avatar stacks, hover tooltips and presence built on shadcn Avatar. |
| `text-effects` | Text effects | Typewriter, flipping words, word-by-word reveals and shimmer text. |
| `marquees` | Marquees | Logo strips, review walls, tech stacks and tickers on one shared Marquee component. |
| `devices` | Devices | iPhone, Android, iPad, browser and MacBook frames drawn to scale, around your screenshots. |
| `terminal` | Terminal | Terminals that type commands, stream logs and run agent sessions as they scroll into view. |

Some categories have only a block or two so far. Search before you plan a page around one.

## Styles

| Slug | Look |
| --- | --- |
| `minimal` | Clean white cards, soft shadows and one confident brand color. Calm, fast and easy to adapt. |
| `glass` | Dark surfaces, frosted panels and glowing gradients for AI and developer products. |
| `bold` | Big type, saturated brand blue and chunky components that stand out. |
| `editorial` | Serif headlines, generous whitespace and magazine-style layouts. |

Most blocks today are Minimal. Treat the other styles as coming soon until search returns blocks for them.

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
