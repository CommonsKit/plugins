# Page building

How Commons Kit pages are put together, and how to create them with `pages_create` and `pages_update`.

## The pieces

| Piece | What it is | Tools |
|---|---|---|
| Layout | The site chrome (header, footer) as a block tree with exactly one **content-zone** block (`_isDefaultContentZone`, set with `contentZoneBlockId`) where templates and pages render. One layout per site is the **default** (`isDefault`, set with `layouts_update`): pages with no template and no layout of their own render in it. | `layouts_list`, `layouts_get`, `layouts_create`, `layouts_update`, `layouts_publish`, `layouts_unpublish`, `layouts_delete` |
| Template | A reusable page design built on a layout. It exposes **content slots** (named places for your blocks) and **configurable fields** (simple values such as a subtitle). Only published templates can be used, and a template can only be published once its layout is. | `templates_list`, `templates_get`, `templates_create`, `templates_update`, `templates_publish`, `templates_unpublish`, `templates_delete` |
| Page | A title, slug, optional template, optional `layoutId` (used only without a template), `fieldValues`, and `slotContent`: a list of `{ slotId, blocks }`. | `pages_list`, `pages_get`, `pages_create`, `pages_update`, `pages_publish`, `pages_unpublish`, `pages_preview_url`, `pages_delete` |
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
- Field mapping in `blocks_schema`: rich text is **Markdown or HTML**, saved as sanitised HTML; an upload is a **media id** (the server expands it to the stored shape); a relationship is a record id (payment types use a slug). `x-condition` and `x-validate` notes describe when a field applies and extra checks.
- `id`: omit for new blocks (the server generates one). **Keep ids when updating**, because page translations are keyed on them.
- Nesting follows each block's rules (`canContain` / `canBeChildOf` in `blocks_list`): for example a `grid` holds `column`s, and columns hold content blocks. At most 12 levels deep and 1000 blocks per page.
- Every media, page, department or form id is checked against your site. Upload images first (`media_upload`) and build forms first (`forms_create`).

## Block style

`style` is the builder's Style tab: design tokens only, never CSS. Its JSON Schema is in every `blocks_schema` entry; unknown keys or values are refused.

- `padding` (`all`, `x`, `y`, `top`, `right`, `bottom`, `left`) and `margin` (`y`, `top`, `bottom`) take space tokens `none`, `xs`, `sm`, `md`, `lg`, `xl`, `2xl`, `3xl` (0 to 6rem). Blocks get `margin.top: lg` by default.
- `background`: `color` (a theme colour role such as `brand`, `muted`, `highlight`), `gradient` (`{ from, to, direction }` roles), `image` (`{ mediaId, position }`, an image from `media_list`; the server stores its URL), `overlay` (`{ color, opacity }` over an image or gradient) and `pattern` (`dots`, `grid`, `diagonal`, `cross`).
- `text` (`color` role, `align`), `border` (`width`, `color`, `radius`), `shadow`, `maxWidth` (`container`, `prose`, `sm`..`2xl`).
- `columns` (1 to 6) for blocks with columns (`grid`, `cardsGrid`), and `responsive: { md, lg }` with `padding`, `margin` and `columns` from tablet (768px) and desktop (1024px) up.
- Pair a background role with its `-foreground` text (`brand` with `brand-foreground`); a background alone sets the matching text colour. Text on token colours is checked for WCAG AA in light and dark mode, and failing pairs block publish. An image or gradient without an `overlay` cannot be checked and warns.
- Each facet you set replaces the block's older `blockSettings` / `styles` value for it; prefer `style` for new pages.
- Text treatments are block props (see `blocks_schema`): `heading` and `heroBanner` have `eyebrow` and an accent (`accentMode` `last-word`, `phrase` with `accentPhrase`, ...; `accentStyle` `color`, `marker`, `underline`), `heroBanner` a `badge` and `chips`, `cardsGrid` cards an `icon` and `badge`, and `headerMenuBar` a call-to-action button (`ctaLabel`, `ctaLink`).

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
- Editing an already-published page with `pages_update` changes the live page immediately and is not gated: read the returned `accessibility` warnings and fix critical ones straight away.

## Common mistakes

- Guessing prop names: always call `blocks_schema` for the types you use.
- HTML in rich text: use Markdown.
- Sending a whole page on update without the existing block ids: the blocks get new ids and lose their translations.
- Using an unpublished template: publish it with `templates_publish` (its layout first, with `layouts_publish`), or use none.
- Placing a block where its nesting rules forbid it: check `canContain` / `canBeChildOf` in `blocks_list`.
- Ignoring `accessibility` in the `pages_create` / `pages_update` result: a critical issue there blocks `pages_publish`.
