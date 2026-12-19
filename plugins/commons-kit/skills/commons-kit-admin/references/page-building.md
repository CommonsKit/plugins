# Page building

How Commons Kit pages are put together, and how to create them with `pages_create` and `pages_update`.

## The pieces

| Piece | What it is | Tools |
|---|---|---|
| Layout | The site chrome (header, footer) as a block tree with exactly one **content-zone** block (`_isDefaultContentZone`, set with `contentZoneBlockId`) where templates and pages render. One layout per site is the **default** (`isDefault`, set with `layouts_update`): pages with no template and no layout of their own render in it. | `layouts_list`, `layouts_get`, `layouts_create`, `layouts_update`, `layouts_publish`, `layouts_unpublish`, `layouts_delete` |
| Template | A reusable page design built on a layout. It exposes **content slots** (named places for your blocks) and **configurable fields** (simple values such as a subtitle). Only published templates can be used, and a template can only be published once its layout is. | `templates_list`, `templates_get`, `templates_create`, `templates_update`, `templates_publish`, `templates_unpublish`, `templates_delete` |
| Page | A title, slug, optional template, optional `layoutId` (used only without a template), `fieldValues`, and `slotContent`: a list of `{ slotId, blocks }`. | `pages_list`, `pages_get`, `pages_create`, `pages_update`, `pages_publish`, `pages_unpublish`, `pages_discard_draft`, `pages_preview_url`, `pages_delete` |
| Block | One piece of content (heading, richtext, image, button, section, grid, form, upcoming events, ...). Containers hold child blocks. | `blocks_list`, `blocks_schema` |

## Which layout a page uses

1. With a template: the template's layout (`layoutId` on the page is ignored).
2. With no template: the page's `layoutId` (a published layout of your site).
3. Otherwise: the site's default layout (`isDefault`; when none is flagged, the oldest published layout).

## Slots

- With no template (`templateId` omitted or null) the page has one slot, `main`; its top-level blocks must be allowed at the root.
- With a template, use the slot ids from `templates_get` (`contentSlots[].slotId`). Each slot is hosted by a block type, which decides what may go in it. Slot `main` is also always accepted (the editor saves its canvas there).
- On `pages_update`, only the slots you list are replaced; others are kept. To edit one block, `pages_get` first, change it, and send the whole slot back with the existing block ids.

## Building layouts and templates

- Order: `layouts_create` (draft) -> `layouts_publish` -> `templates_create` on it -> `templates_publish` -> pages.
- Give blocks your own ids when you need to point at them: `contentZoneBlockId` on a layout, `contentSlots[].blockId` and `configurableFields[].targetBlockId` on a template.
- A template's `content` renders inside the layout's content zone. A content slot must be a container block (section, grid, ...) in that content.
- A configurable field (one question on the template's page form, what the builder's "Editable on pages" switch makes) fills one top-level prop of one block in the template content: `targetBlockId` plus `targetProp` (a prop name from `blocks_schema`). Only text, textarea, richText, image upload, number, select/radio, checkbox and `...Color` text props qualify, and never a layout block (header, footer: locked). `inputType` (text, textarea, richtext, image, select, toggle, number, color) is derived from the prop when omitted, select options too; the stored type follows `inputType`. Keep a field's `id` once pages use it: it keys their `fieldValues`.
- `fieldGroups` are the page form's headings, in order; a field's `group` names one.
- Pages on a template: `fieldValues` answer the page form (each value must fit the field's `inputType`; a field that fills a layout block is locked). `pages_create` needs every required field; drafts saved later may leave one empty, but `pages_publish` refuses until all are filled, and a published page may not empty one. `slotContent` goes in the template's `contentSlots` (or `main`, which renders in the first slot); its blocks are the page's own, so never reuse the id of a template or layout block. Only slots that are top-level blocks of the template content show on the site.
- Updates replace `content`, `contentSlots`, `configurableFields` and `fieldGroups` whole, and are checked against each other: keep block ids so pages' slot content still lands.
- Deletes are refused while something uses the record (templates or pages on a layout, pages on a template); unpublishing a layout is refused while published templates or pages use it.
- `layouts_update` with `isDefault: true` makes a published layout the site default and clears the flag on the others; `false` unsets it. Writes need the Editor role; deletes need Tenant Admin.

## Content routes

- A content route (`content_routes_*`) serves a feed of posts, events or database entries at a base path: the listing at `/base` (paginated, `?page=2`) and each item at `/base/<slug>` (database entries: `/base/<id>`). Several routes of one type make several feeds, e.g. `/news` plus `/council-updates` filtered to a category (`filters`).
- Every site starts with `/news` (posts) and `/events` (events) routes at priority 0 with no templates: those paths show the built-in pages. A base path may not be one the site uses itself (`/portal`, `/search`, ...), another route's or a page's path.
- `listingTemplateId`: template around the listing; its first content slot holds the list. `detailTemplateId`: template for each item; its first content slot holds the item body. Null means the built-in listing or item page. The layout is the template's, else `layoutId`, else the site default.
- To show item data in a detail template, bind its fields with `templates_update`: `configurableFields[].itemField` is `title`, `summary`, `body` (richtext inputs), `image` (image inputs), `date`, `category`, `author`, `location`, `url`, or `data.<field>` for database entries (text inputs). Bound fields are filled from the item and are not on the page form (`fieldValues` for them are refused).
- An item's canonical URL is under the first enabled route (lowest `priority`, then oldest) whose filters include it. Changing a `basePath` moves every item URL under it.

## Card templates

- A card template (`card_templates_*`) is how one post, event or database entry looks in a listing. It belongs to one content type (`posts`, `events`, `database-entries`; entries also to one database), fixed after creation.
- Use one with the `cardTemplate` prop (`{ id }`) of a `posts`, `upcomingEvents` or `databaseList` block (same content type; a DatabaseList block's database must match), or `listing.cardTemplateId` of a content route. Without one the blocks keep their built-in cards and styles.
- Visual mode: `design.parts` is the ordered list of parts (image, title, date, excerpt, category, tags, location, author, field, button, depending on the type) with per-part options, and `design.layout` picks orientation, image position, density and surface from theme tokens. A visible title part is required: it is the card's heading (at the block's item heading level) and its link to the item's page.
- Liquid mode: `liquid` is the markup for one card, rendered on the server with `item` and `heading`. Write headings as `<{{ heading }}>...</{{ heading }}>` and link to `{{ item.url }}`. Output is escaped; includes, `raw` and unknown filters are refused; the result is sanitised (classes limited to theme tokens). Errors (hard-coded heading levels, images without alt, links without a name, positive tabindex) block the save; warnings come back with the result.

## Blocks

Each block instance is:

```
{ "id"?: string, "type": "<slug>", "props": { ... }, "style"?: { ... }, "children"?: [ <block>, ... ] }
```

- `type` is a slug from `blocks_list` (for example `heading`, `richtext`, `image`, `button`, `section`, `grid`, `column`, `form`).
- `props` must match `blocks_schema` for that type (ask for 1 to 15 types at a time). Required props must be present; unknown props are refused.
- In the builder a block's props are spread over the Content, Layout and Style tabs, in cards by purpose. That is presentation only: every prop stays flat under `props`. When telling a person where a setting is, use the prop's `title` from `blocks_schema` (the label they see).
- Field mapping in `blocks_schema`: rich text is **Markdown or HTML**, saved as sanitised HTML; an upload is a **media id** (the server expands it to the stored shape); a relationship is a record id (payment types use a slug). `x-condition` and `x-validate` notes describe when a field applies and extra checks.
- `id`: omit for new blocks (the server generates one). **Keep ids when updating**, because page translations are keyed on them.
- Nesting follows each block's rules (`canContain` / `canBeChildOf` in `blocks_list`): for example a `grid` holds `column`s, and columns hold content blocks. At most 12 levels deep and 1000 blocks per page.
- Every media, page, department or form id is checked against your site. Upload images first (`media_upload`) and build forms first (`forms_create`).

## Block style

`style` is the shared part of the builder's Style tab (below the block's own color and look props): design tokens only, never CSS. Its JSON Schema is in every `blocks_schema` entry; unknown keys or values are refused.

- `padding` (`all`, `x`, `y`, `top`, `right`, `bottom`, `left`) and `margin` (`y`, `top`, `bottom`) take space tokens `none`, `xs`, `sm`, `md`, `lg`, `xl`, `2xl`, `3xl` (0 to 6rem). Blocks get `margin.top: lg` by default.
- `background`: `color` (a theme colour role such as `brand`, `muted`, `highlight`), `gradient` (`{ from, to, direction }` roles), `image` (`{ mediaId, position }`, an image from `media_list`; the server stores its URL), `overlay` (`{ color, opacity }` over an image or gradient) and `pattern` (`dots`, `grid`, `diagonal`, `cross`).
- `text` (`color` role, `align`), `border` (`width`, `color`, `radius`), `shadow`, `maxWidth` (`container`, `prose`, `sm`..`2xl`).
- `maxWidthAlign` (`left`, `center`, `right`): where a narrowed block sits (`maxWidth` or `contentMaxWidth`), for example a `prose` paragraph aligned with a left-aligned heading. Unset = centred, as before. Not for full-width bars.
- On a `section`, `style.padding` replaces the section's own inner `padding` prop on the sides it sets (`"padding": { "all": "none" }` really removes it; before, the prop's default 1.5rem stayed). Sides the style leaves unset keep the prop.
- `columns` (1 to 6) for blocks with columns (`grid`, `cardsGrid`), and `responsive: { md, lg }` with `padding`, `margin` and `columns` from tablet (768px) and desktop (1024px) up.
- Pair a background role with its `-foreground` text (`brand` with `brand-foreground`); a background alone sets the matching text colour. Text on token colours is checked for WCAG AA in light and dark mode, and failing pairs block publish. An image or gradient without an `overlay` cannot be checked and warns.
- Each facet you set replaces the block's older `blockSettings` / `styles` value for it; prefer `style` for new pages.

### Full-bleed bands, button colours and spacing inside containers

- `contentMaxWidth` (same tokens as `maxWidth`): the block's box and background stay full width and only its content is limited and centred, so a band needs no inner wrapper section. The block's own side padding (`padding`, per breakpoint too) stays the minimum. With `maxWidth` as well, `maxWidth` narrows the box and `contentMaxWidth` the content inside it. A block with `contentMaxWidth` is no longer narrowed by the default container width, and a section's own `maxWidth` prop then limits the content too, not the box.
- `buttons: { background, text? }` (colour roles except `action` / `action-foreground`): every button inside the block, nested blocks included, uses these colours, e.g. `{ "background": "highlight" }` for mint buttons on a dark section. `text` defaults to the background's `-foreground` pair. Links drawn in the action colour and focus outlines inside follow the button colour. The button text on the button colour must meet WCAG AA in light and dark mode (`style-contrast`, blocks publish); a button colour under 3:1 on the block's background warns. The same block's own `background`, `text` and `border` cannot use the action colours.
- `childSpacing: "none"` (containers only: `section`, `column`, `grid`): the blocks directly inside lose their default spacing (the `lg` top and bottom margin and the default side padding / container width), so bands stack with no page-colour strips and nested sections do not add padding at every level. Only direct children are affected; a nested container decides for its own. Margins, padding and widths a child sets itself still apply. On the layout's content-zone section it applies to the page's top-level blocks (on a page with a template, to the template's own blocks; the page's blocks follow the template's slot section).
- `scheme: "inverse"`: the theme's dark colour scheme for the block and everything inside it, for dark bands on a light page. The block paints a deep surface derived from the brand colour (the brand darkened until the page colour reads on it at 10:1), and body text, muted text, small labels, links, buttons, cards, borders and focus rings inside all switch to colours computed for it (every text colour at WCAG AA 4.5:1 on the surface and on the card and panel tints, focus rings 3:1). It looks the same in light and dark mode, and turns off under a visitor's high-contrast mode. It replaces the block's older `blockSettings` / `styles` background (a section's own `props.background` still paints inside it: remove it); a `style.background` token still paints over the surface, and every token on and inside the block then resolves from the inverse scheme. `buttons` on the same block or inside wins for buttons. Nested inverse blocks stay inverse. Ignored on a section with `displayContents`.
- `dark`: colours for dark mode only (the site's Branding > Dark mode on; never inside an inverse section in light mode), each replacing the light value while the page is dark: `background` (`color`, `gradient`, `overlay: { color }` with the light overlay's opacity, needs `background.overlay`), `text.color`, `border.color` (needs a border) and `labels` (heading eyebrows and paragraph lead-ins inside the block, nested blocks too; not the hero's eyebrow; set it on one block per branch, since nested `labels` do not override each other predictably and the check tests each). A dark background without a dark text colour uses its `-foreground` pair. The dark colours are checked for WCAG AA in the dark pass and block publish when they fail; with the site's dark mode off they are not checked (visitors never see them). Theme colour roles already follow dark mode, so set `dark` only when a band should look different in dark mode. Button colours (`buttons`) apply in both modes. The builder canvas shows light mode.
- These five do not apply to full-width bars (`fullWidthBar` in `blocks_list`: `headerMenuBar`, `widgetBar`): `blocks_schema` does not offer `contentMaxWidth`, `buttons`, `scheme` or `dark` for them and saving refuses them there (a value already stored on the bar is kept while unchanged). A bar's content width is `blockSettings.maxWidth`; its background stays full width.

```json
{ "type": "section", "style": { "background": { "color": "foreground" }, "contentMaxWidth": "xl", "padding": { "y": "2xl" }, "buttons": { "background": "highlight" }, "childSpacing": "none" }, "children": [ ... ] }
{ "type": "section", "style": { "scheme": "inverse", "contentMaxWidth": "xl", "padding": { "y": "2xl" } }, "children": [ ... ] }
{ "type": "section", "style": { "background": { "color": "muted" }, "dark": { "background": { "color": "brand" }, "labels": "highlight" } }, "children": [ ... ] }
```

### Bands with no gaps (full-bleed page sections)

Every block has a 2rem (`lg`) margin above and below by default, and the layout's content zone is itself a centred container with side padding, margins and (a `section`) inner padding, so page sections show strips of page colour between them and never reach the window edges. Existing sites keep that; to change it:

1. **The whole site (recommended):** on the layout's content-zone section (`layouts_update`; the builder's Style tab switch "Full-bleed page sections" sets exactly this), set all of:

   ```json
   { "props": { "htmlElement": "main", "padding": "none", "maxWidth": "none" }, "style": { "childSpacing": "none", "margin": { "y": "none" } }, "blockSettings": { "fullWidth": true } }
   ```

   `childSpacing` alone only removes the gaps; the zone's own container, padding and margins still narrow the page. Leave out other `style.padding` x values, `style.maxWidth`, `style.contentMaxWidth` and the older `blockSettings` padding / margins / `maxWidth` on the zone. Each page section then sets its own `style.contentMaxWidth` (e.g. `xl`) and vertical `style.padding` (e.g. `{ "y": "2xl" }`). With a template, the page's blocks sit in the template's slot section: give the slot section `"style": { "childSpacing": "none" }` and `"props": { "padding": "none", "maxWidth": "none" }` too.
2. **One section:** `"style": { "margin": { "y": "none" } }` (or `top` / `bottom` alone) removes that section's gap; `blockSettings.spacing.marginTop` / `marginBottom: "none"` is the older form. Its neighbours keep their own margins, so set it on both sides of a seam.

### Nested sections

A `section` inside a section, column or grid adds its wrapper's 1rem side padding plus its own `padding` (default `md`, 1.5rem) at every level: about 80px a side for two levels on a phone. For a nested section set `"props": { "padding": "none" }` and `"blockSettings": { "fullWidth": true }` (what the builder gives a section dropped inside a container), or set `"style": { "childSpacing": "none" }` on its parent. Its content then lines up with its siblings' (the default 1rem side padding of the leaf blocks).
- Button colours per block: `button` and `buttonGroup` take `tone` (`action` default, `brand`, `highlight`, `inverse` = page text colour with page background text, `surface` = page background colour). It colours Primary and Link buttons and wins over an ancestor's `style.buttons` (`action` or unset follows the section's `style.buttons`, else the theme). `subscription` takes the same values as `buttonTone`. The button text on its colour must meet AA (blocks publish); a button under 3:1 on its background warns.
- `subscription` also takes `layout` `split` (heading and description left, form right from tablet up, stacked on phones), `width` (`sm` 448px, `md` 576px = the default, `lg` 768px, `xl` 1024px = the default for `split`, `full`), `textTone` (heading and description) and `labelTone` (field labels and group names) as colour roles (checked for AA against the background), and `hideRequiredMark: true` to hide the asterisk (the field stays required and screen readers still hear "required").
- Field colours: `subscription` and `form` take `inputBackgroundTone` (the text fields' background; typed text uses its readable `-foreground` pair) and `inputBorderTone` (the field outline), both colour roles. Unset = the block's own fields (subscription: transparent with the theme border, card in dark mode; form: the card colour). A border under 3:1 against what the fields sit on (the section for `subscription`, the form's own card for `form`) warns unless the field background stands out. `subscription` `placeholder` replaces the email field's "Enter your email" (translated with the page; keep the visible label). `form` `submitAlign` `left`, `right` (default) or `full` places the submit / Next button; on multi-page forms Back stays beside it.
- Bar colours are props: `headerMenuBar` `backgroundTone`, `textTone`, `borderTone` and `widgetBar` `backgroundTone`, `textTone` (colour roles). A background without a text colour uses its readable `-foreground` pair. They win over the header's `colorScheme` and over older custom colours in `styles`; the text is checked for AA against the bar colour. For dark mode: `headerMenuBar` `darkBackgroundTone`, `darkTextTone`, `darkBorderTone` and `widgetBar` `darkBackgroundTone`, `darkTextTone` replace them while the page is dark (checked in the dark pass only when the site's dark mode is on). Unset = the light tones in both modes, as before.
- `headerMenuBar` `showThemeToggle` (default true) shows the light / dark / system switch in the bar (and in the mobile menu below the menu breakpoint), only when Branding > Dark mode is on; visitors start in the site's `darkMode.defaultMode`. Set it to false to hide the switch.
- The switch's look (`headerMenuBar` props; unset = the original icon switch): `themeToggleStyle` `icon` (default: one button that opens the choices), `segmented` (every choice at once, words), `segmented-icons` (sun / moon / monitor) or `dropdown` (one button with a small menu). `themeToggleOptions` `light-dark-system` (default) or `light-dark` (no System: a visitor following their device sees the mode it gives selected until they choose). `themeToggleLabels` `icons`, `text` or `both` (unset: the style's own; the icon style is always icons). `themeToggleLightLabel`, `themeToggleDarkLabel`, `themeToggleSystemLabel` and `themeToggleGroupLabel` (screen-reader name, default "Theme") replace the translated defaults and are translated with the page. Colours: `toggleSurface` `transparent` drops the muted track and white circle and uses the header text colour (the fix for a dark header); `toggleTone` is the outline and unselected text, `toggleActiveTone` fills the selected choice (e.g. the CTA's `action`; its text is the readable pair), `darkToggleTone` / `darkToggleActiveTone` replace them in dark mode. All are checked: choice text on the track or bar (AA; icons only 3:1, blocks publish), outline on the bar and the selected fill against the other choices (3:1, warn). `themeToggleSize` `sm`/`md`/`lg`, `themeToggleRadius` `pill` (default) / `rounded` (like the CTA) / `square`, `themeTogglePosition` `before` (default) / `after` the CTA, `themeToggleMobile` `drawer` (default: in the mobile menu below the breakpoint; in the bar when the mobile menu is off), `bar` or `hidden`, `themeToggleAnimation` `slide` (segmented styles: the selected fill slides; never for visitors who reduce motion). Segmented styles are a radio group (arrow keys, Home and End move and select); the dropdown is a menu button with checkable items.
- Logos keep their own shape: `headerMenuBar` and `footerLinks` draw the logo at `logoHeight` with the image's width and height (a 4:1 logo at 40px is 160px wide; before, every logo was boxed at 3:1). `logoMaxWidth` (px, optional) caps the width; a wider logo is drawn smaller. Images without stored dimensions keep the 3:1 box.
- `footerLinks` columns: `columnMenus` (a list of `{ "menu": <navigation menu id> }`, up to 6) gives one column per menu, its items in order; `heading` items show as non-link labels inside the column. Without it, the single `navigationMenu` is used: a new column at each heading item, and a menu with no headings is spread over `columns`. `columnDistribution` `auto` puts the columns side by side at their content width. The bottom bar shows `bottomBarContent` `social` (default), `menu` (`bottomMenu`, a second menu in a row, named by `bottomMenuLabel`) or `both`. `logoMode` `theme` is Branding's footer logo.
- Text treatments are block props (see `blocks_schema`): `heading` and `heroBanner` have `eyebrow` and an accent (`accentMode` `last-word`, `phrase` with `accentPhrase`, ...; `accentStyle` `color`, `marker`, `underline`), `heroBanner` a `badge` and `chips`, `cardsGrid` cards an `icon` and `badge`, and `headerMenuBar` a call-to-action button (`ctaLabel`, `ctaLink`).
- `heroBanner` `backgroundImage` is optional: without one the hero sits on the theme background with theme text colours (the overlay is not drawn), so `pattern` and `glow` give it texture with no photo.
- More block options (props, see `blocks_schema`): `heroBanner` `pattern` (`dots`, `grid`, `diagonal`, `cross`) and `glow` (`action`, `brand`, `highlight`) drawn under its overlay (use these, not `style.background`, which the hero does not take), `badgeDot` (a small coloured dot before the badge text), `chipStyle` `tile` (boxes in a row; with `chipTone` `card` they are bordered) with `chipIconTone` and `chipsPosition` `after-cta`; badge and chip tone `card` is the theme's bordered card pair. `cardsGrid` `iconStyle` `tile` puts card icons in a tinted square, and `surface` sets the card colour: `card` (default, Branding > Cards; inside an inverse section the inverse card colour), `muted`, `brand` (text, links and icons in the brand's readable pair) or `inverse` (dark cards on a light page); text on the chosen colour is contrast-checked and failing pairs block publish. `statistics` `align` `center` and `valueSize` `large`. `contactInfo` `links` (label, `icon`, optional `url`, `newTab`) for lines such as social accounts, plus `align` `center` and `tone` `muted`. `paragraph` `style` `callout` (a bordered box) and `lead` (a bold lead-in in `leadTone`, contrast-checked like eyebrows).

## Branding that affects blocks

- Inverse sections (`style.scheme: "inverse"`) use `branding_update` `inverseScheme` (`background`, `foreground` = text, `accent` = buttons and links) when set, else the dark mode colours, else the brand colour darkened. The site still moves each colour until it reads; the result's `warnings` say when it will.
- Heading sizes on phones: `headingStyles.h1`..`h3` `sizeMobile` (rem, below tablet width). Unset = worked out from `size` (never under 75% of it).
- The visitor accessibility menu: `accessibilityControl` `fallbackButton` (`auto` = a floating button on pages whose layout has no widget bar accessibility panel, the default; `always` = on every page; `hidden`), `position` (`bottom-left` default, `bottom-right`, `top-left`, `top-right`) and `options` (`fontSize`, `contrast`, `reducedMotion`, `dyslexiaFont`, `linkHighlight`; false = not offered on any accessibility menu). **Hiding the floating button on a site with no accessibility panel in a widget bar leaves visitors with no text size, contrast or motion controls**: add the panel to the widget bar first.

## Layout settings (`blockSettings`)

`blockSettings` is the shared part of the builder's Layout tab (below the block's own arrangement and size props). `blocks_schema` returns its schema as `blockSettings`. Send back what `pages_get` returned: a value equal to the stored block's (same id and type) is accepted as it is, even an older one; new or changed values must match the schema. Other keys (older settings such as `zIndex`) are kept as they are.

- `anchor`: an id for deep links (`#services`, or a menu item's anchor). Starts with a letter, then letters, digits, `-` or `_`; a leading `#` is dropped. Keep anchors unique on the page.
- `sticky` (stick to the top while scrolling; `headerMenuBar` is sticky unless `false`) and `stickySection` (a container starts a new sticky stack).
- `visibility`: `visible`, `hidden`, `mobile-only` (below 1024px), `desktop-only`.
- `lang` (BCP 47, for example `es` or `fr-CA`) when a block's text is in another language than the page, and optional `dir` (`ltr`, `rtl`, `auto`; derived from `lang` when unset).
- `width` (`full`, `3-4`, `2-3`, `1-2`, `1-3`, `1-4` from tablet up) and `fullWidth: true` (span the page instead of the centred container with side padding).
- `padding`, `paddingX`, `paddingY`, `spacing.marginTop` / `marginBottom` and `maxWidth` are older forms of `style` facets: prefer `style` on new blocks (a `style` facet replaces them).
- **Full-width bars** (`fullWidthBar: true` in `blocks_list`, `x-fullWidthBar` in `blocks_schema`: `headerMenuBar`, `widgetBar`) draw their own full-width background. For them `blockSettings.maxWidth` (`none`, `container`, `sm` 640px, `md` 768px, `lg` 1024px, `xl` 1280px, `2xl` 1536px) is the **content** max width: the bar stays full width and its content is centred at that width. Do not use `style.maxWidth` on a bar; on a bar only the `style` padding, margin, border, radius and shadow apply (its colours are its own props: `backgroundTone`, `textTone`, and `borderTone` on the header).
- A `section` has its own inner `maxWidth` and `padding` props (see `blocks_schema`), applied inside the block.

`styles` (the old Styles tab, raw CSS) and `blockSettings.background` (an older raw colour or image) are read-only. A block keeps the stored value when you send it back unchanged or leave it out (matched by block id and type); `null` removes it. New or changed values are refused: use `style` (`style.background` for backgrounds).

## Decorative graphics (`decorativeHtml`)

For a one-off visual no other block can draw (a geometric emblem, a pattern, an illustration made of shapes). It is **display-only**: rendered `aria-hidden` and `inert`, so screen readers and keyboards skip it. Never put information, headings, links, buttons or meaningful images in it; anything a visitor needs goes in regular blocks next to it.

- `html`: layout tags (`div`, `span`, `p`, inline text, lists), `img` (https or `/path`; alt is always emptied) and inline SVG shapes and gradients, with `class` and `style`. Links are unwrapped; buttons, form controls, iframes, media, scripts, event handlers, `tabindex` and ARIA are removed. At most 20,000 characters.
- `css`: plain CSS, scoped to the block (a shadow root): it cannot style the page, and page styles (including utility classes such as Tailwind's) do not reach the HTML. `:host` is the block. `@import`, `expression()`, `behavior`, `-moz-binding` and `url()` other than https, `/path`, `#id` or `data:image/...` are removed. At most 20,000 characters.
- Theme variables inherit into the block. They are full colour values, so write `var(--border)` (not `hsl(var(--border))`) and `color-mix(in oklab, var(--brand) 30%, transparent)` for transparency: `--background`, `--foreground`, `--card`, `--muted`, `--muted-foreground`, `--border`, `--primary`, `--secondary`, `--accent` (a pale tint), `--brand`, `--action`, `--highlight` (each with a `-foreground`), `--radius`, `--font-heading`, `--font-body`.
- `aspectRatio` (`auto`, `1:1`, `4:3`, `3:2`, `16:9`, `3:4`, `2:3`) sizes the box; the width comes from `style.maxWidth`. Content outside the box is clipped.

Example (a square emblem: a diagonal grid, two squares and a ring around initials):

```json
{
  "type": "decorativeHtml",
  "props": {
    "html": "<div class=\"frame\"><div class=\"grid\"></div><div class=\"square\"></div><div class=\"tile\"></div><div class=\"ring\"></div><div class=\"center\"><div><div class=\"mark\">PH</div><div class=\"since\">Est. 2025</div></div></div></div>",
    "css": ".frame {\n  position: relative;\n  aspect-ratio: 1 / 1;\n  overflow: hidden;\n  border: 1px solid var(--border);\n  border-radius: var(--radius, 0.5rem);\n  background: color-mix(in oklab, var(--muted) 50%, transparent);\n}\n.grid {\n  position: absolute;\n  inset: 0;\n  background-image:\n    linear-gradient(45deg, var(--border) 1px, transparent 1px),\n    linear-gradient(-45deg, var(--border) 1px, transparent 1px);\n  background-size: 30px 30px;\n}\n.square {\n  position: absolute;\n  top: 25%;\n  left: 25%;\n  width: 8rem;\n  height: 8rem;\n  border: 2px solid color-mix(in oklab, var(--brand) 30%, transparent);\n  border-radius: var(--radius, 0.5rem);\n}\n.tile {\n  position: absolute;\n  bottom: 25%;\n  right: 25%;\n  width: 6rem;\n  height: 6rem;\n  background: color-mix(in oklab, var(--brand) 10%, transparent);\n  border-radius: var(--radius, 0.5rem);\n}\n.ring {\n  position: absolute;\n  top: 50%;\n  left: 50%;\n  width: 10rem;\n  height: 10rem;\n  transform: translate(-50%, -50%);\n  border: 1px solid var(--brand);\n  border-radius: 9999px;\n  opacity: 0.3;\n}\n.center {\n  position: absolute;\n  inset: 0;\n  display: flex;\n  align-items: center;\n  justify-content: center;\n  text-align: center;\n}\n.mark {\n  font-family: var(--font-heading, inherit);\n  font-size: 3.75rem;\n  line-height: 1;\n  font-weight: 700;\n  color: var(--brand);\n  margin-bottom: 0.5rem;\n}\n.since {\n  color: var(--muted-foreground);\n  font-size: 0.875rem;\n  line-height: 1.25rem;\n  text-transform: uppercase;\n  letter-spacing: 0.05em;\n}",
    "aspectRatio": "1:1"
  },
  "style": {
    "maxWidth": "md"
  }
}
```

## Worked example

Assumes template 10 (from `templates_list`) with content slot `body` and configurable field `subtitle`, and image 20 already in the media library. It passes the same validation `pages_create` runs (the repository's skill test checks it).

<!-- example:pages_create -->
```json
{
  "title": "Town Hall",
  "slug": "town-hall",
  "templateId": 10,
  "fieldValues": { "subtitle": "Hours, location and services" },
  "slotContent": [
    {
      "slotId": "body",
      "blocks": [
        { "type": "heading", "props": { "text": "Visit Town Hall", "level": "h2" } },
        {
          "type": "richtext",
          "props": {
            "content": "Town Hall is open **Monday to Friday, 8:30 am to 4:30 pm**.\n\nMost permits and payments can also be handled online."
          }
        },
        {
          "type": "grid",
          "props": {},
          "children": [
            {
              "type": "column",
              "props": {},
              "children": [
                { "type": "image", "props": { "image": 20, "alt": "Front entrance of Millbrook Town Hall on Main Street" } }
              ]
            },
            {
              "type": "column",
              "props": {},
              "children": [
                { "type": "heading", "props": { "text": "Find us", "level": "h3" } },
                { "type": "richtext", "props": { "content": "12 Main Street, Millbrook\n\nFree parking behind the building." } },
                { "type": "button", "props": { "label": "Contact the Clerk", "linkType": "url", "url": "/contact" } }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

Then `pages_preview_url` to show the human, and `pages_publish` once they approve.

Draft pages have no address on the public site, so never guess a site URL for a draft. `pages_preview_url` returns `editUrl`, the page in the page builder: the human signs in as an admin of the site and clicks **Preview** to see the draft inside its template and layout, at desktop, tablet or mobile width. `publicUrl` is set only once the page is published.

## Accessibility check

- `pages_create` and `pages_update` return `accessibility`: `{ critical, serious, moderate, issues }` for the saved page (template, layout and theme included). Each issue has `rule` (`image-alt`, `empty-button`, `empty-link`, `color-contrast`, `style-contrast`, `heading-order`), `severity`, `blockId`, `blockType`, `field` and a `message` saying what to fix. The save always goes through; fix what it reports with another `pages_update`. `accessibility: { error }` means the check could not run.
- `pages_publish`, `templates_publish` and `layouts_publish` run the same check first. **Critical** issues (an image with no alt text, a button with no text, `style-contrast`: text on `style` colours below WCAG AA) block the publish: the error lists each one; fix them and publish again. Serious and moderate issues (low contrast, empty links, heading skips) only warn and come back in `accessibility` on success. Issues a page inherits from its template or layout warn on the page and block when that template or layout is published.
- `overrideAccessibility: true` (with an `overrideReason`) publishes over critical issues, or over a check that could not run. Only a tenant admin may override, and every override is recorded in the audit log. Never override on your own: tell the human what is wrong, and override only when a tenant admin explicitly asks for it.
- `pages_update` on an already-published page does not change the live page: the content (title, slug, template, layout, `fieldValues`, `slotContent`, `seo`) goes into the page's draft and the result says `draft: true` and `hasUnpublishedChanges: true`. `pages_get` then returns the draft (with `hasUnpublishedChanges`, `draftFields` and the `live` title, slug, template and layout). `pages_publish` puts the draft live through the same accessibility gate; `pages_discard_draft` (destructive, `confirm: true`) throws it away. `parentId`, `order` and `visibility` apply at once. Tell the human the change is not live until it is published.

## Common mistakes

- Guessing prop names: always call `blocks_schema` for the types you use.
- HTML in rich text: use Markdown.
- Writing CSS in `styles`: it is read-only; use `style` tokens.
- Setting `style.maxWidth` on a header or widget bar to narrow its content: that is `blockSettings.maxWidth`.
- Sending a whole page on update without the existing block ids: the blocks get new ids and lose their translations.
- Using an unpublished template: publish it with `templates_publish` (its layout first, with `layouts_publish`), or use none.
- Placing a block where its nesting rules forbid it: check `canContain` / `canBeChildOf` in `blocks_list`.
- Ignoring `accessibility` in the `pages_create` / `pages_update` result: a critical issue there blocks `pages_publish`.
