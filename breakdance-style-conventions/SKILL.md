---
name: breakdance-style-conventions
description: Vanessa's personal conventions for naming CSS selectors and design-token variables, structuring reusable styles, and handling images/fonts on Breakdance builds. Consult before creating new selectors, global variables, hero sections, or background images — including greenfield builds, even if naming wasn't asked about. Living document: append new preferences here as Vanessa states them, don't wait for a rewrite.
---

# Breakdance Style & Build Conventions

Personal build conventions for Breakdance sites, applied consistently without Vanessa having to restate them each time. This file is expected to grow: when she gives a new rule in conversation, append it to the relevant section (or add a section) rather than waiting for a full rewrite.

Canonical copy: https://github.com/brighterwebsites/breakdance_extras/blob/main/breakdance-style-conventions/SKILL.md. Edit there; other copies are mirrors.

## 1. Selector naming & prefixing

**One prefix per site**, applied only to semantic/component classes — anything naming a section or component specific to this site's content (`gs_hero`, `gs_hero-title`, `gs_card`). Get the prefix from `site-info`/`get-css-selectors` (`css_prefix`) rather than inventing one — matches Breakdance's own convention. The site prefix is for **selectors**; design-token variables follow §10 instead.

**Utility classes stay unprefixed.** Small, single-purpose classes not tied to this site's content (`.right` = align-self: right, `.bg-dark-10` = background 10% darker, may also lift paired text colour) skip the prefix. Test: would this exact class do the same job unchanged on a completely different site? Yes → utility, no prefix. No, because it names something specific to this site's content or structure → semantic, prefix it.

**Why:** the prefix doubles as a workflow signal. Experiment freely with unprefixed classes while building; prefix only what's kept. Anything still unprefixed at cleanup time is safe to delete — don't prefix speculative classes early, it kills the signal.

**Sub-elements:** BEM double-underscore for compound names once a component has more than one part — `gs_project__wrapper`, `gs_project__card`, `gs_project__overlay`. Don't mix in hyphens or camelCase for the same relationship.

**Don't repurpose the prefix for migration/build status.** One prefix per site, permanently. To track what's been touched during a rebuild or platform upgrade, use Breakdance's selector folders/organisation — not an interim variant prefix (`xx_`). Names encode what a selector *is*; migration status is a filing concern.

**Fleet exception — one prefix across a set of near-identical sites.** "One prefix per site" assumes the sites are independent builds. When a group of sites is deliberately *the same* build — same structure and design system, differing only in minor colour / font-size / spacing values — give the whole fleet a single shared prefix instead of one each. A shared prefix means a component authored on one site drops into the others unchanged, which is the entire point when the design is common.

First case: the six **Cube** sites (`cubepersonalloans`, `cubeconnect`, `cubeconveyancing`, `cubehealthinsurance`, `cubecentral`, `cubebusinessloans`) all use **`cu-`**, set 2026-09-20, replacing per-site `cbl-` / `cc-` / `chi-`. Per-site prefixing had already produced a silent collision — `cubecentral` and `cubeconveyancing` were *both* `cc-` — which is the tell that the per-site model was wrong for this group.

**Before changing an existing site's prefix, check `get-css-selectors` for selectors still carrying the old one.** Setting `css_prefix` records a convention; it does **not** rename anything, so changing it on a site with existing prefixed selectors orphans them. (All four Cube sites had zero registered selectors, so the switch was free.) To set the prefix without importing any CSS, pass a comment-only stylesheet — `insert-stylesheet` with `/* … */` and `css_prefix` creates nothing and returns the new prefix.

**`insert-stylesheet`'s `css_prefix` argument normalizes to kebab-case** regardless of what you pass (passing `gs_` is echoed back and stored as `gs-` by `get-css-selectors`/`site-info`). The class names you type in the stylesheet are unaffected — `.gs_fontsize_001` is created exactly as written. If a site's established convention uses underscores (check existing selectors, not the `css_prefix` field), keep typing that literally and don't trust the echoed prefix as the source of truth.

## 2. Reuse before creating page-scoped selectors

Before adding a page-scoped selector (`gs_home-hero`), check whether the same pattern exists elsewhere and reuse the general one (`gs_hero`). Only go page-specific when that page's version is actually different — not by default.

## 3. Hero and background images — image element, never `background-image`

Hero and section background images are always an image element (§25), never CSS `background-image`, so that:
- `fetchpriority` and `decoding` (sync/async) can be set appropriately
- lazy loading is explicitly turned **off** in the element's design settings for above-the-fold/hero images

Hard rule, no exceptions.

**LiteSpeed lazy load is on across the fleet, and it ignores Breakdance's setting.** LSCWP lazy-loads the hero anyway and strips its `fetchpriority`. Add the class `wmu-preview-img` to every hero / above-the-fold image. It's already in LSCWP's default "Lazy Load Image Class Name Excludes" list, so it works with no LiteSpeed config change. Verify on the rendered front end that the hero `<img>` has no `data-src`/`litespeed-loading` attribute and still carries `fetchpriority="high"` (stated by Vanessa 2026-12-16).

Related: the image element itself and `width`/`height` → §25; grid `sizes` → §28; a background image goes **last** in the section's DOM, after the H1 → §37.

## 4. Hero fonts — max 2 font files

Max 2 font **files** per hero section, so every hero font can be preloaded. Count files, not weights:
- A **static** font ships one file per weight, so each weight counts (Barlow Condensed Bold + Inter Regular = 2 files).
- A **variable** font ships one file covering its whole weight range (e.g. Nata Sans 100–900), so any number of its weights counts as 1.

Check which kind each font is before counting. Don't add a third file even for a small touch.

*Updated 2026-10-08 (was "max 2 styles, weight counts as a style"): the cap exists for preloading, and a variable font's weights cost no extra preload.*

**The menu counts as above the fold.** Match the menu's font family and weight to the hero lede, so the nav adds no third file and every ATF font can still be preloaded (stated by Vanessa 2026-12-17).

Font selection (variable vs static, self-hosting), font tokens and loading problems: §29.

## 5. Third-party/infrastructure classes — leave untouched

Classes written by a plugin for its own tracking/function — Google Analytics data-attribute selectors and `ga-*` prefixed selectors, LiteSpeed Cache's lazy-load-control classes, etc. — are a separate category. Don't rename them, fold them into the site prefix, or reclassify them as utilities; leave exactly as found. If unsure whether something's plugin-native vs. design-system, ask — they can look like genuine one-off utilities at a glance.

Adding one on purpose is fine (LiteSpeed's `wmu-preview-img` on hero images, §3; `ga-*` tracking classes). What's out is renaming, prefixing or restyling them. Legacy string classes that can't be removed through the MCP: §27.

## 6. Extend scales, don't fork them

If a size/spacing/weight scale already exists on one mechanism (e.g. a numbered `clamp()` set) and a new value is needed at either end, add the next step the same way. Don't patch the gap with a parallel mechanism (a fixed-px class sitting under a clamp scale). One scale, one mechanism, extended as needed.

## 7. Retire workarounds once a native option exists

Some classes exist only because a cleaner native mechanism wasn't known/available at the time (e.g. per-child "span N columns" utilities, built before realising the grid's own column-template setting on the parent does the job). When rebuilding and you spot one, retire it for the native mechanism rather than preserving or relabelling it as a utility. Ask if unsure whether something's a genuine utility or a superseded workaround.

## 8. Agency-shared components — their own prefix

Components built once and reused across multiple client sites get the agency prefix `bw-`. Three naming tiers for classes we write: site prefix = this site's content/structure (§1); `bw-` = shared agency component library; no prefix = generic single-purpose utility usable anywhere (§1). Classes a plugin writes for itself (`ga-*`, LiteSpeed's) are outside the tiers: leave them as found (§5). `bw-` components consume only the standard semantic tokens (§10), which is what lets them drop onto any site unchanged.

**Brighter Websites' own site** (brighterwebsites.com.au) uses `bws_` as its site prefix, so its site-specific selectors never blur with the shared `bw-` tier. Set 2026-10-08; older `bw-`/`bw_` selectors on that site are being retired page by page into a "BWS" selector collection.

## 9. Elements — prefer Fundamentals; handle mixed-content sites

**Prefer Fundamental elements** (F-Text, F-Text Link and the rest of the Fundamental set) over the standard Essential/basic elements wherever a Fundamental can do the job. They output cleaner markup, which is easier for AI to work with, and the MCP's element lookups miss some basic standard blocks. Don't recommend switching away from Fundamentals to dodge a builder bug; work around the bug instead (e.g. the `-t` pointer variables in §10) and expect Breakdance to fix it.

### Mixed-content sites — basic vs fundamental elements

Breakdance 3.x has two element families, and sites built before or across the betas usually contain both.
- **Fundamentals** render with a `bde-f-` class (`bde-f-container`, `bde-f-text`, `bde-f-image`). They ship **no default CSS**: what you write is what renders.
- **Basic elements** render with a plain `bde-` class (`bde-div`, `bde-text`, `bde-column`, `bde-section`). They ship **hidden base CSS** that does not appear in the element's design panel or its custom CSS field.

The one that causes most of the trouble:

```css
.bde-div { display:flex; flex-direction:column; align-items:flex-start; text-align:left; max-width:100%; position:relative; background-size:cover; }
```

So a class that only sets `display:flex` on a basic Div still lays out as a column, its children shrink to content width, and `justify-content: space-between` appears to do nothing. (This is the "flex defaults to column" behaviour seen on earlier builds: it's the basic element's hidden CSS, not browser behaviour. Verify rendered output with `preview-post`/`preview-element` rather than assuming either way.)

**How to tell which family an element belongs to:** check the rendered class (`bde-f-` or `bde-`). In the element tree, fundamentals usually hold registered selectors (by ID). Older basic elements often hold loose class strings, and some of those are not registered selectors at all.

**Before styling — check**
1. **Read the hidden defaults.** Render the post or template with its CSS included, then read `element_default_css` for every basic element type you are about to style.
   - As of beta 9, the per-element CSS lookup returns Div, Text, Image, RichText and TextLink as "missing" (bug reported), so don't rely on it for those.
   - Custom elements (Brighter BD Elements) and other built-ins return correctly.
2. **Check every class you will touch.** Is it a registered selector? Is it used anywhere else on the site?
   - If a class is unregistered, scope a nested rule under a registered parent. Don't register a new global class just to style it.
   - **Before reusing an existing class on a new or rebuilt element, expand it and inspect its nested children** (`& > div`, `& > div:first-child` and so on), not just its own properties. Nested rules don't show on the element, and they reapply the old structure's layout to whatever the new element contains. On early-beta sites, assume a reused class carries baggage until you've checked.
3. **Read existing selector properties back before changing them.** Importing a selector replaces its properties; it does not merge (§13).

**While styling — declare, don't inherit.** Any class applied to a basic element must restate every layout property the element's defaults set: `display`, `flex-direction`, `align-items` and `width` (plus `justify-content` where it matters). Never write `display:flex` on its own against a basic Div. The explicit declarations win whatever the element type, so the rule still holds if the wrapper is later swapped to a fundamental.

**After styling — verify**
1. Read the selectors back. The import should report no dropped properties, other than ones you removed on purpose.
2. Check the result visually against a real record. For templates, render with a real product or post as context.
3. Purge LiteSpeed before judging the frontend (§13).

**When to swap or rebuild instead of restyling**

| Situation | Approach |
| --- | --- |
| Restyling a block that works structurally | Keep the basic elements and apply "declare, don't inherit". Lowest-risk option on live sites and the default. |
| Restructuring that block anyway, or fighting the basic wrapper's defaults on more than a few properties | Swap the wrapper to a fundamental Container, move the children into it, and give it a fresh role-named class. Reuse an existing class only if fundamentals already use it. |
| The section is being redesigned, not just restyled | Rebuild it from fundamentals, and delete the old section in the same pass. |

**Naming — don't encode the element family.** No family-specific prefixes such as `cns_f_` or `cns_b_`. Same reasoning as §1: a name says what a selector *is*, not how it is currently built. The family is already visible in the rendered class, a family prefix becomes wrong the moment a wrapper is swapped, and migration progress belongs in selector collections or folders.

*Origin: CNS single-product template, Oct 2026. The price block and specs box were shrinking and stacking because of the `.bde-div` defaults. Fixed with explicit layout declarations; no rebuild was needed.*

## 10. Design tokens

### Variables are the single source of truth

**Every token is a registered global variable.** Colours, spacing, radius, type sizes, weights, line heights, letter spacing, shadows, motion and font families live in Global Settings > Variables, so they can be picked in the builder. Register them with `insert-css-variables` (or a `:root` block passed to `insert-stylesheet`, which registers Variables); check what exists with `get-css-variables`. Reference with `var()` — never redefine a value inline once it's a token.

**Colours are Variables, not the Global Colours palette.** The 3.0 selector colour picker doesn't expose `colors.palette` swatches, only registered variables. Register every colour as a colour variable. On existing sites, move palette colours into Variables (same names and values), then empty the palette once everything is migrated. The palette is likely to be deprecated: once its colours are removed, new colours can't be added to it in the builder. Where `set-global-settings` needs a colour (`colors.background/text/headings/links`, button backgrounds), point it at `var(--c-…)`, not a raw hex. Don't populate the big palette swatch array — that's exactly what turned into "rebuilt a number of times, lots of CSS bloat" on Guerilla Steel (2026-08-16).

**Keep the global stylesheet as empty as possible.** Don't define tokens in a `:root {}` block in Global Settings > Code, and don't load fonts with `@import`: registering a font as a `font_family` variable makes Breakdance load it (§29). Move any remaining global CSS (base element styles, form and button styling) into global selectors, so it's visible and editable in the selector panel. Leave only what can't live anywhere else, such as `@keyframes`.

### Link variables, never type them into design inputs

**Never type `var(--x)` into a builder design-setting input** (a size, colour, spacing or weight field on an element or selector). Pick the variable from the input's variable picker instead.
- **Why:** a picked variable is stored by ID (`{var-<uuid>}`), so renaming the variable updates every place it's used. A typed `var(--x)` is plain text: rename the variable and that link silently breaks.
- **Exceptions, only when absolutely necessary:** a control with no variable picker, or a custom CSS block (gradients, multi-value shorthands). Keep these to a minimum.
- **AI/MCP work:** `insert-stylesheet` and `html-to-page` store `var(--name)` of a *registered* variable as a linked ID, so authoring through them is safe. Verify by reading the selector back (`get-css-selectors`, `include_properties`) and checking for `{var-…}`. Element `design` properties set with `edit-post` take the same `{var-<uuid>}` form.
- **Gradients are the trap:** `insert-stylesheet` parses `background: linear-gradient(… var(--x) …)` into the gradient control with the `var()` typed inside it. Use a linked solid colour (plus opacity if needed), or accept it as a documented custom-CSS exception.
- **When one is found:** flag it to Vanessa to fix or approve. Don't leave it silently.

### Naming standard — type prefix, then name

Tokens get a short **type prefix**, not the site prefix. The site prefix (§1) is for selectors only.

| Prefix | Holds | Examples |
|---|---|---|
| `--c-` | semantic colour — a role, see §11 | `--c-primary`, `--c-on-primary`, `--c-surface-alt`, `--c-primary-hover` |
| `--fs-` | font size | `--fs-sm`, `--fs-base`, `--fs-lg`, `--fs-h1` |
| `--sp-` | spacing: padding, margin, gap | `--sp-xs` … `--sp-2xl`, `--sp-section` |
| `--rad-` | border radius | `--rad-sm`, `--rad-md`, `--rad-pill` |
| `--ff-` | font family | `--ff-heading`, `--ff-body` |
| `--fw-` | font weight | `--fw-regular`, `--fw-semibold`, `--fw-bold` |
| `--lh-` | line height | `--lh-tight`, `--lh-body` |
| `--ls-` | letter spacing | `--ls-tight`, `--ls-caps` |
| `--sh-` | box shadow | `--sh-card`, `--sh-raised` |
| `--dur-` / `--ease-` | motion | `--dur-fast`, `--ease-out` |
| `--_` | **primitive** — a raw value, never applied | `--_orange-600`, `--_space-4`, `--_size-18` |

- **Step names:** t-shirt sizes (`2xs xs sm md lg xl 2xl 3xl`) for `fs`/`sp`/`rad` scales, or a role name when a value is tied to a job (`--fs-h1`, `--sp-section`). A scale uses one scheme, extended per §6.
- **Gaps are spacing.** No separate `--gap-` family; a layout gap uses `--sp-`.
- **Superseded names** (old agency table: `--text-*`, `--space-*`, `--radius-*`, `--gap-*`, `--transition-*`) are not used on new builds.

### Apply only semantic tokens; never `--_` primitives

Elements, selectors, global settings and component CSS reference **only semantic tokens** (`--c-`, `--fs-`, `--sp-`, `--rad-` and the rest of the table). A `--_` primitive appears in exactly one place: as the *value* of a semantic token (`--c-primary: var(--_orange-600)`). If you find yourself typing `var(--_` anywhere else, stop and use or create the semantic token instead.

**Why this gives about 90% of scoping's value.** Site-prefixing every token was buying two things: changing a value in one place, and keeping this site's design system from colliding with anything else. The semantic layer already gives the first: it is the only interface, so remapping a role or changing a primitive touches one variable, and the leading underscore marks primitives as private. Unprefixed semantic names add something scoping couldn't: a `bw-` component or a fleet component drops onto any site and picks up that site's values with no renaming. The ~10% given up is collision protection against third-party CSS that happens to use the same generic names. Breakdance's own variables are `--bde-*` and WordPress's are `--wp--preset--*`, so neither clashes; before registering on a site, check `get-css-variables` and the rendered CSS for plugin variables already using `--c-`/`--fs-`/`--sp-`/`--rad-`.

**Primitives are optional.** Create a `--_` primitive only when one raw value feeds more than one semantic token, or a scale is generated from a base value. Otherwise the semantic token holds the value directly (`--c-primary: #e8541f`) — no tier for its own sake. Don't build a full raw palette underneath by habit: it doubles the variable count for no gain on a small-business site. Register primitives in their own collection, "Primitives (don't apply)", so they're visible in the picker but plainly off-limits. Primitive names may describe the value (`--_orange-600`, `--_space-4`) — that's their job; §11's no-hue rule governs everything else.

**Verify on first use per site** that the relevant Breakdance variable type accepts `var(--_x)` as its value. The `-t` pattern below proves it for text variables; colour, number and size types are not yet confirmed. If a type won't take a `var()` value, that token stays single-tier.

### Variable-type mismatch workaround (`-t` pointer variables)

Some builder controls only list one variable type: F-Text's font-weight control takes text (T) variables while F-Text Link's takes number (#) variables, even though both are the same CSS property. Until Breakdance fixes it:
- The `#` variable is the single source of truth and holds the value (`--fw-semibold: 600`).
- A matching text variable with a `-t` suffix holds only a pointer to it (`--fw-semibold-t: var(--fw-semibold)`), kept in a separate "(T aliases)" collection.
- Never put a value in a `-t` variable; only ever change the `#` one.
- Use the same pattern, suffix and collection anywhere else the mismatch shows up. When Breakdance fixes it, delete the aliases collection.

### Existing sites and intake

- **Sites already built with site-prefixed tokens** (`--cns-…`, `--gs-…`, `--pfs-…`) keep them. Don't rename tokens that elements already reference just for tidiness — on Guerilla Steel (2026-08-17), renaming ~15 tokens plus every reference across the CSS and mockup HTML was pure mechanical risk with no functional upside. Consistency *within* a site matters more than cross-site uniformity.
- **New builds and full rebuilds use this standard.** That includes claude-design intake (§14): map the intake's token names to the standard at registration time, before any element references them — renaming then is free.

## 11. Colour naming — semantic only

**Name colours by the job they do, never by what they look like.** A colour token's name must stay true if its value changes. `--c-primary` survives a rebrand from orange to teal; `--c-orange` becomes a lie the moment it changes. So no hue or shade words in semantic colour names: no `blue`, `orange`, `sand`, `charcoal`, `navy`, `forest`, and no numbered shade scales (`-100`…`-900`). Those belong only in `--_` primitives (§10), which are never applied.

**Semantic tier always, primitive tier only when it earns its place.** For colours that means a `--_` primitive only when one raw colour genuinely feeds several roles. The full rule is "Primitives are optional" in §10.

**Pattern:** `--c-{role}` with an optional `-{variant}` for state or strength.

Core roles (use these names; add only what the site actually needs):
- `primary` — main brand colour (buttons, key links, brand moments)
- `on-primary` — text/icons sitting on `primary`
- `accent` — secondary highlight (badges, small emphasis, hover moments)
- `on-accent` — text/icons sitting on `accent`
- `text` — body text
- `text-muted` — secondary text, captions, meta
- `heading` — only if headings differ from `text`
- `bg` — page background
- `surface` — cards, panels sitting on `bg`
- `surface-alt` — alternating section band
- `inverse-bg` / `on-inverse` — dark (or contrasting) sections and the text on them
- `border` — dividers, input borders
- `success`, `warning`, `error` — form and status feedback, when needed

Variants describe state or strength, not lightness: `primary-hover`, `primary-soft` (tint used for backgrounds), `primary-strong`. Each variant is its own token.

**Same rule for utility classes.** A colour utility references the role, not the hue: `.bg-surface-alt`, `.text-muted` — not `.bg-beige`, `.text-grey`. (Lightness modifiers like `.bg-dark-10` from §1 are fine; they describe an adjustment, not a hue.)

## 12. Breakpoints — optimise down to 350px

Active mobile users typically sit at 393px down to 375px. Optimise layouts down to 350px, and add a custom 350px breakpoint below Phone Portrait (479px) on new sites and rebuilds.

## 13. Editing safety

**Deleting a selector strips its class from every element.** Breakdance stores an element's classes as selector IDs, so deleting a selector that is in use removes that class from every element using it. Never delete a selector that is used on any element. To retire a duplicate or generic class that's in use, rename it within its component's rename pass, so the elements are updated in the same edit.

**Reload the builder before editing after an AI change.** The builder saves its whole in-memory copy of selectors and variables, so a tab opened before an AI or MCP change can overwrite that change on save. Refresh the builder before testing or editing whenever changes have been made outside it.

**Importing a selector replaces its properties; it doesn't merge.** `insert-stylesheet` against an existing selector replaces its whole rule. Read the existing properties back first (`get-css-selectors` with `include_properties`), include the ones you're keeping in the import, and read the selector back afterwards to check nothing was dropped (CNS single-product template, Oct 2026; again on the §39 `code` rollout, 2026-11-30).

**Snapshot before bulk changes.** Before deleting or bulk-editing selectors or variables, export the raw Breakdance options (selectors, variables, collections, global settings) to a JSON file outside the web root, so a single option can be restored without a full database restore.

**Purge after writes.** After any write that changes CSS output, purge the LiteSpeed cache so the live site picks up the regenerated Breakdance CSS.

## 14. Claude design system intake

Site rebuilds increasingly start from a "claude design" folder — design work produced in a separate Claude session/project (claude.ai or another Claude Code project) with no access to the Breakdance environment, MCP tools, or these skills. Treat its output as design intent to translate, not implementation instructions to execute literally.

**Rules:**
- **These conventions win on conflict.** If a claude-design directive contradicts a rule in this skill, or would make the Breakdance implementation meaningfully more complex for no real benefit, don't follow it blindly — rethink the approach, or ask Vanessa. Token names are the common case: map them to §10's standard on intake.
- **If a website-level project rule conflicts with a claude-design file, ask** — don't silently pick a side.
- **The folder arrives with its full design history, not just the final answer.** Iteration rounds, abandoned variations and scratch work usually sit alongside the current deliverable. First task is always to work out what's canonical vs superseded — check what the mockup pages actually reference (unreferenced folders/files are a strong signal of superseded work); don't assume the newest-looking or largest files are current. Vanessa will usually point at the right starting point; treat that as a strong signal, but still verify.

**Three intake shapes**, roughly in increasing completeness:
1. **Design system only** — `tokens.css`-equivalent + usually a markdown doc + often a mockup site. May arrive as React-like components rather than plain HTML unless it's been packaged/bundled.
2. **Mockup only** — pages or a full site (React or bundled/standalone HTML), no separate formal token file.
3. **Both** — a mockup *and* a project-level design-system/token file. Richest case: build the token/component CSS layer from the design-system file, then convert the mockup pages via `html-to-page`, reusing those classes rather than inventing new ones per page.

Confirmed on Guerilla Steel (2026-08-17): the design-system file was already written with Breakdance-adjacent conventions in mind (real `<img>` never `background-image`, max-2-fonts-per-hero, semantic role-based colour naming) — so alignment issues aren't guaranteed, but always verify.

## 15. Never hand-write internal Breakdance property JSON — author as CSS and let it parse

Global CSS selector properties (the `breakpoint_base.layout/size/spacing/...` shape returned by `get-css-selectors`) and element `design` blocks are Breakdance's internal representation, not a documented format to author directly. Guessing key names by pattern-matching neighbouring properties (e.g. inventing `grid.simple_grid_template_columns` / `grid_auto_flow` instead of the real `grid.enable_advanced_mode` + sibling `grid_template_columns` array) produces a selector that looks schema-plausible but is wrong. The compiler silently drops what it doesn't recognise (class applies, no visible styling) and can throw on save.

**Rule:** author global selector CSS through `insert-stylesheet` (plain CSS — let Breakdance's parser build the internal shape), never by constructing the `properties` object by hand. For element `design` properties, always call `get-element-schemas` first and match its shape exactly — don't infer one property's shape from how a *different* property looks.

**Why it matters even when the save "succeeds":** the malformed shape still gets written to the DB (that internal format isn't schema-enforced the way `edit-post` enforces element content/settings), so the bad selector sits there quietly not rendering. Confirmed on Guerilla Steel Stables (2026-08-17): `gs_singlehead__inner`'s grid properties used invented keys matching none of the site's other 200+ selectors; fixed by rewriting it as plain CSS via `insert-stylesheet` against the same selector id.

## 16. A visible "Array to string conversion" 500 on save doesn't mean the save failed — verify before assuming data loss

`breakdance_save` (native builder save, `admin-ajax.php`) throwing `Ajax Handler Error: ... Array to string conversion ... in ".../plugin/ajax/api.php"` on a specific compiled-template hash/line can happen *after* the database write already succeeded — the crash is in building the response, not the write. Confirmed twice on Guerilla Steel Stables (2026-08-17), different templates (single-post, archive), same signature: both times `get-post-tree`/`get-css-selectors` showed the edit persisted exactly as sent, and `preview-post` (with `include_css`) rendered it correctly.

**Don't panic-resave or assume corruption.** Check before doing anything destructive like restoring a backup:
1. `get-post-tree` / `get-css-selectors` (with `include_properties`) — did the edit persist?
2. `preview-post` with `include_css` — does it render and compile without error now?
3. If both are clean, diff what you just touched against §15's pattern (an invented/malformed property shape) or against `get-element-schemas` for the element involved.
4. Only if the shape genuinely validates and still throws is it worth treating as a Breakdance bug — and even then, reproduce it via an actual builder-UI action before reporting, since properties set through `edit-post`/raw stylesheets can create schema-valid combinations a human clicking through the UI would never produce. Don't file speculative reports on a single MCP-driven repro (the 1% rule — Vanessa doesn't want to be the account that reports every non-bug).

**Where to find the trace (confirmed 2026-08-18, 3.0.0-beta.4):** don't bother with `WP_DEBUG_LOG` — Breakdance runs its own `set_exception_handler()` (bundled Whoops, `error-reporter/error-reporter-ajax-handler.php`) that intercepts the exception before PHP's native logging, so nothing lands in `debug.log`. That handler puts a full stack trace with per-frame snippets straight into the failing AJAX response as `error.trace` (file, line, function, class); the toast/console text is just `error.message`. Capture the *full* response body (Network tab, Query Monitor's AJAX panel, or `read_network_requests` when driving the browser).

**Root cause traced:** tied to saves that include `oxySelectors` (the global-classes system new in 3.0). `data/save.php::save_document()` writes the tree to postmeta first (safe), then calls `saveSelectors()`, which writes to `wp_options` (also safe) before `generateCacheForGlobalSettings()` — and *that* CSS rebuild, through Breakdance's Twig compiler (`render/twig.php::runTwig()`), throws. Because the exception isn't caught inside `save_document()`, `wp_update_post()` (modified date, revision) and `generateCacheForPost()` (this post's cached CSS/HTML) never run for that save. Not yet isolated to one specific selector.

## 17. Second `html-to-page` pass on the same page — clear first, or target explicitly

`html-to-page` defaults to `parent_id: 1` (root) and appends at the end — it does NOT replace existing content. For a corrective/second pass, either delete the existing top-level tree first or pass an explicit `parent_id`/`position`; otherwise the old draft's elements stay as extra leading top-level siblings, rendering above the real content. Confirmed on Guerilla Steel (2026-08-17): Home, Standard Stable Kit and Contact each got a second build appended after the first, leaving 4–11 leftover draft sections per page ahead of the real ones.

**Diagnostic tell:** the old sections' classes reference selector IDs that don't exist in `get-css-selectors` (shown in the builder as class chips reading "(deleted)"). Confirm with `get-post-tree`, cross-referencing every `meta.classes` id against `get-css-selectors`, and check whether the orphans cluster in a contiguous leading block of top-level siblings — that means leftover draft content, not a selector problem. Fix is a plain `edit-post` delete on those top-level element ids; the correct content is already right behind them.

**Other `html-to-page` follow-ups.** Each has one home; check them after every build:
- `id="…"` lands as a custom attribute → move it to `settings.advanced.id` (§19).
- `<img>` lands as a URL image with `lazy_load: true` → re-point to the media library, keep `width`/`height` (§25), set `sizes` in grids (§28).
- `&` is stored as the literal text `&amp;` → re-set those fields with `edit-post` (§26).
- Business-info links and labels → `bd-href` / `bd-bind` markup (§24).

## 18. Adding a Container via the builder UI auto-names its class `container-N` if left unrenamed

Confirmed 2026-08-18 on 3.0.0-beta.4: a Container added through the visual builder gets a generic class like `container-1`, `container-2`… if not renamed. These carry no prefix or role, so they're easy to mistake for orphaned leftovers (the first read on Guerilla Steel) — they're just the builder default. Rename on creation to a real role-based name (§1); if one's already loose in the selector list, rename in place (check `get-css-selectors` for where it's applied first) rather than deleting it blind.

## 19. Element ID goes in the dedicated `settings.advanced.id` control, not the `attributes` array

Confirmed 2026-08-18 on 3.0.0-beta.4: element schemas have a first-class `settings.advanced.id` property, separate from `settings.advanced.attributes`, and the builder UI now rejects `id` through the attributes control ("ID is not allowed here, use the dedicated control"). Earlier Guerilla Steel section ids were set via `attributes: [{"name":"id","value":"..."}]` and rendered fine, but couldn't be hand-edited; all were migrated to `settings.advanced.id` with `attributes` cleared to `[]` (avoiding a duplicate `id=`).

**How to apply:** give any element an HTML `id` via `settings.advanced.id`, never `{"name":"id",...}` in `attributes`. Migrate old attributes-array ids opportunistically when touching an element rather than leaving both mechanisms mixed on a page.

**`html-to-page` uses the old path.** A plain `id="..."` attribute in `html-to-page` markup (`<section id="proof">`) is imported as a custom `id` attribute in the deprecated `attributes` shape, not the element's ID control (seen again on Armstrong, 2026-10-07). Any section built that way with an `id` needs the follow-up `edit-post` migration (set `settings.advanced.id`, clear `attributes` to `[]`) before Vanessa can safely hand-edit it.

## 20. Footer/header elements render with an infixed auto-class — don't hand-write `bde-text-link` etc. in scoped CSS

Confirmed 2026-08-18 on Coastal Native Supply: elements inside a `breakdance_footer` (and presumably `breakdance_header`) template render auto-classes with an extra infix — `bde-f-text-link`, `bde-f-container`, `bde-f-container-link`, `bde-f-svg-icon2` — not the plain page-context `bde-text-link` / `bde-container`. A selector written against the plain class inside a footer/header scope silently never matches, and the element falls through to a less-specific rule (often the global link colour).

**Rule:** don't hardcode Breakdance's element-type auto-class inside footer/header-scoped CSS. Use a structural/tag selector — `.footer .col a` rather than `.footer .col .bde-text-link`. If you really need the auto-class, confirm it with `preview-post`/`preview-element` first. For the `bde-` (basic) vs `bde-f-` (fundamental) element families in general, see §9.

## 21. Footer/nav text — never heading tags, always text-only

Structural/UI text that isn't page content — footer column titles ("Plants", "Trade"), a brand name repeated in the footer, sidebar labels — must never render as `<h1>`–`<h6>`. Each one pollutes the page's real heading outline, hurting SEO (heading structure is read as content hierarchy) and screen-reader navigation (users jumping by heading land on "Trade" instead of real sections). Use `<div>`/`<p>`/`<span>` with a class carrying the visual weight.

**How to apply:** give the label a dedicated class (reuse an existing one where the style exists — check `get-css-selectors` first) and set `settings.advanced.tag` to a non-heading tag. Confirmed on Coastal Native Supply (2026-08-18): footer titles had been `h5`/`h6` purely to inherit typography from a bare tag selector; switched to `div`. The first reassignment to `.footer-title`/`.footer-sec-title` looked right (tag was `div`, no error) but the classes never rendered — see §22. Don't trust "the tag changed and nothing errored"; check the rendered class list (§22, "Verify by reading the rendered class list").

## 22. `meta.classes` needs a flat class-selector ID — a nested/descendant selector's ID doesn't resolve to an assignable class

The real bug behind §21's first attempt: `.footer-title` and `.footer-sec-title` had been authored as **nested/descendant selectors** — `.footer .footer-title`, registered as a child under `.footer` (what `& .footer-title` inside a `.footer { }` block produces, and what `get-css-selectors` returns as a `children[]` entry with its own `id`). Assigning that child's `id` via `meta.classes` does **not** work — Breakdance can't resolve a nested selector's id to a standalone class name. The element gets no class at all and silently falls back to default styling, while its tag/tree looks completely correct.

**Rule:** before assigning a selector id via `meta.classes`, confirm it's top-level in `get-css-selectors`' `selectors[]` with `"type": "class"`, not inside another selector's `children[]`. If the style only exists nested, rebuild it as a flat class (`.name { ... }` via `insert-stylesheet`), reassign every element to the new id, then delete the old nested selector. Confirmed on Coastal Native Supply (2026-08-18): both footer classes rebuilt flat, five elements reassigned, dead nested selectors deleted.

**Verify by reading the rendered class list.** `class="bde-f-text-42-100 bde-f-text"` with the expected custom class absent is the tell — cross-check every assigned class id against the literal class name in rendered HTML.

## 23. Slider/carousel pagination dots — no visible text, `aria-label` only

A pagination dot is a visual affordance sized by CSS, not content — it should never show visible text like "Slide 1". The accessible name comes from `aria-label` on the button/link (`aria-label="Slide 1"`); `aria-label` fully replaces the computed accessible name, so inner text is redundant at best.

**Trap:** Breakdance's `FTextLink` renders a literal "Click Here" fallback on the live front end when its `text` property is empty. Set `text` to a single non-breaking space instead — non-empty enough to suppress the fallback, visually blank, with `aria-label` carrying the name. Confirmed on Coastal Native Supply (2026-08-18), hero slider dots using `EssentialElements\FTextLink` with `tag: "button"`.

## 24. Business facts (phone, email, name, ABN) come from SCOS Business Info — never hardcoded

Stated by Vanessa 2026-10-07. Phone, email, business name and similar facts live once in SCOS Business Info (`scos_biz_*` options, Site Essentials → Business Info module) and every element reads them dynamically. Changing the number is then one option update, not a hunt through templates.

- **Visible text:** `[business_info setting="phone_number"]` (or `email`, `business_name`, …). Copyright line: `[site_copyright]`. Typed into a Fundamental text or link (FText / FTextLink) these render literally: bind them through the PHP dynamic field instead (§30).
- **`tel:` / `mailto:` hrefs:** Breakdance dynamic data → PHP return (or the equivalent shortcode with dynamic-data safety off). Strip spaces so `+61 400 000 000` becomes `tel:+61400000000`:

```
[breakdance_dynamic field='phpreturn' params='{"code":"$phone = get_option('scos_biz_phone_number');\n\n// Optional: Clean up any accidental spaces the user might have saved\n$clean_phone = str_replace(' ', '', $phone);\n\nreturn 'tel:' . $clean_phone;"}']
[breakdance_dynamic field='phpreturn' params='{"code":"$email = get_option('scos_biz_email');\n\n// Optional: Clean up any accidental spaces the user might have saved\n$clean_email = str_replace(' ', '', $email);\n\nreturn 'mailto:' . $clean_email;"}']
```

  `sms:` links use the same pattern with `return 'sms:' . $clean_phone;`. For a pre-filled SMS add `?body=` + urlencoded text, not `?&body=`: the `&` gets double-escaped (§30).
- **In `html-to-page` markup** (verified 2026-10-08): link `<a bd-href="phpreturn" bd-params='{"code":"return \"tel:\" . str_replace(\" \", \"\", get_option(\"scos_biz_phone_number\"));"}'>` and label `<span bd-bind="shortcode" bd-params='{"shortcode":"[business_info setting=\"phone_number\"]"}'>`. Social profile URLs: `bd-href="shortcode"` with `[business_info setting="social_link_linkedin"]` (also `_facebook`, `_instagram`, `_youtube`, `_twitter`, `_pinterest`). `beforecontent` in `bd-params` prefixes text ("Call ").
- `breakdance_dynamic` is only registered during a Breakdance front-end render: `do_shortcode()` from WP-CLI returns it unexpanded. Verify with `preview-post` (the rendered text and href), not `wp eval` and not by reading the stored value.
- Field reference: the SCOS source, `site-essentials/Modules/BusinessInfo/views/settings.php` (every field shows its `scos_biz_*` key) and `views/shortcodes-reference.php` (shortcode settings). The old public docs page `/software/business-information/` was retired 2026-12-18. On a site, `wp option list --search="scos_biz_*"` shows what's set. Option keys are `scos_biz_` + the field id (`phone_number`, `email`, `business_offering`, `service_area`, `provider_mobility` static/dynamic, `price_tier` literal `$`–`$$$$`).

## 25. Images in AI builds — the fundamental Image element

Stated by Vanessa 2026-10-07: placeholder and real images go in Breakdance's fundamental Image element (the AI-preferred image element; confirm its slug with `get-element-slugs`, and check which element `html-to-page` maps a plain `<img>` to, on first use per site), never as a CSS background (§3) or a custom wrapper. Placeholders are real `<img>` elements with final dimensions, `alt` and loading/fetchpriority set, so replacing one later is only a media swap.

`html-to-page` maps a plain `<img>` to `EssentialElements\FImage` (confirmed on Armstrong, 2026-10-07), but as `from: url` with **`lazy_load: true`**, whatever `loading` attribute the HTML had. Afterwards, re-point every image to the media library with `edit-post` (`content.image = {from: "media_library", media: {id}, alt: "from_media_library", lazy_load: false}` for above-the-fold images, `true` below; ATF images also need the LiteSpeed exclude class, §3), and clear the leftover `width`/`height` attributes. The library form gives srcset and real alt text.

**Every image gets `width` and `height`** (stated by Vanessa 2026-12-17), so Lighthouse doesn't flag missing dimensions and the browser can reserve the space (no layout shift). Use the image's real pixel size for the attributes. When CSS scales the image or crops it with `object-fit: cover`, keep the attributes and let CSS do the sizing (`height: auto` for a scaled image, the container's size for a cover image). After clearing the leftover custom attributes above, check the rendered `<img>` still carries `width` and `height` from the media library; if not, add them back as attributes.

## 26. `html-to-page` stores `&` as the literal text `&amp;`

Confirmed 2026-10-08 on Brighter Websites: any `&` in `html-to-page` markup, typed raw or as `&amp;`, is saved into the element's text as the five characters `&amp;`. Browsers still display "&", so the front end looks right, but the builder field shows `&amp;` and a later hand edit can double-escape it.

**After any `html-to-page` build whose copy contains `&`,** follow up with `edit-post` and set those text fields again with a plain `&`. `edit-post` stores it correctly. Check with `preview-element`: a correct field renders a bare `&` in the HTML; a double-encoded one renders `&amp;`.

## 27. Legacy string classes (`settings.advanced.classes`) can't be edited through the MCP

Confirmed 2026-10-08 on Brighter Websites: older Essential elements (e.g. `EssentialElements\Section`) can hold classes as a plain string array in `settings.advanced.classes`, not as selector IDs in `meta.classes`. `get-post-tree` shows them, but `edit-post` rejects any write to that key (not in the element schema), so the MCP cannot add or remove them. GA tracking classes like `ga-hrcy-*` commonly live here.

**To retire one:** remove it in the builder (Advanced > Classes), or neutralise it at the source (pause the GTM trigger that listens for it). It also goes when the section is rebuilt from Fundamentals. Don't try to delete a matching global selector to remove it: the string class isn't linked to the selector and keeps rendering.

## 28. Grid images — set a real `sizes` attribute, or the browser downloads the full-size file

Confirmed 2026-10-08 on Brighter Websites: a media-library image in the Fundamental Image element renders WordPress's default `sizes="(max-width: {full}px) 100vw, {full}px"`. In a multi-column grid that tells the browser each image is full-viewport wide, so desktop pulls the 1200–1800px original for a ~300px tile.

**When an image sits in a grid or column,** add a `sizes` entry in the element's attributes (`settings.advanced.attributes`) that matches the layout, e.g. `(max-width: 1023px) 50vw, 25vw` for a 4-up grid that drops to 2-up at tablet portrait. It replaces the default cleanly (verified with `preview-element`; no duplicate attribute). Full-width heroes keep the default.

Also: a `get-post-tree` snapshot of `media.alt` can be stale or empty. Check the rendered `alt` with `preview-element` before reporting missing alt text.

## 29. Fonts — selection, tokens and loading

The one home for fonts. The above-the-fold font-file budget (hero max 2 files, menu matches the lede) is §4; the `--ff-` prefix is in §10's table.

### Selection (design stage)

Stated by Vanessa 2026-12-17.
- **Favour variable fonts when a family will be used in many styles.** Count the weights, plus italic and any other styles, that individual URLs are likely to use. Past roughly 6, a variable font (one file for the whole range) beats a static family (one file per style).
- **Self-host fonts where possible.** Starting on Google Fonts is fine, but plan to switch to locally installed files. Breakdance's Google Fonts URL requests every weight and style of a static family (Barlow: 18 files); self-hosting, or a filter on `breakdance_google_fonts_url`, is a Stage 6 performance item (Armstrong, 2026-10-07).

### Fonts are always tokens

- **At minimum `--ff-heading` and `--ff-body`** (§10 naming) (Vanessa, 2026-12-17).
- **Selectors set `font-family` through the token, never the family name.** Then switching from Google Fonts to local files, or changing a font, is one edit to the token, not a hunt through every selector (Vanessa, 2026-12-17).
- **A token holding a font must be a `font_family` variable** (value `gfont-<slug>`, e.g. `gfont-bigshoulders`), not `text`. A `:root { --ff-heading: 'X' }` passed to `insert-stylesheet` can register it as text, and then Breakdance never adds the font to its dependency list. Fix or create it with `insert-css-variables` (`type: "font_family"`); re-importing the same name through `insert-stylesheet` does not change its type. Check with `get-css-variables` (the `type` field) (Armstrong, 2026-10-07).

### When a font doesn't load

Learned on Armstrong, 2026-10-07. The heading font silently fell back to a serif, for three stacked reasons:
- **The family name must match Breakdance's list** (`plugins/breakdance/plugin/fonts/integrations/google-fonts/google-font-list.json`). Google renamed some families. "Big Shoulders Display" is now **"Big Shoulders"** (variable, opsz axis), and the old name loads nothing. When a font doesn't load, check the list before anything else.
- **The token was registered as `text`, not `font_family`** — see "Fonts are always tokens" above.
- **SCOS sites: the Site Essentials Tweaks module must be on** or no Google Font loads at all. Legacy brighter-core strips every `fonts.googleapis.com` link unconditionally, and only the Tweaks module unschedules that. Enable Tweaks with `remove_google_fonts` off. See the new-wp-site skill.

## 30. Shortcodes don't run inside FText / FTextLink — use the PHP dynamic field

Text typed into a Fundamental text or link (`[site_copyright]`, `[business_info setting="…"]`) renders literally. Bind it instead: `text` = `[breakdance_dynamic field='phpreturn' params='{"code":"return some_function();"}']` plus `text_dynamic_meta` (same for `url` with `url_dynamic_meta`). Call the shortcode's PHP callback directly (`brighterweb_business_info_shortcode(array("setting" => "phone_number"))`, `brighterwebsites_copyright_notice(array())`): `do_shortcode("[…]")` inside the shortcode would break it on the `]`.

Quoting inside `params`: use JSON-escaped double quotes for PHP strings and `'` for an apostrophe. A raw single quote ends the `params='…'` attribute. `sms:` links: use `?body=`, because the `&` in `?&body=` gets double-escaped to `&amp;amp;`. Verify as in §24 (`preview-post`, rendered href).

Where the business facts come from, and the `tel:`/`mailto:` patterns: §24.

## 31. A `display: none` base kills grid/flex properties set at that breakpoint

When a class's base breakpoint is `display: none` and a smaller breakpoint switches it to `display: grid` (a phone-only bar), Breakdance does not emit the base `grid-template-columns` at all. Restate the grid/flex properties inside the breakpoint that sets `display` (Armstrong call bar, 2026-10-07).

## 32. Element IDs from HTML land as custom attributes — moved to §19

Merged into §19 ("`html-to-page` uses the old path") on 2026-12-18.

## 33. Site-wide JS: Custom Code slots, pushed from a local file

Site JS (sliders, motion) goes in Breakdance Settings > Custom Code: `header_code` for raw `<style>` that needs at-rules or media queries the stylesheet importer drops (`@view-transition`, `prefers-reduced-motion`), and `footer_code` for scripts. Keep the source in `<slug>/build/js/`. Self-host libraries (GSAP, Lenis) in `uploads/<prefix>-js/` with `defer`, and put inline code inside a `DOMContentLoaded` listener so it runs after the deferred files. For anything over a few hundred bytes, don't paste it into `set-settings`. Instead scp the file to the site user and run `wp eval-file` with `update_option('breakdance_breakdance_settings_tracking_code_footer', json_encode($str))` (or `_header`). Breakdance stores both options as JSON-encoded strings (Armstrong, 2026-10-07).

## 34. ImageComparison isn't accessible: use the custom before/after slider

Breakdance's ImageComparison renders background-image divs: no `alt`, no keyboard support. Use two FImage elements in a `.<prefix>-ba` frame (after first, before on top with `clip-path: inset(0 calc(100% - var(--pos)) 0 0)`), plus a small script. A native `input[type=range]` (opacity 0, `pointer-events: none`) handles keyboard and screen readers, pointer events on the frame handle drag and tap, and `touch-action: pan-y` keeps vertical scrolling. Reference implementation: `Website-build/armstrongdetailing/build/js/aamd-ba.js` + the `.aamd-ba` block in `build/css/components.css`.

## 35. Loop empty states need a Global Block

PostsLoop's "when empty" (`content.repeated_block.advanced.when_empty`) takes a Global Block ID. Without one, a search with no hits renders a blank section. Create the block (`create-reusable-global-block` + `html-to-page`) and set it on every archive/search loop.

## 36. Single article template: `.note` and `.update` in the content area

Two unprefixed utility classes (§1 test: same job on any site), styled only inside the single-post template's content area, so they never leak into pages:

- **`.note`**: a comment or note under something, such as a caption-style remark below a table. Goes on the paragraph itself.
- **`.update`**: an update added to an existing article. One paragraph: put the class on the paragraph. More than one paragraph: wrap the paragraphs in a group (`<div class="update">`) and put the class on the group, not on each paragraph.

Scope both through the content-area wrapper in the template (e.g. `.<prefix>-article__content .note`). Style the `.update` group so it reads as one block whatever it holds (headings, lists, several paragraphs), not as separately boxed paragraphs (Vanessa, 2026-10-25).

## 37. H1 first in the DOM — hero images and overlays come after the content

AI answer engines (ChatGPT search via Bing, Perplexity) don't read the whole page. They read a stored summary built from roughly the first 200 words of extracted text, and an image's alt text counts as words. A hero image placed before the H1 makes the photo description the first thing in that summary, ahead of the heading, the lede and the brand name. FanOutFox caught this on 100up (2026-10-31): ChatGPT's cached snippet of /off-grid-installation/ started with "Image: Ground-mounted solar panel array…".

Rule for every hero / above-the-fold section:
- **DOM order:** H1 → lede → CTA/actions, then the image and overlay elements **last** in the section. This applies whenever an image is the background of a hero / ATF section (restated by Vanessa 2026-12-15). Get the visual stacking from CSS, not source order: section `position:relative`, image and overlay `position:absolute; inset:0` with `z-index` 0/1, content wrapper `position:relative; z-index:2`. Moving the elements then costs nothing visually. The image itself follows §3 and §25.
- **Keep meaningful alt text** on real photography. Don't fall back to `alt=""` to dodge the problem: once the DOM order is right, the alt no longer leads the summary. Never leave the alt *missing*: Breakdance drops the attribute when the media-library alt is empty, and screen readers then read the filename. Check the featured image's alt whenever a hero is bound to `post_featured_image`.
- **Name the brand in the first ~100 words of body text** (H1, lede or first paragraph), so the extracted summary names the business. On sites with tuned copy (NeuronWriter on 100up), propose the wording; don't rewrite.
- **Verify on the rendered front end:** strip script/style/header/nav, render images as `[Image: alt]`, and check that no `<img>` comes before the `<h1>` and that the brand appears in the first 200 words. A shared hero global block fixes every page in one edit (100up: block 4727).

## 38. Enquiry and quote forms: tick "SCOS: Save lead"

Stated by Vanessa 2026-11-28. Every enquiry or quote form gets the Breakdance action **"SCOS: Save lead"** under Actions After Submit (slug `scos_save_lead`). Newsletter, job-application, login, search and Woo forms don't. The action is what makes a submission a lead; no tick, no lead.

**Why:** since SCOS #319 (2026-11-28), `generate_lead` is sent server-side over the GA4 Measurement Protocol, triggered by a row in the SCOS lead table (`scos_lead_recorded`). Only forms with the action write that row, and only after Breakdance's honeypot, CSRF, reCAPTCHA and field validation pass. Once `se_ga4_mp_api_secret` is set (Analytics settings), the browser stops firing `generate_lead`, so **a form without the action sends no `generate_lead` at all** — the conversion silently disappears from GA4. Before the secret is set, the browser falls back to firing on Breakdance form success, which hides a missing tick until the day the secret goes in.

**How to apply:**
- Needs the SCOS Agentic module on (it registers the action). If the action isn't offered in the form's actions list, check that module before anything else.
- Add the action with `edit-post` on the form element (see the form-edit memory: edit-post keeps the dynamic meta), and keep the existing email/webhook actions alongside it.
- Verify per form: `Lead_Store::form_saves_leads( $post_id, $form_id )` via `wp eval` returns true, or read `actions.actions` in the form settings for `scos_save_lead`. The Agentic settings screen also warns when the site's enquiry form doesn't save leads.
- After setting the MP secret on a site, audit every enquiry/quote form (pages, popups, global blocks, templates) for the tick, then submit one test and check it lands in the lead table and GA4 DebugView/Realtime.
- Source: SCOS `site-essentials/Modules/Agentic/Lead_Form_Action.php`, `Modules/Analytics/GA4_Server_Events.php`.

## 39. Every site: `code` tag selector with `word-break: break-all`

Stated by Vanessa 2026-11-30. Every Breakdance site carries a **tag** selector `code` (compiles to `code{…}`, not the class `.code`) with at least:

```css
%%SELECTOR%% { word-break: break-all; }
```

**Why:** long unbroken strings in `<code>`, such as the SCOS enquiry prefill URLs on "For AI Agents" pages (`/contact/#scos-enquiry&name=NAME…&access_notes=ACCESS_NOTES`), don't wrap and blow out the layout on mobile.

**How to apply:**
- Fresh site: `breakdance-insert-stylesheet` with `code { word-break: break-all; }`. Breakdance stores it as `:selector {…}`, which is the same thing as `%%SELECTOR%%`. No connector yet? Call the same ability over WP-CLI (see `new-wp-site` step 4b).
- Before adding, check `get-css-selectors` for an existing `code` selector at **any nesting level**. If a tag `code` already exists, add the property to it rather than duplicating it, merging in its existing properties (`insert-stylesheet` replaces the whole rule, §13). A **class** `code` (`.code`) is a different selector: leave it and add the tag one beside it (Armstrong and Daylesford have both).
- Nested rules like `x > & code` inherit the global rule; only add `word-break` to them if they override it.
- Verify: `wp-content/uploads/breakdance/css/selectors.css` contains `code{word-break:break-all}` exactly once.
- Fleet rollout done 2026-11-30 on every site except pawsforsupport (connector not signed in, no SSH).

## 40. Brighter BD Elements — replace retired ones, handle SCOS elements with care

### Plugin versions differ between sites

Around 12 client sites run the Brighter BD Elements plugin, and they aren't on the same version. Versions were never tracked properly in the plugin, so the header comment and version number don't reliably tell you what code a site is running. Don't assume a site matches the git repo (`brighterwebsites/bd-brighter-elements`), or that two sites match each other. Bringing every site up to the current version isn't practical: it would mean diffing roughly 12 installs by hand. So the working rule is to converge each site *as you touch it*, not all at once.

### Current vs retired elements

Current. These are fine to use on new builds and rebuilds:

- `Scos_*` (Aggregate Review, Breadcrumbs, FAQs, Review Card, TL;DR). They output SCOS data and schema, so there's no fundamental equivalent. See the cautions below.
- `Accordion_Content_Extended`
- `TableRows`, `Table_Cell`, `Table_Text`
- `Text_Extended`

**Retired. Never place these:** `Definition`, `Definitions_Box`, `Description_Text`, `Extended_Wrapper`, `Section_Simple`, `Summary`.
- Fundamental elements replaced them.
- From plugin v0.3.5 they're hidden from the builder's Add panel (`addPanelRules => ['alwaysHide' => true]`), but they stay registered so existing pages keep rendering.
- Sites on older plugin versions will still show them in the Add panel.
- MCP element lookups may still list them on any version.

### When you find a retired element on a page — replace it with fundamentals

This is the default, not an option. Don't restyle a retired element in place, even when the block works. Its CSS and markup depend on whichever plugin version that site happens to have, so any fix only holds for that one site.

1. Note the element's current visual result (screenshot or render) and the classes and selectors it carries.
2. Rebuild the block from fundamental elements. Apply the existing role-named classes only if §9's "check before reusing a class" passes. Otherwise create a fresh role-named class.
3. Delete the retired element in the same pass, so the page never holds both versions.
4. Verify the result against the original render, then purge LiteSpeed (§13).

Track progress per site with selector folders or collections, not with naming (§1).

**Only delete a retired element's folder from a site's plugin once nothing on that site uses it any more.** Deleting it breaks every page that still contains one.

### SCOS elements — check the live version before styling

The `Scos_*` elements also differ between sites. Their HTML structure and default CSS have changed between plugin versions, and some design-panel controls don't work on some versions. **Review Card** and **FAQs** have changed the most. Before editing their design-panel options or targeting them with selectors:

1. **Read the rendered markup on *this* site.** Render the page, or call `preview-element`, and read the actual classes and nesting. Don't write selectors from the git repo's `html.twig`, or from another site's markup.
2. **Read that site's element default CSS** (`element_default_css`). It may differ from the repo's `default.css`.
3. **Don't trust a design-panel control just because it exists.** After changing one, check the rendered CSS to confirm it actually took effect. If it didn't, style through a selector scoped to the element's real rendered classes, and note the broken control for the plugin backlog.
4. **Don't copy SCOS selectors between sites** without repeating steps 1–2 on the target site. A selector written for one version's structure can match nothing on another version, or match the wrong thing.

*This section is an interim note. Revisit it once the plugin has a reliable version marker and the sites have been brought onto a known version.*

## 41. Mobile overflow: wrap long words, cap fixed widths

Stated by Vanessa 2026-12-18, after phone screenshots of the Brighter Websites staging site. A long email in a contact card and a `nowrap` label made the page wider than the screen. That shifted everything sideways, and content was clipped at both edges. Her phone uses larger system text, which our 375px checks didn't reproduce.

**Word-break wrapping, every site.** Add these global selectors (via `insert-stylesheet`) so long words, emails and URLs wrap instead of pushing the layout wider:

```css
:where(h1, h2, h3, h4, h5, h6, p, li, dd, dt, blockquote, figcaption, label, td, th) { overflow-wrap: break-word; }
:where(a) { overflow-wrap: anywhere; }
```

- `:where()` keeps their specificity at zero, so any component rule still wins.
- Links get `anywhere` because `break-word` doesn't lower a flex item's minimum width. An email inside a flex column still overflows with `break-word` alone.
- `<code>` keeps its own rule (§39).

**`max-width: 100%` on anything with a fixed or minimum width.** Whenever a selector sets `width`, `min-width` or `flex-basis` in px/rem, also set `max-width: 100%`. Also add the global selector `:where(img, video, iframe, svg, input, select, textarea) { max-width: 100%; }`. A flex or grid child that holds text also gets `min-width: 0`, because its default `min-width: auto` stops it shrinking below its longest word.

**`white-space: nowrap` needs a phone override.** Mono labels, arrow links and card bars often use `nowrap`. Add a `@media (max-width: 767px)` rule that sets `white-space: normal` (plus `flex-wrap: wrap` on flex bars).

**How to test.** Emulating 375px isn't enough. At 360px, scale up the fonts in the console to mimic large system text:

```js
[...document.querySelectorAll('body *')].forEach(e => e.style.setProperty('font-size', parseFloat(getComputedStyle(e).fontSize) * 1.3 + 'px', 'important'))
```

Then compare `innerWidth` with `document.documentElement.clientWidth`. If `innerWidth` is larger, something is overflowing. Find the elements whose `getBoundingClientRect().right` is past `clientWidth`, ignoring the off-canvas menu and inactive slider slides.
