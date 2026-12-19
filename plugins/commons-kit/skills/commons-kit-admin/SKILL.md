---
name: commons-kit-admin
description: Operate a Commons Kit municipal website (town, city, county or village site) through the Commons Kit MCP server - build and publish pages with blocks, post news, events, council meetings and emergency alerts, upload media, manage navigation, branding, domains, departments, staff, forms, users, newsletters and analytics. Use whenever the user wants to set up, update, migrate or report on a Commons Kit site, or the connected MCP server offers tools such as tenant_overview, pages_create, posts_create, events_create or alerts_create.
---

# Commons Kit admin

Commons Kit is a multi-tenant CMS for municipal government websites. Each town is a **tenant** with its own public site (served by hostname), its own admin dashboard, content, users and plan. The MCP server lets an AI client act on **one tenant, as one signed-in admin**: every call is limited by the token's scopes, the user's role and the site's plan, and is written to the site's audit log.

## Connecting

- Endpoint: `https://<admin host>/api/mcp` (Streamable HTTP). The admin host is the one staff sign in to, not the public town site.
- Auth is OAuth 2.1 with PKCE. The client registers itself, opens a consent page in the browser, the admin signs in (SSO and MFA apply) and picks the scopes to grant. There are no API keys.
- A Tenant Admin must first turn MCP on in **Settings → Connected apps**. That page lists connected apps and revokes them; turning MCP off stops every token at once.
- Consent only offers scopes the user's role allows. If the user is later demoted, the token's scopes shrink with the role. `tools/list` shows only the tools the token's scopes and the user's current role allow.

| Scope | Lets the client | Minimum role |
|---|---|---|
| `tenant:read` | read settings, pages, content, resources | viewer |
| `content:write` | posts, events, alerts, documents, categories, event types, tags, departments, staff, translations, custom database entries and comments, newsletters, subscription groups, SMS | author |
| `media:write` | upload and edit media, media folders | author (upload and edit need Tenant Admin; folders and moves Editor) |
| `pages:write` | pages | editor |
| `forms:write` | forms and custom database schemas (fields, settings) | editor (the tools need Tenant Admin) |
| `analytics:read` | analytics summary | editor |
| `settings:write` | settings, navigation, domains | tenant admin |
| `branding:write` | logo, colours, fonts | tenant admin |
| `users:write` | invite users, change roles | tenant admin |
| `content:delete`, `media:delete`, `pages:delete`, `forms:delete` | needed in addition to the `:write` scope for delete tools | editor (content, media) or tenant admin (pages, forms); most delete tools need Tenant Admin, `database_entries_delete`, `media_folders_delete` and `events_stop_recurrence` need Editor |

`references/tools.md` lists every tool's scopes, role floor and plan feature.

## Core concepts

- **Roles** (level): 1 viewer, 2 author, 3 editor, 4 tenant admin, 5 super admin (platform staff). Tools enforce the admin dashboard's floor for the same action, which can be stricter than the scope (media and form writes need Tenant Admin). Only Tenant Admins manage users; they can give any role up to Tenant Admin, never change their own role, and the site always keeps an active Tenant Admin.
- **Publish states**: posts, events and pages are created as **drafts** and become public only through `posts_publish`, `events_publish` or `pages_publish`; the `_unpublish` tools reverse it. `pages_update` on a published page saves a draft of it (the live page is unchanged) until `pages_publish`. Alerts show between `startDate` and `endDate` while `isActive`; `alerts_expire` ends one now. Documents carry `publicationStatus`. Newsletters stay drafts until `newsletter_send`.
- **Plans and features**: some tools need a plan feature (news, events, documents, forms, databases, translationApi, newsletters, sms). If the plan lacks it or it is switched off, the tool returns `plan_feature_unavailable` or `feature_disabled`; tell the human, do not look for a workaround. Plans also cap pages and forms: the Page plan has one page and one form, Site 25 pages and 5 forms. Creating one past the cap returns `quota_exceeded` with what to buy; tell the human (Billing > Plans), do not delete their content to make room. `tenant_overview` shows the plan and quotas. A free trial without a card (`tenant_overview.trialRestricted`, with `trialLockedFeatures`) cannot add custom domains, send newsletters or SMS broadcasts to subscribers, turn on alert email/SMS, be indexed by search engines or take online payments until it chooses any plan; those tools return `trial_restricted`. Tell the human (Billing > Plans).
- **Pages, templates, slots, blocks**: a page is built from **blocks** (heading, richtext, image, button, section, grid, form, ...). A page may use a published **template**, which fixes the surrounding design and exposes named **content slots** you fill with blocks; slot `main` is always accepted. Container blocks (section, grid, column, tabs, ...) nest children. Discover with `blocks_list`, then `blocks_schema` for the exact props of the types you will use. Read `references/page-building.md` before your first `pages_create`.
- **Layouts** (header and footer chrome, with one content zone) and **templates** can be created and edited here (`layouts_*`, `templates_*`); see `references/page-building.md`. A new site starts empty: `starters_list` and `starters_install` add ready-made pages, feeds, the town layout, menus and templates (recipe 1). **Navigation menus** are separate (`navigation_menus_list` and friends) and point at pages.
- **Content routes** (`content_routes_*`) serve feeds of posts, events or database entries at a base path (`/news`, `/council-updates`), with optional listing and detail templates; see `references/page-building.md`.
- **Card templates** (`card_templates_*`) set how each post, event or database entry looks in listings (Posts, UpcomingEvents and DatabaseList blocks, content route listings): a visual design of parts, or sandboxed Liquid markup; see `references/page-building.md`.
- **Departments and staff**: departments (with optional parent, head, hours and page) group staff, events and documents. Editors with departments assigned can only change events and documents of their departments (they still read everything); what they save must keep one of their departments. Event and document tools need Editor.
- **Custom databases** ("Collections" in the admin): a schema of typed fields (`databases_*`, `database_fields_*`, Tenant Admin) and its entries (`database_entries_*`; Authors add entries and change their own, Editors any, delete and publish). Entry `data` is keyed by field **name** and checked against the fields; errors name the field. Upload fields take media ids, lookup fields entry ids. Renaming or retyping a field that entries use needs `acknowledgeDataChange: true`. A database with a status workflow moves entries with `database_entries_transition`. Only `public_read`/`public_submit` databases, fields with `visibleTo: { type: "public" }` and (when approval is required) published entries appear on the site.
- **Translations**: `translations_status` shows the site's languages and progress; `translations_list` / `translations_update` / `translations_mark_reviewed` edit them and `translations_auto_translate` / `translations_translate_language` machine-translate (Automatic Translation plan feature). Languages themselves are set in Settings > Localization.
- **Media**: everything is uploaded to the site's library first (`media_upload` from a public https URL or base64), then referenced by its numeric id.
- **IDs** are numbers. Never invent one: get it from a list or create call.

## Operating rules

1. **Start with `tenant_overview`**, then read before you write: get or list the record you are about to change, and check that slugs, templates and categories exist.
2. **Destructive tools preview first.** The delete tools, `domains_remove`, `users_deactivate`, `users_reactivate`, `newsletter_send` and `sms_broadcast_send` return a preview unless called with `confirm: true`. Show the preview to the human in plain words and wait for an explicit yes before repeating the call with `confirm: true`.
3. **Never contact residents without explicit approval.** Do not call `newsletter_send` or `sms_broadcast_send` unless the human has approved that exact message and audience in this conversation. Publishing a post, event or alert does not send notifications through MCP; do not promise that it will.
4. **Ask before going public.** Prepare drafts, summarise what will be published (titles, dates, and for pages the `editUrl` from `pages_preview_url`) and publish once the human agrees, unless they already told you to publish.
5. **Alt text**: every informative image needs `alt` describing what it shows (not the file name); use `decorative: true` only for pure decoration. The image block also requires `alt`. Publishing refuses pages, templates and layouts with critical accessibility issues (see `references/page-building.md`); do not use `overrideAccessibility` unless a tenant admin asks you to.
6. **Rich text is Markdown** (fields ending in `Markdown`, and the `richtext` block's `content`). No raw HTML, except in the display-only `decorativeHtml` block (decoration screen readers skip, never content; see `references/page-building.md`).
7. **Write like a good town clerk**: plain language, dates with weekday, time and time zone, descriptive link text ("View the agenda (PDF)", not "click here").
8. **Stay in scope**: the token is for one tenant. A `not_found` for an id you got elsewhere means it belongs to another site or was deleted.
9. On errors, read `references/troubleshooting.md`. Do not retry refusals (`insufficient_scope`, `forbidden`, plan errors) in a loop.

## Recipes

Step-by-step tool sequences are in `references/recipes.md`:

1. Stand up a new town site end to end
2. Weekly council meeting (event, agenda document, post)
3. Emergency alert
4. Onboarding staff and departments
5. Building a contact form
6. Migrating content from an old site
7. Monthly analytics report
8. Email signup for a subscription group
9. A public directory from a custom database
10. Translating the site
11. Organising news, events, alerts and documents

## References

- `references/tools.md`: every tool with scopes, role floor, plan feature and inputs (generated from the server's registry).
- `references/page-building.md`: templates, slots, blocks and nesting, with a validated example.
- `references/recipes.md`: the recipes above.
- `references/troubleshooting.md`: error codes and what to do.

The server also serves these files as MCP resources (`skill://commons-kit-admin/SKILL.md` and `skill://commons-kit-admin/references/<file>`), offers the prompts `setup_new_site`, `publish_meeting` and `emergency_alert`, and serves help articles as `docs://` resources (find them with `docs_search`).
