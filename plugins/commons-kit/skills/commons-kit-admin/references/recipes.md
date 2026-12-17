# Recipes

Tool sequences for common jobs. Every recipe assumes the operating rules in `SKILL.md`: start with `tenant_overview`, read before you write, preview destructive actions, and never message residents without explicit approval. Exact inputs are in `tools.md`.

## 1. Stand up a new town site end to end

Needs Tenant Admin with `tenant:read`, `settings:write`, `branding:write`, `media:write`, `pages:write`, `content:write`.

1. `tenant_overview`: plan, quotas and the setup checklist. Note what is already done.
2. `settings_get`, then `settings_update` with the organization name, type, contact details, address, operating hours and timezone (IANA, e.g. `America/New_York`).
3. Media: `media_upload` the logo, favicon and a few photos from public URLs the human gives you (with alt text). Keep the returned ids.
4. Branding: `branding_get`, then `branding_update` with the logo and favicon media ids, colours (hex) and fonts. If it reports no theme yet, ask the platform team to create one. Dark mode is `darkMode`: `enabled`, `defaultMode` (`light`, `dark` or `system`) and `colors` (dark background, text, card, menu, muted, border, link and action colours; `null` keeps the built-in one). Set the dark colours instead of writing CSS for dark mode; sections with the inverse scheme use them too. Menus and dropdowns in light mode are `popovers`.
5. Plan the pages with the human (typical: Home, About, Government, Departments, Services, News, Events, Contact). Then `templates_list` / `templates_get`, `blocks_list`, and `blocks_schema` for the blocks you need.
6. `pages_create` for each page as a draft (see `page-building.md`). Use `parentId` for sub-pages. Departments and staff come from recipe 4.
7. Navigation: `navigation_menus_list`, then `navigation_menus_create` or `navigation_menus_update` for the header (and footer) with `page` items pointing at the new page ids. Menus don't set the home page: publish the home page, then `pages_set_homepage` with its id (`pages_list` shows the current `homepageId`). For a one-page site, link menu items to sections of a page: give each section block an Anchor ID (`blockSettings.anchor`, e.g. `services`) and send `{ type: 'page', pageId, anchor: 'services' }`; the site links it as `/#services` on the home page (else `<path>#services`). Don't use external `/#services` URLs for this.
8. Review: `pages_preview_url` for each page; give the human each `editUrl` and ask them to click **Preview** in the page builder. Then `pages_publish` the approved pages.
9. Domain: `domains_add` with the town's host name, give the human the DNS records it returns, and later `domains_check_dns` until verified.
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
6. Resident notifications are separate: only if the human explicitly approves the exact text and audience, `sms_broadcast_send` (preview first, show recipients and texts needed, then `confirm: true`). Never send on your own initiative.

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
4. Put it on a page: `blocks_schema` for `form`, then `pages_update` (or `pages_create`) with a `form` block whose `form` prop is the form id.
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
3. `blocks_schema` for `subscription`, then `pages_get` and `pages_update` (or `templates_update` for a signup in a template) with a `subscription` block whose `groups` prop is `[groupId]`. Use `mode: "single"` for one list (the visitor only enters an email), `mode: "multi"` to let visitors tick several groups. Every Subscription block on the site needs its own `groups`: a block with none collects nothing.
4. Preview and publish as usual. Later, `subscribers_list` (Tenant Admin) shows signups, and a newsletter reaches the group through `targetGroupIds` on `newsletters_create`.
