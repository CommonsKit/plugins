# Recipes

Tool sequences for common jobs. Every recipe assumes the operating rules in `SKILL.md`: start with `tenant_overview`, read before you write, preview destructive actions, and never message residents without explicit approval. Exact inputs are in `tools.md`.

## 1. Stand up a new town site end to end

Needs Tenant Admin with `tenant:read`, `settings:write`, `branding:write`, `media:write`, `pages:write`, `content:write`.

1. `tenant_overview`: plan, quotas and the setup checklist. Note what is already done.
2. `settings_get`, then `settings_update` with the organization name, type, contact details, address, operating hours and timezone (IANA, e.g. `America/New_York`).
3. Media: `media_upload` the logo, favicon and a few photos from public URLs the human gives you (with alt text). Keep the returned ids.
4. Branding: `branding_get`, then `branding_update` with the logo and favicon media ids, colours (hex) and fonts. If it reports no theme yet, ask the platform team to create one. Dark mode is `darkMode`: `enabled`, `defaultMode` (`light`, `dark` or `system`) and `colors` (dark background, text, card, menu, muted, border, link and action colours; `null` keeps the built-in one). Set the dark colours instead of writing CSS for dark mode; sections with the inverse scheme use them too. Menus and dropdowns in light mode are `popovers`. Inverse sections take `inverseScheme` colours (background, text, buttons and links), heading phone sizes are `headingStyles.hN.sizeMobile`, and the visitor accessibility menu is `accessibilityControl` (never hide its floating button unless a widget bar has the accessibility panel).
5. Plan the pages with the human (typical: Home, About, Government, Departments, Services, News, Events, Contact). New sites start empty (nothing is installed at signup). The fastest start is the starter library, the same choice as the admin's **Set up your site** wizard: `starters_list` shows the starters (a town home page, department, parks, utilities, council and contact pages, `/news` and `/events` feeds, with the town layout, menus, templates and card designs), each item with its dependencies, what the site already has, and the plan's page allowance (a one-page plan is offered only Contact). `starters_install` without `confirm` shows what it would create; with the human's approval call it again with `confirm: true` (`items` installs a subset; dependencies are added for you; `publish: false` keeps drafts). Then adapt the installed pages, or build your own: `templates_list` / `templates_get`, `blocks_list`, and `blocks_schema` for the blocks you need.
6. `pages_create` for each page as a draft (see `page-building.md`). Use `parentId` for sub-pages. Departments and staff come from recipe 4.
7. Navigation: `navigation_menus_list`, then `navigation_menus_create` or `navigation_menus_update` for the header (and footer) with `page` items pointing at the new page ids. Menus don't set the home page: publish the home page, then `pages_set_homepage` with its id (`pages_list` shows the current `homepageId`). For a one-page site, link menu items to sections of a page: give each section block an Anchor ID (`blockSettings.anchor`, e.g. `services`) and send `{ type: 'page', pageId, anchor: 'services' }`; the site links it as `/#services` on the home page (else `<path>#services`). Don't use external `/#services` URLs for this.
8. Review: `pages_preview_url` for each page; give the human each `editUrl` and ask them to click **Preview** in the page builder. Then `pages_publish` the approved pages.
9. Domain: `domains_add` with the town's host name, give the human the DNS records it returns, and later `domains_check_dns` until verified. If `tenant_overview` shows `trialRestricted`, skip this step: custom domains wait until the human chooses a plan (Billing > Plans); say so.
10. `tenant_launch_checklist` once the domain is verified: fix or report any DNS, TLS or header problems. Run `tenant_overview` again to confirm the checklist.

## 2. Weekly council meeting

Needs `content:write` and `media:write` (Tenant Admin for media), plan feature `events`.

1. `event_types_list`; pick the meeting type (ask if none fits). `departments_list` if the meeting belongs to a department.
2. Agenda: `media_upload` the agenda PDF from its URL (`filename` like `2026-12-14-council-agenda.pdf`), then `documents_create` with `category: "agenda"`, the media id as `fileId`, and `publicationStatus: "published"` once approved.
3. `events_create`: title ("Town Council Regular Meeting"), `startDate`/`endDate` in ISO 8601 with offset, location, `descriptionMarkdown` linking the agenda document, `departmentIds`. For a standing schedule use `recurrence` and publish the template event before occurrences are generated.
4. `post_categories_list`, then `posts_create` announcing the meeting (category required to publish), linking the event and agenda.
5. Show the drafts; on approval `events_publish` and `posts_publish`.
6. After the meeting: `documents_create` for the minutes (`category: "minutes"` if offered, otherwise the closest category) and `events_update` to link them.

## 3. Emergency alert

Needs editor with `content:write`.

1. `alerts_list`: check for an existing alert on the same incident and update it rather than adding a second one.
2. Draft the wording with the human: what happened, what to do, where to get updates, when it was last updated.
3. `alerts_create` with `severity: "emergency"`, `displayLocations` (`["all-pages"]` for real emergencies), an `endDate` if known, `isDismissible: false` for life-safety notices, and a `link` to the details page or post.
4. Optional details: `posts_create` + `posts_publish` with the full notice.
5. Updates: `alerts_update`. When over: `alerts_expire`.
6. Resident notifications are separate: only if the human explicitly approves the exact text and audience, `sms_broadcast_send` (preview first, show recipients and texts needed, then `confirm: true`). Never send on your own initiative. On a free trial without a card (`trialRestricted`) broadcasts return `trial_restricted`; tell the human instead.

## 4. Onboarding staff and departments

1. `departments_list` (Tenant Admin) to see what exists.
2. `departments_create` for each department (parent first, then `parentDepartmentId` for sub-departments), with contact details and `operatingHours`.
3. `media_upload` staff photos (alt: "Portrait of Jane Doe, Town Clerk"), then `staff_create` with `departmentId`, title and `photoId`; `departments_update` with `headStaffId` for each head.
4. `departments_reorder` / `staff_reorder` to set display order.
5. Admin accounts (Tenant Admin, `users:write`): `users_list`, then `users_invite` with the lowest role that does the job (editor for content staff, author for contributors). `users_change_role` later if needed. Removing access is `users_deactivate` (preview, then confirm).
6. Optionally a Departments page with the staff directory block (see `blocks_schema` for `staffDirectory` or the matching slug in `blocks_list`).

## 5. Building a contact form

Needs Tenant Admin with `forms:write` and `pages:write`, plan feature `forms`.

1. `forms_list` to avoid duplicates; `form_templates_list` for a starting point.
2. `forms_create` either with `templateId`, or with `databaseFields` (name, email, topic select, message) and `sections` laying them out; set `successMessage`, `enableCaptcha: true` for public forms.
3. `forms_get` to confirm the fields.
4. Put it on a page: `blocks_schema` for `form`, then `pages_update` (or `pages_create`) with a `form` block whose `form` prop is the form id. To match a design: `submitAlign` (`left`, `right` default, `full`) places the submit button, and `inputBackgroundTone` / `inputBorderTone` colour the fields (the form sits on its own card, so a field background other than `card` makes the fields stand out).
5. Preview, publish, then later `form_submissions_list` to read responses.

## 6. Migrating content from an old site

1. Agree the scope with the human: which pages, how many news posts, which documents.
2. Read the old pages with whatever web-fetch ability your client has (the MCP server does not crawl).
3. Images and PDFs: `media_upload` with `url` (public https only, 25 MB max; SVG is refused). Write real alt text; do not copy file names.
4. Pages: rewrite the content as blocks (`richtext` takes Markdown, so convert HTML to Markdown) and `pages_create` as drafts, keeping the old URL structure with `slug` and `parentId` where sensible.
5. News: `posts_create` per article with the original date noted in the text, then publish in batches after review. Keep within 120 tool calls per minute.
6. Documents: `documents_create` with the right `category` (ordinance, resolution, budget, form, ...).
7. Navigation (recipe 1 step 7), then preview and publish. List anything you could not migrate (embedded apps, payment forms) for the human.

## 7. Monthly analytics report

Needs editor with `analytics:read`.

1. `analytics_summary` with `start` and `end` for the month (and the previous month for comparison).
2. Report: total traffic and change, top pages, top search terms, **zero-result searches** (content gaps), form submissions.
3. Suggest actions: pages to create for zero-result searches, stale top pages to refresh (`pages_get`), forms with no submissions.
4. If the plan has newsletters and the human asks, draft (do not send) a summary with `newsletters_create`.

## 8. Email signup for a subscription group

Needs Tenant Admin with `content:write` (to create the group) and `pages:write`, plan feature `newsletters`. Editors can list groups and place the block but not create groups.

1. `subscription_groups_list` to reuse an existing group (only `active` groups accept signups). Ask before creating a near-duplicate.
2. If none fits, `subscription_groups_create` with the `name` residents will see (e.g. "Peek House Protection") and a one-line `description`. Leave `requireDoubleOptIn` on. Creating a group subscribes and emails nobody.
3. `blocks_schema` for `subscription`, then `pages_get` and `pages_update` (or `templates_update` for a signup in a template) with a `subscription` block whose `groups` prop is `[groupId]`. Use `mode: "single"` for one list (the visitor only enters an email), `mode: "multi"` to let visitors tick several groups. Every Subscription block on the site needs its own `groups`: a block with none collects nothing. To match a design: `placeholder` replaces "Enter your email" (e.g. `you@company.com`), and `inputBackgroundTone` / `inputBorderTone` colour the email field (unset, it is transparent with the theme border, so on a dark section give it a field background).
4. Preview and publish as usual. Later, `subscribers_list` (Tenant Admin) shows signups, and a newsletter reaches the group through `targetGroupIds` on `newsletters_create`.

## 9. A public directory from a custom database

Needs Tenant Admin with `forms:write` (schema), `content:write` (entries) and `pages:write`, plan feature `databases`. Authors and Editors can add entries to an existing database but not change its fields.

1. `databases_list` to avoid duplicates; `database_templates_list` for a ready-made starting point (`locked: true` means the plan cannot use it).
2. `databases_create` with `templateId`, or with `name`, `visibility: "public_read"` and `fields`, e.g. `{ name: "business_name", label: "Business", type: "text", required: true, visibleTo: { type: "public" } }`, a `select` with `options: [{ label, value }]`, a `url`, an `image`. Set `titleField` and `displayFields` (up to 6 list columns). Fields without `visibleTo: { type: "public" }` stay staff-only; `isSensitive` fields never show publicly. Leave `requireApprovalForPublic` on unless the human wants every entry public at once.
3. `databases_get` to check the fields; change them later with `database_fields_add` / `_update` / `_reorder` / `_remove` (removal previews first and is refused while a form or condition uses the field; a rename on a database with entries needs `acknowledgeDataChange: true` and strands the old values).
4. Entries: `database_entries_create` (one) or `database_entries_bulk_create` (up to 50, all or nothing) with `data` keyed by field name; images as media ids from `media_upload`, lookups as entry ids. Errors name the field to fix.
5. Make them public: `database_entries_publish { entryIds, publish: true }` (Editor) when the database requires approval.
6. Show them: `blocks_schema` for `databaseList`, then `pages_update` (or `pages_create`) with a `databaseList` block whose `database` prop is the database id (optional `cardTemplate`, `viewType`, `limit`, `filterBy`, `sortBy`). For a feed with detail pages at a path, use a content route of database entries instead (`content_routes_*`).
7. Preview and publish the page. Later: `database_entries_update` to correct an entry, `database_entries_delete` (Editor, preview then confirm; entries are soft-deleted), `database_entry_transitions_list` / `database_entries_transition` when a workflow is linked (`status_workflows_list`, `databases_update { workflowId }`), and `database_entry_comments_add` for staff notes.

## 10. Translating the site

Needs Editor with `content:write` (and `pages:write` for page text); machine translation needs the Automatic Translation plan feature.

1. `translations_status`: check the target language (e.g. `es`) is one of the site's languages and see how much is missing. Languages are added in Settings > Localization; there is no tool for that.
2. Whole site: `translations_translate_language { targetLanguage: "es" }` (Tenant Admin). It queues published pages, posts, events and menus and runs in the background within the monthly allowance; re-run `translations_status` to follow progress.
3. Single fields: `translations_list { language: "es", status: "missing" }`, then `translations_auto_translate { contentType, contentId, fieldPath, targetLanguage: "es" }` for each.
4. Review: `translations_list { language: "es", status: "auto" }`. Fix wording with `translations_update { ..., languageCode: "es", value: "..." }` (saved as reviewed); accept good output with `translations_mark_reviewed { items: [...] }` (up to 100).
5. Limits: rich text and primary-language page text are edited with `posts_update` / `events_update` / `pages_update`, not here. Department-limited editors translate only their departments' events. `translation_paused` means the allowance is used up; retry after the time given.

## 11. Organising news, events, alerts and documents

1. News categories: `post_categories_create` (Editor; `name`, optional `color`, `icon`, `description`, `departmentId`), then pass the id as `categoryId` to `posts_create`. Pin a post with `posts_update { sticky: true, stickyUntil }`. Tags: `tags_list`, `tags_create` (Tenant Admin).
2. Event types: `event_types_create` (Editor). Copy an event with `events_duplicate` (draft, optionally `shiftDays`); end a repeating series with `events_stop_recurrence` (preview, then confirm; edited occurrences stay). Cancel with `events_update { status: "cancelled", cancellationReason }`; attach an agenda with `attachments: [{ fileId, label }]`.
3. Alerts on chosen pages only: `alerts_update { displayLocations: ["specific-pages"], specificPageIds: [...] }`; `alerts_get` reads one alert.
4. Restricted documents: `documents_update { visibility: { level: "members", downloadRestricted: true } }`.
5. Deleting a category or event type is Tenant Admin only and refused while posts or events use it.
