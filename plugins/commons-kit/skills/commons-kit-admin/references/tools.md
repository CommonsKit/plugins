<!-- GENERATED from the MCP tool registry (apps/admin/src/lib/mcp/tools). Do not edit by hand: run `corepack pnpm --filter @commons/admin skill:generate`. -->

# Commons Kit MCP tool reference

172 tools. `tools/list` only shows the tools your token holds every scope for. Role levels: 1 viewer, 2 author, 3 editor, 4 tenant admin, 5 super admin. Destructive tools also accept `confirm` (boolean).

| Tool | Scopes | Min role | Plan feature | Destructive |
|---|---|---|---|---|
| `tenant_overview` | tenant:read |  |  |  |
| `settings_get` | tenant:read |  |  |  |
| `settings_update` | settings:write | 4 |  |  |
| `posts_list` | tenant:read |  | news |  |
| `posts_get` | tenant:read |  | news |  |
| `posts_create` | content:write | 2 | news |  |
| `posts_update` | content:write | 2 | news |  |
| `posts_publish` | content:write | 2 | news |  |
| `posts_unpublish` | content:write | 2 | news |  |
| `posts_delete` | content:write, content:delete | 4 | news | yes |
| `post_categories_list` | tenant:read |  | news |  |
| `post_categories_create` | content:write | 3 | news |  |
| `post_categories_update` | content:write | 3 | news |  |
| `post_categories_delete` | content:write, content:delete | 4 | news | yes |
| `tags_list` | tenant:read |  |  |  |
| `tags_create` | content:write | 4 |  |  |
| `tags_update` | content:write | 4 |  |  |
| `tags_delete` | content:write, content:delete | 4 |  | yes |
| `events_list` | tenant:read |  | events |  |
| `events_get` | tenant:read |  | events |  |
| `events_create` | content:write | 3 | events |  |
| `events_update` | content:write | 3 | events |  |
| `events_publish` | content:write | 3 | events |  |
| `events_unpublish` | content:write | 3 | events |  |
| `events_delete` | content:write, content:delete | 4 | events | yes |
| `events_duplicate` | content:write | 3 | events |  |
| `events_stop_recurrence` | content:write, content:delete | 3 | events | yes |
| `event_types_list` | tenant:read |  | events |  |
| `event_types_create` | content:write | 3 | events |  |
| `event_types_update` | content:write | 3 | events |  |
| `event_types_delete` | content:write, content:delete | 4 | events | yes |
| `alerts_list` | tenant:read |  |  |  |
| `alerts_get` | tenant:read |  |  |  |
| `alerts_create` | content:write | 3 |  |  |
| `alerts_update` | content:write | 3 |  |  |
| `alerts_expire` | content:write | 3 |  |  |
| `alerts_delete` | content:write, content:delete | 4 |  | yes |
| `blocks_list` | tenant:read |  |  |  |
| `blocks_schema` | tenant:read |  |  |  |
| `templates_list` | tenant:read |  |  |  |
| `templates_get` | tenant:read |  |  |  |
| `templates_create` | pages:write | 4 |  |  |
| `templates_update` | pages:write | 4 |  |  |
| `templates_publish` | pages:write | 4 |  |  |
| `templates_unpublish` | pages:write | 4 |  |  |
| `templates_delete` | pages:write, pages:delete | 4 |  | yes |
| `layouts_list` | tenant:read |  |  |  |
| `layouts_get` | tenant:read |  |  |  |
| `layouts_create` | pages:write | 4 |  |  |
| `layouts_update` | pages:write | 4 |  |  |
| `layouts_publish` | pages:write | 4 |  |  |
| `layouts_unpublish` | pages:write | 4 |  |  |
| `layouts_delete` | pages:write, pages:delete | 4 |  | yes |
| `pages_list` | tenant:read |  |  |  |
| `pages_get` | tenant:read |  |  |  |
| `pages_create` | pages:write | 3 |  |  |
| `pages_update` | pages:write | 3 |  |  |
| `pages_publish` | pages:write | 3 |  |  |
| `pages_unpublish` | pages:write | 3 |  |  |
| `pages_discard_draft` | pages:write | 3 |  | yes |
| `pages_delete` | pages:write, pages:delete | 4 |  | yes |
| `pages_set_homepage` | pages:write | 3 |  |  |
| `pages_preview_url` | tenant:read |  |  |  |
| `starters_list` | tenant:read | 4 |  |  |
| `starters_install` | pages:write, settings:write | 4 |  | yes |
| `content_routes_list` | tenant:read |  |  |  |
| `content_routes_get` | tenant:read |  |  |  |
| `content_routes_create` | pages:write | 3 |  |  |
| `content_routes_update` | pages:write | 3 |  |  |
| `content_routes_delete` | pages:write, pages:delete | 3 |  | yes |
| `site_paths_get` | tenant:read |  |  |  |
| `site_paths_update` | pages:write | 3 |  |  |
| `card_templates_list` | tenant:read |  |  |  |
| `card_templates_get` | tenant:read |  |  |  |
| `card_templates_create` | pages:write | 3 |  |  |
| `card_templates_update` | pages:write | 3 |  |  |
| `card_templates_delete` | pages:write, pages:delete | 3 |  | yes |
| `media_list` | tenant:read |  |  |  |
| `media_get` | tenant:read |  |  |  |
| `media_upload` | media:write | 4 |  |  |
| `media_update` | media:write | 4 |  |  |
| `media_delete` | media:write, media:delete | 4 |  | yes |
| `navigation_menus_list` | tenant:read | 4 |  |  |
| `navigation_menus_get` | tenant:read | 4 |  |  |
| `navigation_menus_create` | settings:write | 4 |  |  |
| `navigation_menus_update` | settings:write | 4 |  |  |
| `tenant_launch_checklist` | tenant:read | 4 |  |  |
| `documents_list` | tenant:read |  | documentLibrary |  |
| `documents_get` | tenant:read |  | documentLibrary |  |
| `documents_create` | content:write | 3 | documentLibrary |  |
| `documents_update` | content:write | 3 | documentLibrary |  |
| `documents_delete` | content:write, content:delete | 4 | documentLibrary | yes |
| `departments_list` | tenant:read | 4 |  |  |
| `departments_get` | tenant:read | 4 |  |  |
| `departments_create` | content:write | 3 |  |  |
| `departments_update` | content:write | 3 |  |  |
| `departments_delete` | content:write, content:delete | 4 |  | yes |
| `departments_reorder` | content:write | 3 |  |  |
| `staff_list` | tenant:read |  |  |  |
| `staff_get` | tenant:read | 4 |  |  |
| `staff_create` | content:write | 3 |  |  |
| `staff_update` | content:write | 3 |  |  |
| `staff_delete` | content:write, content:delete | 4 |  | yes |
| `staff_reorder` | content:write | 3 |  |  |
| `branding_get` | tenant:read | 3 |  |  |
| `branding_update` | branding:write | 4 |  |  |
| `domains_list` | tenant:read | 3 |  |  |
| `domains_get` | tenant:read | 3 |  |  |
| `domains_add` | settings:write | 3 |  |  |
| `domains_check_dns` | settings:write | 3 |  |  |
| `domains_remove` | settings:write | 3 |  | yes |
| `forms_list` | tenant:read | 3 | forms |  |
| `forms_get` | tenant:read | 3 | forms |  |
| `form_templates_list` | tenant:read | 3 | forms |  |
| `forms_create` | forms:write | 4 | forms |  |
| `forms_update` | forms:write | 4 | forms |  |
| `forms_delete` | forms:write, forms:delete | 4 | forms | yes |
| `form_submissions_list` | tenant:read | 3 | forms |  |
| `databases_list` | tenant:read | 1 | databases |  |
| `databases_get` | tenant:read | 1 | databases |  |
| `database_templates_list` | tenant:read | 3 | databases |  |
| `status_workflows_list` | tenant:read | 1 | databases |  |
| `databases_create` | forms:write | 4 | databases |  |
| `databases_update` | forms:write | 4 | databases |  |
| `database_fields_add` | forms:write | 4 | databases |  |
| `database_fields_update` | forms:write | 4 | databases |  |
| `database_fields_remove` | forms:write | 4 | databases | yes |
| `database_fields_reorder` | forms:write | 4 | databases |  |
| `databases_delete` | forms:write, forms:delete | 4 | databases | yes |
| `database_entries_list` | tenant:read | 1 | databases |  |
| `database_entries_get` | tenant:read | 1 | databases |  |
| `database_entries_create` | content:write | 2 | databases |  |
| `database_entries_bulk_create` | content:write | 2 | databases |  |
| `database_entries_update` | content:write | 2 | databases |  |
| `database_entries_delete` | content:write, content:delete | 3 | databases | yes |
| `database_entries_publish` | content:write | 3 | databases |  |
| `database_entry_transitions_list` | tenant:read | 1 | databases |  |
| `database_entries_transition` | content:write | 2 | databases |  |
| `database_entry_comments_list` | tenant:read | 2 | databases |  |
| `database_entry_comments_add` | content:write | 2 | databases |  |
| `users_list` | tenant:read | 4 |  |  |
| `users_get` | tenant:read | 4 |  |  |
| `users_invite` | users:write | 4 |  |  |
| `users_change_role` | users:write | 4 |  |  |
| `users_deactivate` | users:write | 4 |  | yes |
| `users_reactivate` | users:write | 4 |  | yes |
| `subscribers_list` | tenant:read | 4 |  |  |
| `subscription_groups_list` | tenant:read | 3 | newsletters |  |
| `subscription_groups_create` | content:write | 4 | newsletters |  |
| `newsletters_list` | tenant:read | 3 | newsletters |  |
| `newsletters_get` | tenant:read | 3 | newsletters |  |
| `newsletters_create` | content:write | 3 | newsletters |  |
| `newsletters_update` | content:write | 3 | newsletters |  |
| `newsletter_send` | engage:send | 4 | newsletters | yes |
| `sms_broadcasts_list` | tenant:read | 3 | sms |  |
| `sms_broadcast_send` | engage:send | 4 | sms | yes |
| `analytics_summary` | analytics:read | 3 |  |  |
| `translations_status` | tenant:read | 1 |  |  |
| `translations_list` | tenant:read | 3 |  |  |
| `translations_update` | content:write | 3 |  |  |
| `translations_mark_reviewed` | content:write | 3 |  |  |
| `translations_auto_translate` | content:write | 3 | translationApi |  |
| `translations_translate_language` | content:write | 4 | translationApi |  |
| `media_folders_list` | tenant:read | 2 |  |  |
| `media_folders_create` | media:write | 3 |  |  |
| `media_folders_update` | media:write | 3 |  |  |
| `media_folders_delete` | media:write, media:delete | 3 |  | yes |
| `media_usage` | tenant:read | 2 |  |  |
| `media_move` | media:write | 3 |  |  |
| `form_submissions_get` | tenant:read | 3 | forms |  |
| `forms_duplicate` | forms:write | 4 | forms |  |
| `docs_search` | tenant:read |  |  |  |

## Tools

### `tenant_overview`

**Site overview.** Overview of the site this connection manages: name, your role and scopes, enabled features, whether the site is on a free trial without a card (trialRestricted, with the features locked until a plan is chosen), and (Tenant Admins only) the plan, quota usage and the 5-step setup checklist. Call this first.

- Scopes: `tenant:read`
- Minimum role: scope only
- Plan feature: none
- Read only

No input.

### `settings_get`

**Get organization settings.** Read the site's organization settings: name, type, contact name/email/phone, operating hours, address, timezone, date format and admin logo.

- Scopes: `tenant:read`
- Minimum role: scope only
- Plan feature: none
- Read only

No input.

### `settings_update`

**Update organization settings.** Change organization settings. Send only the fields to change; the rest are kept. Validated the same way as the Settings > Organization form.

- Scopes: `settings:write`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `name` | string |  |  |
| `type` | "government" \| "organization" \| "campaign" \| "education" \| "club" \| "other" |  |  |
| `contactName` | string |  |  |
| `contactEmail` | string |  |  |
| `contactPhone` | string |  |  |
| `operatingHours` | string |  |  |
| `address` | object |  |  |
| `timezone` | string |  | IANA timezone, e.g. America/Chicago |
| `dateFormat` | "medium" \| "numeric" \| "numeric-dmy" \| "iso" \| "long" |  |  |
| `adminLogo` | integer \| null |  | Media id of an image in this site's library, or null to clear |

### `posts_list`

**List posts.** List news posts, newest first. Filter by status, category or a title search.

- Scopes: `tenant:read`
- Minimum role: scope only
- Plan feature: `news`
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `status` | "draft" \| "pending_review" \| "scheduled" \| "published" \| "archived" |  |  |
| `categoryId` | integer |  |  |
| `search` | string |  | Matches title or excerpt |
| `page` | integer |  | Page number, default 1 |
| `limit` | integer |  | Items per page, default 20, max 100 |

### `posts_get`

**Get a post.** Get one post with its body as Markdown.

- Scopes: `tenant:read`
- Minimum role: scope only
- Plan feature: `news`
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |

### `posts_create`

**Create a post.** Create a draft post. Use posts_publish to publish it.

- Scopes: `content:write`
- Minimum role: author (2)
- Plan feature: `news`
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `title` | string | yes |  |
| `slug` | string |  | URL slug; generated from the title when omitted |
| `excerpt` | string |  |  |
| `contentMarkdown` | string |  | Post body in Markdown |
| `categoryId` | integer | yes | From post_categories_list (required) |
| `tagIds` | integer[] |  |  |
| `featuredImageId` | integer \| null |  | Media id in this site's library |
| `authorStaffId` | integer \| null |  | Staff directory id to show as the author |
| `visibility` | "public" \| "residents" \| "admin" |  | public (default), residents (signed-in residents only) or admin (never public) |
| `featured` | boolean |  |  |
| `sticky` | boolean |  | Pin to the top of post listings |
| `stickyUntil` | string \| null |  | Unpin automatically after this date |
| `expiresAt` | string \| null |  |  |

### `posts_update`

**Update a post.** Change a post. Send only the fields to change. Does not change its status (use posts_publish / posts_unpublish).

- Scopes: `content:write`
- Minimum role: author (2)
- Plan feature: `news`
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `title` | string |  |  |
| `slug` | string |  | URL slug; generated from the title when omitted |
| `excerpt` | string |  |  |
| `contentMarkdown` | string |  | Post body in Markdown |
| `categoryId` | integer |  | From post_categories_list |
| `tagIds` | integer[] |  |  |
| `featuredImageId` | integer \| null |  | Media id in this site's library |
| `authorStaffId` | integer \| null |  | Staff directory id to show as the author |
| `visibility` | "public" \| "residents" \| "admin" |  | public (default), residents (signed-in residents only) or admin (never public) |
| `featured` | boolean |  |  |
| `sticky` | boolean |  | Pin to the top of post listings |
| `stickyUntil` | string \| null |  | Unpin automatically after this date |
| `expiresAt` | string \| null |  |  |

### `posts_publish`

**Publish a post.** Publish a post now, or schedule it with publishAt in the future. Needs a category and body. Authors cannot publish; the post goes to review instead where the site requires it.

- Scopes: `content:write`
- Minimum role: author (2)
- Plan feature: `news`
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `publishAt` | string |  | Future date-time to schedule publication |

### `posts_unpublish`

**Unpublish a post.** Take a post off the public site by returning it to draft.

- Scopes: `content:write`
- Minimum role: author (2)
- Plan feature: `news`
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |

### `posts_delete`

**Delete a post.** Permanently delete a post. Without confirm: true this only shows what would be deleted.

- Scopes: `content:write`, `content:delete`
- Minimum role: tenant-admin (4)
- Plan feature: `news`
- Destructive: yes (returns a preview unless `confirm: true`)

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `confirm` | boolean |  | Set to true to carry out this destructive action. Without it the tool only returns a preview of what would change. |

### `post_categories_list`

**List post categories.** Post categories (a post needs one to be published).

- Scopes: `tenant:read`
- Minimum role: scope only
- Plan feature: `news`
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `page` | integer |  | Page number, default 1 |
| `limit` | integer |  | Items per page, default 20, max 100 |

### `post_categories_create`

**Create a post category.** Create a post category. The slug is generated from the name when omitted.

- Scopes: `content:write`
- Minimum role: editor (3)
- Plan feature: `news`
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes |  |
| `slug` | string |  | Generated from the name when omitted; unique per site |
| `description` | string \| null |  |  |
| `color` | string \| null |  |  |
| `icon` | string \| null |  | Lucide icon name, e.g. "calendar" |
| `featuredImageId` | integer \| null |  | Media id in this site's library |
| `departmentId` | integer \| null |  |  |

### `post_categories_update`

**Update a post category.** Change a post category. Send only the fields to change.

- Scopes: `content:write`
- Minimum role: editor (3)
- Plan feature: `news`
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `name` | string |  |  |
| `slug` | string |  | Generated from the name when omitted; unique per site |
| `description` | string \| null |  |  |
| `color` | string \| null |  |  |
| `icon` | string \| null |  | Lucide icon name, e.g. "calendar" |
| `featuredImageId` | integer \| null |  | Media id in this site's library |
| `departmentId` | integer \| null |  |  |

### `post_categories_delete`

**Delete a post category.** Permanently delete a post category. Refused while any post uses it. Without confirm: true this only shows what would be deleted.

- Scopes: `content:write`, `content:delete`
- Minimum role: tenant-admin (4)
- Plan feature: `news`
- Destructive: yes (returns a preview unless `confirm: true`)

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `confirm` | boolean |  | Set to true to carry out this destructive action. Without it the tool only returns a preview of what would change. |

### `tags_list`

**List tags.** Tags (used on posts via tagIds and on pages). Names are in the site's primary language.

- Scopes: `tenant:read`
- Minimum role: scope only
- Plan feature: none
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `page` | integer |  | Page number, default 1 |
| `limit` | integer |  | Items per page, default 20, max 100 |

### `tags_create`

**Create a tag.** Create a tag.

- Scopes: `content:write`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes |  |
| `description` | string \| null |  |  |
| `color` | string \| null |  |  |
| `icon` | string \| null |  | Lucide icon name, e.g. "calendar" |

### `tags_update`

**Update a tag.** Change a tag. Send only the fields to change.

- Scopes: `content:write`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `name` | string |  |  |
| `description` | string \| null |  |  |
| `color` | string \| null |  |  |
| `icon` | string \| null |  | Lucide icon name, e.g. "calendar" |

### `tags_delete`

**Delete a tag.** Permanently delete a tag. Its page associations are removed too. Without confirm: true this only shows what would be deleted.

- Scopes: `content:write`, `content:delete`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Destructive: yes (returns a preview unless `confirm: true`)

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `confirm` | boolean |  | Set to true to carry out this destructive action. Without it the tool only returns a preview of what would change. |

### `events_list`

**List events.** List events by start date. Filter by status, date range, event type or department. Recurrence templates are hidden unless includeTemplates is true.

- Scopes: `tenant:read`
- Minimum role: scope only
- Plan feature: `events`
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `status` | "draft" \| "published" \| "cancelled" \| "archived" |  |  |
| `from` | string |  | Events starting at or after |
| `to` | string |  | Events starting at or before |
| `eventTypeId` | integer |  |  |
| `departmentId` | integer |  |  |
| `search` | string |  |  |
| `includeTemplates` | boolean |  |  |
| `page` | integer |  | Page number, default 1 |
| `limit` | integer |  | Items per page, default 20, max 100 |

### `events_get`

**Get an event.** Get one event with its description as Markdown, location and recurrence pattern.

- Scopes: `tenant:read`
- Minimum role: scope only
- Plan feature: `events`
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |

### `events_create`

**Create an event.** Create a draft event. Add recurrence to make it repeat: the event becomes the template and the scheduler generates the occurrences. Use events_publish to publish.

- Scopes: `content:write`
- Minimum role: editor (3)
- Plan feature: `events`
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `title` | string | yes |  |
| `slug` | string |  | Generated from the title when omitted; unique per site |
| `shortDescription` | string |  |  |
| `descriptionMarkdown` | string |  |  |
| `eventTypeId` | integer | yes | From event_types_list |
| `startDate` | string | yes | ISO 8601 date-time, e.g. 2026-12-24T18:00:00-05:00 |
| `endDate` | string \| null |  |  |
| `allDay` | boolean |  |  |
| `timezone` | string |  | IANA timezone; defaults to the site timezone |
| `departmentIds` | integer[] |  |  |
| `location` | object |  |  |
| `featured` | boolean |  |  |
| `coverImageId` | integer \| null |  |  |
| `tags` | string[] |  | Free-text tags for filtering |
| `attachments` | object[] |  | Replaces the attachment list (agendas, flyers) |
| `visibility` | object |  |  |
| `cancellationReason` | string \| null |  | Shown publicly when the event is cancelled |
| `recurrence` | object |  |  |

### `events_update`

**Update an event.** Change an event. Send only the fields to change. For a recurring template, recurrence replaces its pattern. Status changes use events_publish / events_unpublish.

- Scopes: `content:write`
- Minimum role: editor (3)
- Plan feature: `events`
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `title` | string |  |  |
| `slug` | string |  | Generated from the title when omitted; unique per site |
| `shortDescription` | string |  |  |
| `descriptionMarkdown` | string |  |  |
| `eventTypeId` | integer |  | From event_types_list |
| `startDate` | string |  | ISO 8601 date-time, e.g. 2026-12-24T18:00:00-05:00 |
| `endDate` | string \| null |  |  |
| `allDay` | boolean |  |  |
| `timezone` | string |  | IANA timezone; defaults to the site timezone |
| `departmentIds` | integer[] |  |  |
| `location` | object |  |  |
| `featured` | boolean |  |  |
| `coverImageId` | integer \| null |  |  |
| `tags` | string[] |  | Free-text tags for filtering |
| `attachments` | object[] |  | Replaces the attachment list (agendas, flyers) |
| `visibility` | object |  |  |
| `cancellationReason` | string \| null |  | Shown publicly when the event is cancelled |
| `status` | "cancelled" \| "archived" |  | Mark the event cancelled or archived |
| `recurrence` | object |  |  |

### `events_publish`

**Publish an event.** Publish an event on the public calendar.

- Scopes: `content:write`
- Minimum role: editor (3)
- Plan feature: `events`
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |

### `events_unpublish`

**Unpublish an event.** Take an event off the public calendar by returning it to draft.

- Scopes: `content:write`
- Minimum role: editor (3)
- Plan feature: `events`
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |

### `events_delete`

**Delete an event.** Permanently delete an event. Without confirm: true this only shows what would be deleted.

- Scopes: `content:write`, `content:delete`
- Minimum role: tenant-admin (4)
- Plan feature: `events`
- Destructive: yes (returns a preview unless `confirm: true`)

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `confirm` | boolean |  | Set to true to carry out this destructive action. Without it the tool only returns a preview of what would change. |

### `events_duplicate`

**Duplicate an event.** Copy an event as a new draft (the editor's Duplicate). shiftDays moves the copy's dates; the copy never repeats, even when the original is a recurring template or occurrence.

- Scopes: `content:write`
- Minimum role: editor (3)
- Plan feature: `events`
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `title` | string |  | Default: the original title + " (copy)" |
| `shiftDays` | integer |  | Days to move the start and end dates |

### `events_stop_recurrence`

**Stop an event repeating.** Turn a recurring template back into a single event (the editor's "Does not repeat"): deletes its pattern and the future occurrences not edited on their own; past and individually edited occurrences stay. Without confirm: true this only previews.

- Scopes: `content:write`, `content:delete`
- Minimum role: editor (3)
- Plan feature: `events`
- Destructive: yes (returns a preview unless `confirm: true`)

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes | The recurring template event (events_get shows isRecurrenceTemplate) |
| `confirm` | boolean |  | Set to true to carry out this destructive action. Without it the tool only returns a preview of what would change. |

### `event_types_list`

**List event types.** Event types (every event needs one).

- Scopes: `tenant:read`
- Minimum role: scope only
- Plan feature: `events`
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `page` | integer |  | Page number, default 1 |
| `limit` | integer |  | Items per page, default 20, max 100 |

### `event_types_create`

**Create a event type.** Create a event type. The slug is generated from the name when omitted.

- Scopes: `content:write`
- Minimum role: editor (3)
- Plan feature: `events`
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes |  |
| `slug` | string |  | Generated from the name when omitted; unique per site |
| `description` | string \| null |  |  |
| `color` | string \| null |  |  |
| `icon` | string \| null |  | Lucide icon name, e.g. "calendar" |
| `featuredImageId` | integer \| null |  | Media id in this site's library |
| `departmentId` | integer \| null |  |  |

### `event_types_update`

**Update a event type.** Change a event type. Send only the fields to change.

- Scopes: `content:write`
- Minimum role: editor (3)
- Plan feature: `events`
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `name` | string |  |  |
| `slug` | string |  | Generated from the name when omitted; unique per site |
| `description` | string \| null |  |  |
| `color` | string \| null |  |  |
| `icon` | string \| null |  | Lucide icon name, e.g. "calendar" |
| `featuredImageId` | integer \| null |  | Media id in this site's library |
| `departmentId` | integer \| null |  |  |

### `event_types_delete`

**Delete a event type.** Permanently delete a event type. Refused while any event uses it. Without confirm: true this only shows what would be deleted.

- Scopes: `content:write`, `content:delete`
- Minimum role: tenant-admin (4)
- Plan feature: `events`
- Destructive: yes (returns a preview unless `confirm: true`)

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `confirm` | boolean |  | Set to true to carry out this destructive action. Without it the tool only returns a preview of what would change. |

### `alerts_list`

**List alerts.** List site alerts (banners), newest first. activeOnly shows those switched on and not yet ended.

- Scopes: `tenant:read`
- Minimum role: scope only
- Plan feature: none
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `activeOnly` | boolean |  |  |
| `severity` | "info" \| "warning" \| "emergency" |  |  |
| `page` | integer |  | Page number, default 1 |
| `limit` | integer |  | Items per page, default 20, max 100 |

### `alerts_get`

**Get an alert.** One alert, with its message as Markdown, schedule, display locations and when any SMS or email broadcast went out.

- Scopes: `tenant:read`
- Minimum role: scope only
- Plan feature: none
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |

### `alerts_create`

**Create an alert.** Create a site alert. It shows on the public site from startDate while isActive is true (default true). Does not send SMS or email.

- Scopes: `content:write`
- Minimum role: editor (3)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `title` | string | yes |  |
| `messageMarkdown` | string | yes |  |
| `severity` | "info" \| "warning" \| "emergency" |  |  |
| `displayLocations` | "banner" \| "homepage" \| "all-pages" \| "specific-pages"[] |  | Where it shows; default banner. specific-pages shows it on specificPageIds only |
| `specificPageIds` | integer[] |  | Page ids for the specific-pages location |
| `startDate` | string |  | Default now |
| `endDate` | string \| null |  | When it stops showing; null for no end |
| `isActive` | boolean |  |  |
| `isDismissible` | boolean |  | Ignored for emergency alerts, which cannot be dismissed |
| `dismissDuration` | number \| null |  | Hours a dismissed alert stays hidden; null until the visitor's next session |
| `link` | object |  |  |

### `alerts_update`

**Update an alert.** Change an alert. Send only the fields to change.

- Scopes: `content:write`
- Minimum role: editor (3)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `title` | string |  |  |
| `messageMarkdown` | string |  |  |
| `severity` | "info" \| "warning" \| "emergency" |  |  |
| `displayLocations` | "banner" \| "homepage" \| "all-pages" \| "specific-pages"[] |  | Where it shows; default banner. specific-pages shows it on specificPageIds only |
| `specificPageIds` | integer[] |  | Page ids for the specific-pages location |
| `startDate` | string |  | Default now |
| `endDate` | string \| null |  | When it stops showing; null for no end |
| `isActive` | boolean |  |  |
| `isDismissible` | boolean |  | Ignored for emergency alerts, which cannot be dismissed |
| `dismissDuration` | number \| null |  | Hours a dismissed alert stays hidden; null until the visitor's next session |
| `link` | object |  |  |

### `alerts_expire`

**Expire an alert.** End an alert now: sets its end date to now and switches it off. The alert is kept.

- Scopes: `content:write`
- Minimum role: editor (3)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |

### `alerts_delete`

**Delete an alert.** Permanently delete an alert. Without confirm: true this only shows what would be deleted. To just stop showing it, use alerts_expire.

- Scopes: `content:write`, `content:delete`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Destructive: yes (returns a preview unless `confirm: true`)

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `confirm` | boolean |  | Set to true to carry out this destructive action. Without it the tool only returns a preview of what would change. |

### `blocks_list`

**List page blocks.** Blocks available in the page builder, by category, with nesting rules (allowedParents: "root" means the top level of a page without a template; "*" any; "*layout" any block in that category). Use blocks_schema for the props of the ones you need.

- Scopes: `tenant:read`
- Minimum role: scope only
- Plan feature: none
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `category` | string |  |  |

### `blocks_schema`

**Block props schema.** JSON Schema for block instances ({ type, props, children? }) of the given block types, plus blockSettings: the schema of the Layout tab settings every block takes (anchor, sticky, visibility, language, width). richText props take Markdown or HTML and are saved as sanitised HTML; upload props take a media id; relationship props take a record id on this site. x-condition / x-validate notes show rules checked on save. Blocks with x-fullWidthBar (fullWidthBars) are full-width bars: their content max width is blockSettings.maxWidth (the background stays full width), and their style takes no contentMaxWidth, buttons or scheme; for other blocks use style.maxWidth (box) or style.contentMaxWidth (content).

- Scopes: `tenant:read`
- Minimum role: scope only
- Plan feature: none
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `types` | string[] | yes | Block types from blocks_list (at most 15 per call; all 57 together are about 150 KB) |

### `templates_list`

**List page templates.** Page templates. A page uses one published template; use templates_get for its content slots and configurable fields.

- Scopes: `tenant:read`
- Minimum role: scope only
- Plan feature: none
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `status` | "draft" \| "published" \| "archived" |  |  |
| `page` | integer |  | Page number, default 1 |
| `limit` | integer |  | Items per page, default 20, max 100 |

### `templates_get`

**Get a page template.** A template with its content slots (slotId to use in pages_create / pages_update slotContent, and the block type hosting it, which decides what blocks may go in) and configurable fields (keys for fieldValues).

- Scopes: `tenant:read`
- Minimum role: scope only
- Plan feature: none
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |

### `templates_create`

**Create a page template.** Create a draft template on a layout. content is a block tree rendered in the layout's content zone; contentSlots name container blocks pages fill; configurableFields map per-page values onto block props (targetBlockId + targetProp). Publish with templates_publish (its layout must be published).

- Scopes: `pages:write`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes |  |
| `slug` | string |  | Unique on the site; generated from the name when omitted |
| `description` | string \| null |  |  |
| `layoutId` | integer | yes | Layout the template extends (layouts_list); may be a draft until you publish |
| `content` | object[] |  | Block tree placed in the layout's content zone; keep ids when editing |
| `contentSlots` | object[] |  | Container blocks in content where pages add their own blocks (slotId on pages = blockId) |
| `configurableFields` | object[] |  | The page form: per-page values that fill a block prop, in form order; replaces the whole list. Keep ids of existing fields (they key page fieldValues) |
| `fieldGroups` | object[] |  | Headings on the page form, in order; configurableFields[].group names one. Replaces the whole list; fields under a removed heading become ungrouped |
| `customCss` | string \| null |  | Custom CSS scoped to this design |

### `templates_update`

**Update a page template.** Change a template. Send only what changes; content, contentSlots and configurableFields each replace the whole value, and are checked against each other. Keep block ids so pages' slot content still lands. Layout default templates cannot be changed.

- Scopes: `pages:write`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `name` | string |  |  |
| `slug` | string |  | Unique on the site; generated from the name when omitted |
| `description` | string \| null |  |  |
| `layoutId` | integer |  | Layout the template extends (layouts_list); may be a draft until you publish |
| `content` | object[] |  | Block tree placed in the layout's content zone; keep ids when editing |
| `contentSlots` | object[] |  | Container blocks in content where pages add their own blocks (slotId on pages = blockId) |
| `configurableFields` | object[] |  | The page form: per-page values that fill a block prop, in form order; replaces the whole list. Keep ids of existing fields (they key page fieldValues) |
| `fieldGroups` | object[] |  | Headings on the page form, in order; configurableFields[].group names one. Replaces the whole list; fields under a removed heading become ungrouped |
| `customCss` | string \| null |  | Custom CSS scoped to this design |

### `templates_publish`

**Publish a page template.** Publish a template so pages can use it. Its layout must be published first (layouts_publish). Runs the accessibility check first: critical issues (images without alt text, buttons without text, theme colour pairs in style that fail contrast) block the publish and are listed in the error; fix them, or a tenant admin may pass overrideAccessibility: true (recorded in the audit log). Other findings come back as warnings in accessibility.

- Scopes: `pages:write`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `overrideAccessibility` | boolean |  | Publish even though the accessibility check found critical issues (images without alt text, buttons without text) or could not run. Only a tenant admin may override, and every override is recorded in the audit log. Fix the issues instead whenever you can. |
| `overrideReason` | string |  | Why the issues are being published anyway; stored with the override record |

### `templates_unpublish`

**Unpublish a page template.** Return a template to draft. Refused while published pages use it (unpublish or move them first).

- Scopes: `pages:write`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |

### `templates_delete`

**Delete a page template.** Permanently delete a template. Refused while pages use it, and for layout default templates. Without confirm: true this only shows what would be deleted.

- Scopes: `pages:write`, `pages:delete`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Destructive: yes (returns a preview unless `confirm: true`)

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `confirm` | boolean |  | Set to true to carry out this destructive action. Without it the tool only returns a preview of what would change. |

### `layouts_list`

**List site layouts.** Site layouts (header, footer and page frame that templates extend, and that pages without a template use). isDefault marks the site default layout.

- Scopes: `tenant:read`
- Minimum role: scope only
- Plan feature: none
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `page` | integer |  | Page number, default 1 |
| `limit` | integer |  | Items per page, default 20, max 100 |

### `layouts_get`

**Get a site layout.** A layout with its block structure (the content-zone block has _isDefaultContentZone: true), and the templates built on it.

- Scopes: `tenant:read`
- Minimum role: scope only
- Plan feature: none
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |

### `layouts_create`

**Create a site layout.** Create a draft layout: the header, footer and frame that templates extend and pages without a template use (pages_create layoutId). content is a block tree with exactly one content-zone block (contentZoneBlockId) where template and page content renders. Publish with layouts_publish; make it the site default with layouts_update isDefault.

- Scopes: `pages:write`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes |  |
| `slug` | string |  | Unique on the site; generated from the name when omitted |
| `description` | string \| null |  |  |
| `content` | object[] | yes | Block tree (blocks_list / blocks_schema); keep ids when editing |
| `contentZoneBlockId` | string |  | Id of the block pages render into (exactly one per layout). Give your blocks ids so you can name one here; or flag the block with _isDefaultContentZone: true |
| `customCss` | string \| null |  | Custom CSS scoped to this design |

### `layouts_update`

**Update a site layout.** Change a layout. Send only what changes; content replaces the whole block tree (keep block ids). contentZoneBlockId alone moves the content zone within the current content. isDefault: true makes it the site default layout (pages with no template and no layout of their own; it must be published) and clears the flag on the other layouts; false unsets it (the oldest published layout is then used). Does not change its status.

- Scopes: `pages:write`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `name` | string |  |  |
| `slug` | string |  | Unique on the site; generated from the name when omitted |
| `description` | string \| null |  |  |
| `content` | object[] |  | Block tree (blocks_list / blocks_schema); keep ids when editing |
| `contentZoneBlockId` | string |  | Id of the block pages render into (exactly one per layout). Give your blocks ids so you can name one here; or flag the block with _isDefaultContentZone: true |
| `customCss` | string \| null |  | Custom CSS scoped to this design |
| `isDefault` | boolean |  | Make this the site default layout (true) or unset it (false) |

### `layouts_publish`

**Publish a site layout.** Publish a layout so templates built on it can be published. Runs the accessibility check first: critical issues (images without alt text, buttons without text, theme colour pairs in style that fail contrast) block the publish and are listed in the error; fix them, or a tenant admin may pass overrideAccessibility: true (recorded in the audit log). Other findings come back as warnings in accessibility.

- Scopes: `pages:write`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `overrideAccessibility` | boolean |  | Publish even though the accessibility check found critical issues (images without alt text, buttons without text) or could not run. Only a tenant admin may override, and every override is recorded in the audit log. Fix the issues instead whenever you can. |
| `overrideReason` | string |  | Why the issues are being published anyway; stored with the override record |

### `layouts_unpublish`

**Unpublish a site layout.** Return a layout to draft. Refused while published templates or published pages use it (unpublish or move them first), and for the site default layout.

- Scopes: `pages:write`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |

### `layouts_delete`

**Delete a site layout.** Permanently delete a layout. Refused while templates or pages use it, and for the site default layout. Without confirm: true this only shows what would be deleted.

- Scopes: `pages:write`, `pages:delete`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Destructive: yes (returns a preview unless `confirm: true`)

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `confirm` | boolean |  | Set to true to carry out this destructive action. Without it the tool only returns a preview of what would change. |

### `pages_list`

**List pages.** Site pages, most recently updated first. Filter by status, template, parent or a title/slug search. homepageId (and isHomepage on each page) is the page shown at the site root.

- Scopes: `tenant:read`
- Minimum role: scope only
- Plan feature: none
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `status` | "draft" \| "published" \| "archived" |  |  |
| `templateId` | integer |  |  |
| `parentId` | integer |  |  |
| `search` | string |  |  |
| `page` | integer |  | Page number, default 1 |
| `limit` | integer |  | Items per page, default 20, max 100 |

### `pages_get`

**Get a page.** A page with its template, field values, slot content (block instances), SEO and visibility. isHomepage: it is the page shown at the site root. For a published page with unpublished changes (hasUnpublishedChanges: true) the content is the draft, what pages_update edits and pages_publish puts live; live has the published title, slug, template and layout, and draftFields lists what differs.

- Scopes: `tenant:read`
- Minimum role: scope only
- Plan feature: none
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |

### `pages_create`

**Create a page.** Create a draft page. Pick a published template (templates_list / templates_get) and fill its content slots with blocks (blocks_list / blocks_schema), or use no template with layoutId (else the site's default layout). Use pages_publish to publish it. Returns accessibility: the issues the accessibility check finds in the saved page (missing alt text, low colour contrast, heading skips, empty links or buttons). They never stop the save, but critical ones block pages_publish, so fix them before publishing.

- Scopes: `pages:write`
- Minimum role: editor (3)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `title` | string | yes |  |
| `slug` | string |  | URL slug, unique on the site; generated from the title when omitted |
| `templateId` | integer \| null |  | Published template from templates_list; null for no template (one "main" slot) |
| `layoutId` | integer \| null |  | Layout (layouts_list) for a page with no template; a template's own layout wins. null or omitted: the site's default layout |
| `parentId` | integer \| null |  | Parent page for the URL path |
| `order` | integer |  |  |
| `fieldValues` | object |  | Values for the template's configurable fields (the page form), keyed by field id; each must fit the field's inputType. pages_create needs every required field; on update merged into the current values (null clears one). Fields that fill a layout block are locked |
| `slotContent` | object[] |  | Content per slot (a template contentSlots slotId, or "main"); on update only the listed slots are replaced. Blocks are the page's own: ids of template or layout blocks are refused |
| `seo` | object |  |  |
| `visibility` | object |  |  |

### `pages_update`

**Update a page.** Change a page. Send only what changes; slotContent replaces only the slots listed. Keep block ids when editing existing blocks. Does not change its status (pages_publish / pages_unpublish). On a published page the content (title, slug, templateId, layoutId, fieldValues, slotContent, seo) goes into its draft, not the live site: the result says draft: true, and pages_publish puts the changes live (pages_discard_draft throws them away); parentId, order and visibility apply at once. Returns accessibility: the issues the accessibility check finds in the saved page (missing alt text, low colour contrast, heading skips, empty links or buttons). They never stop the save, but critical ones block pages_publish, so fix them before publishing.

- Scopes: `pages:write`
- Minimum role: editor (3)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `title` | string |  |  |
| `slug` | string |  | URL slug, unique on the site; generated from the title when omitted |
| `templateId` | integer \| null |  | Published template from templates_list; null for no template (one "main" slot) |
| `layoutId` | integer \| null |  | Layout (layouts_list) for a page with no template; a template's own layout wins. null or omitted: the site's default layout |
| `parentId` | integer \| null |  | Parent page for the URL path |
| `order` | integer |  |  |
| `fieldValues` | object |  | Values for the template's configurable fields (the page form), keyed by field id; each must fit the field's inputType. pages_create needs every required field; on update merged into the current values (null clears one). Fields that fill a layout block are locked |
| `slotContent` | object[] |  | Content per slot (a template contentSlots slotId, or "main"); on update only the listed slots are replaced. Blocks are the page's own: ids of template or layout blocks are refused |
| `seo` | object |  |  |
| `visibility` | object |  |  |

### `pages_publish`

**Publish a page.** Publish a page on the public site; for a published page with unpublished changes (pages_get hasUnpublishedChanges), put its draft live. Its template (or, with no template, its layoutId layout) must be published, and every required field of the template filled (fieldValues). Runs the accessibility check first: critical issues (images without alt text, buttons without text, theme colour pairs in style that fail contrast) block the publish and are listed in the error; fix them, or a tenant admin may pass overrideAccessibility: true (recorded in the audit log). Other findings come back as warnings in accessibility.

- Scopes: `pages:write`
- Minimum role: editor (3)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `overrideAccessibility` | boolean |  | Publish even though the accessibility check found critical issues (images without alt text, buttons without text) or could not run. Only a tenant admin may override, and every override is recorded in the audit log. Fix the issues instead whenever you can. |
| `overrideReason` | string |  | Why the issues are being published anyway; stored with the override record |

### `pages_unpublish`

**Unpublish a page.** Take a page off the public site by returning it to draft. Unpublished changes (a draft) become the page's content. Unpublishing the homepage leaves the site root on a placeholder until it is republished or another page is set (pages_set_homepage); the result warns when that happens.

- Scopes: `pages:write`
- Minimum role: editor (3)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |

### `pages_discard_draft`

**Discard unpublished page changes.** Throw away the unpublished changes of a published page (its draft), so its content is the live version again. The live page does not change. Without confirm: true this only shows what would be discarded.

- Scopes: `pages:write`
- Minimum role: editor (3)
- Plan feature: none
- Destructive: yes (returns a preview unless `confirm: true`)

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `confirm` | boolean |  | Set to true to carry out this destructive action. Without it the tool only returns a preview of what would change. |

### `pages_delete`

**Delete a page.** Permanently delete a page. Refused while other pages use it as their parent, and for the site homepage (set another page with pages_set_homepage first). Without confirm: true this only shows what would be deleted.

- Scopes: `pages:write`, `pages:delete`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Destructive: yes (returns a preview unless `confirm: true`)

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `confirm` | boolean |  | Set to true to carry out this destructive action. Without it the tool only returns a preview of what would change. |

### `pages_set_homepage`

**Set the homepage.** Choose the page shown at the site root (/), like Set as Homepage on the Pages list. The page must be published. id: null clears it (the root then shows a placeholder). The change is live on the next request.

- Scopes: `pages:write`
- Minimum role: editor (3)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer \| null | yes | Page id, or null to clear the homepage |

### `pages_preview_url`

**Page preview link.** Links to look at a page. Drafts, and the unpublished changes of a published page, have no address on the public site: open editUrl (the page builder, needs a signed-in admin) and click Preview to see them, unsaved changes included, inside the template and layout at desktop, tablet or mobile width. publicUrl is the live page, only when published (without its unpublished changes).

- Scopes: `tenant:read`
- Minimum role: scope only
- Plan feature: none
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |

### `starters_list`

**List starters.** The starter template library for this site: ready-made starters (a town home page, department, parks, utilities, council and contact pages, news and events feeds, with the town layout, menus, templates and card designs), every item each installs with its dependencies and whether the site already has it, whether the site has a homepage, and the plan page allowance (a one-page plan is offered only the Contact starter). Use with starters_install to set up a new site.

- Scopes: `tenant:read`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Read only

No input.

### `starters_install`

**Install starters.** Install starters (or chosen items of them) into the site: pages, feeds, the town layout, menus, templates and card designs. Skips what the site already has and never overwrites edited copies. Refused when a hard plan page limit would be passed. Without confirm: true this only shows what would be created.

- Scopes: `pages:write`, `settings:write`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Destructive: yes (returns a preview unless `confirm: true`)

| Input | Type | Required | Description |
|---|---|---|---|
| `starters` | string[] | yes | Starter keys from starters_list (e.g. ["city-hall-home"]; every key = the full town site) |
| `items` | string[] |  | Only these items of the starters (item keys from starters_list, e.g. ["page:home","route:news"]). Their dependencies are added automatically. Omit for everything the starters include. |
| `publish` | boolean |  | Publish the pages and turn on the news and events feeds now. Default false (drafts). Layouts and templates are always published. |
| `setHomepage` | boolean |  | Make the new home page (on a one-page plan, its only page) the homepage when the site has none. Default: only when publishing. true with drafts: residents see a "being set up" page until it is published. |
| `confirm` | boolean |  | Set to true to carry out this destructive action. Without it the tool only returns a preview of what would change. |

### `content_routes_list`

**List content routes.** The site's content routes: feeds of posts, events or database entries served at a base path (listing at /base, items at /base/<slug>). The listing renders inside listingTemplate (its first content slot holds the list) and each item inside detailTemplate (template fields with configurableFields[].itemField set, via templates_update, are filled from the item: title, summary, body, image, date, category, author, location, url or data.<field> for database entries; the first content slot holds the item body). A null template means the built-in listing or item page. Layout: the template's layout, else layoutId, else the site default. An item's canonical URL is under the first enabled route (lowest priority, then oldest) whose filters include it; other routes serve it too, pointing search engines at the canonical one.

- Scopes: `tenant:read`
- Minimum role: scope only
- Plan feature: none
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `page` | integer |  | Page number, default 1 |
| `limit` | integer |  | Items per page, default 20, max 100 |
| `contentType` | "posts" \| "events" \| "database-entries" |  |  |

### `content_routes_get`

**Get a content route.** A content route with its URLs and, for the detail template, the fields bound to item fields.

- Scopes: `tenant:read`
- Minimum role: scope only
- Plan feature: none
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |

### `content_routes_create`

**Create a content route.** Serve a feed at a new base path, e.g. a second posts feed /council-updates filtered to a category. The base path must not be used by the site itself, another route or a page. Takes effect at once (enabled unless enabled: false). The listing renders inside listingTemplate (its first content slot holds the list) and each item inside detailTemplate (template fields with configurableFields[].itemField set, via templates_update, are filled from the item: title, summary, body, image, date, category, author, location, url or data.<field> for database entries; the first content slot holds the item body). A null template means the built-in listing or item page. Layout: the template's layout, else layoutId, else the site default. An item's canonical URL is under the first enabled route (lowest priority, then oldest) whose filters include it; other routes serve it too, pointing search engines at the canonical one.

- Scopes: `pages:write`
- Minimum role: editor (3)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes | Admin name, also the built-in listing heading |
| `contentType` | "posts" \| "events" \| "database-entries" | yes |  |
| `basePath` | string | yes | Listing path, e.g. /council-updates (lowercase segments; /news and /events only for posts and events) |
| `priority` | integer |  | Canonical order, lower first (default 100; the built-in /news and /events routes are 0) |
| `enabled` | boolean |  | Disabled routes serve nothing and are never canonical |
| `layoutId` | integer \| null |  | Layout when the template has none (layouts_list) |
| `listingTemplateId` | integer \| null |  | Template around the listing (templates_list); null = built-in listing |
| `detailTemplateId` | integer \| null |  | Template for each item; null = built-in item page |
| `filters` | object |  | Which items the route serves; only the filters of its content type apply. Replaces all filters when sent |
| `listing` | object |  | Listing settings; send only what changes |

### `content_routes_update`

**Update a content route.** Change a content route; send only what changes (filters replace all filters; null clears a template or layout). Changing basePath moves every item URL under it: old links stop working unless you add redirects. Bind detail template fields to item fields with templates_update (configurableFields[].itemField).

- Scopes: `pages:write`
- Minimum role: editor (3)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `name` | string |  | Admin name, also the built-in listing heading |
| `contentType` | "posts" \| "events" \| "database-entries" |  |  |
| `basePath` | string |  | Listing path, e.g. /council-updates (lowercase segments; /news and /events only for posts and events) |
| `priority` | integer |  | Canonical order, lower first (default 100; the built-in /news and /events routes are 0) |
| `enabled` | boolean |  | Disabled routes serve nothing and are never canonical |
| `layoutId` | integer \| null |  | Layout when the template has none (layouts_list) |
| `listingTemplateId` | integer \| null |  | Template around the listing (templates_list); null = built-in listing |
| `detailTemplateId` | integer \| null |  | Template for each item; null = built-in item page |
| `filters` | object |  | Which items the route serves; only the filters of its content type apply. Replaces all filters when sent |
| `listing` | object |  | Listing settings; send only what changes |

### `content_routes_delete`

**Delete a content route.** Permanently delete a content route: its listing and item URLs stop working (items stay, under their next matching route or the built-in /news, /events or /d pages). Deleting the /news or /events route brings back the built-in page there. Without confirm: true this only shows what would be deleted.

- Scopes: `pages:write`, `pages:delete`
- Minimum role: editor (3)
- Plan feature: none
- Destructive: yes (returns a preview unless `confirm: true`)

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `confirm` | boolean |  | Set to true to carry out this destructive action. Without it the tool only returns a preview of what would change. |

### `site_paths_get`

**Get the built-in page addresses.** Addresses of the site's built-in pages: departments (list and each department), staff directory and documents (library and each document). News and events are content routes (content_routes_list).

- Scopes: `tenant:read`
- Minimum role: scope only
- Plan feature: none
- Read only

No input.

### `site_paths_update`

**Move a built-in page.** Change the address of built-in pages, e.g. { departments: "/our-departments" }; null goes back to the default. The page and everything below it is served at the new address, links on the site follow, and the old address forwards to the new one. The address must not be used by the site itself, another built-in page, a page or a content route.

- Scopes: `pages:write`
- Minimum role: editor (3)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `departments` | string \| null |  | Departments: default /departments |
| `staff` | string \| null |  | Staff directory: default /staff |
| `documents` | string \| null |  | Documents: default /documents |

### `card_templates_list`

**List card templates.** The site's card templates: how posts, events or database entries look in listings (Posts / UpcomingEvents / DatabaseList blocks via their cardTemplate prop, content routes via listing.cardTemplateId).

- Scopes: `tenant:read`
- Minimum role: scope only
- Plan feature: none
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `page` | integer |  | Page number, default 1 |
| `limit` | integer |  | Items per page, default 20, max 100 |
| `contentType` | "posts" \| "events" \| "database-entries" |  |  |

### `card_templates_get`

**Get a card template.** A card template with its design or Liquid markup. Visual mode: design = { layout: { orientation: vertical|horizontal, imagePosition: start|end, density: compact|comfortable|spacious, surface: card|muted|plain }, parts: [{ type, hidden?, ...options }] } in display order (the image goes where the layout puts it; a visible title part is required: it is the card heading and link). Part types: posts image, title, date, excerpt, category, tags, author, button; events image, title, date, excerpt, category, location, button; database entries image, title, date, excerpt, field, button. Liquid mode: liquid = markup for one card, rendered on the server: variables item (title, url, excerpt, date, end_date, all_day, has_time, image {url, alt}, category {name}, tags [{name}], location, author, status, data.<field>, images.<field>) and heading (the block's heading tag: write <{{ heading }}>...</{{ heading }}>). Output is HTML-escaped; no include/render/layout, no raw filter; filters include date: long|medium|short|weekday|iso, excerpt: <chars>, truncate, escape, default, join. The markup is sanitised (no scripts, styles, ids, tabindex, iframes, javascript: or data: URLs; classes limited to theme tokens) and linted: <h1>, hard-coded heading levels, images without alt, links without a name, nested links and positive tabindex are errors.

- Scopes: `tenant:read`
- Minimum role: scope only
- Plan feature: none
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |

### `card_templates_create`

**Create a card template.** Create a card template for one content type. Then set it as the cardTemplate prop ({ id }) of a Posts, UpcomingEvents or DatabaseList block (same content type; a DatabaseList block's database must match), or as listing.cardTemplateId of a content route. Visual mode: design = { layout: { orientation: vertical|horizontal, imagePosition: start|end, density: compact|comfortable|spacious, surface: card|muted|plain }, parts: [{ type, hidden?, ...options }] } in display order (the image goes where the layout puts it; a visible title part is required: it is the card heading and link). Part types: posts image, title, date, excerpt, category, tags, author, button; events image, title, date, excerpt, category, location, button; database entries image, title, date, excerpt, field, button. Liquid mode: liquid = markup for one card, rendered on the server: variables item (title, url, excerpt, date, end_date, all_day, has_time, image {url, alt}, category {name}, tags [{name}], location, author, status, data.<field>, images.<field>) and heading (the block's heading tag: write <{{ heading }}>...</{{ heading }}>). Output is HTML-escaped; no include/render/layout, no raw filter; filters include date: long|medium|short|weekday|iso, excerpt: <chars>, truncate, escape, default, join. The markup is sanitised (no scripts, styles, ids, tabindex, iframes, javascript: or data: URLs; classes limited to theme tokens) and linted: <h1>, hard-coded heading levels, images without alt, links without a name, nested links and positive tabindex are errors.

- Scopes: `pages:write`
- Minimum role: editor (3)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes |  |
| `contentType` | "posts" \| "events" \| "database-entries" | yes | Fixed after creation |
| `databaseId` | integer \| null |  | Database entries only (required there): the database whose public fields the card shows; fixed after creation |
| `mode` | "visual" \| "liquid" |  | visual (default) or liquid |
| `design` | object |  | Visual design; omitted on create = a default design for the content type |
| `liquid` | string \| null |  | Liquid markup (mode liquid) |

### `card_templates_update`

**Update a card template.** Change a card template; send only what changes (design replaces the whole design). Content type and database cannot change. Listings using it update within a minute. Visual mode: design = { layout: { orientation: vertical|horizontal, imagePosition: start|end, density: compact|comfortable|spacious, surface: card|muted|plain }, parts: [{ type, hidden?, ...options }] } in display order (the image goes where the layout puts it; a visible title part is required: it is the card heading and link). Part types: posts image, title, date, excerpt, category, tags, author, button; events image, title, date, excerpt, category, location, button; database entries image, title, date, excerpt, field, button. Liquid mode: liquid = markup for one card, rendered on the server: variables item (title, url, excerpt, date, end_date, all_day, has_time, image {url, alt}, category {name}, tags [{name}], location, author, status, data.<field>, images.<field>) and heading (the block's heading tag: write <{{ heading }}>...</{{ heading }}>). Output is HTML-escaped; no include/render/layout, no raw filter; filters include date: long|medium|short|weekday|iso, excerpt: <chars>, truncate, escape, default, join. The markup is sanitised (no scripts, styles, ids, tabindex, iframes, javascript: or data: URLs; classes limited to theme tokens) and linted: <h1>, hard-coded heading levels, images without alt, links without a name, nested links and positive tabindex are errors.

- Scopes: `pages:write`
- Minimum role: editor (3)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `name` | string |  |  |
| `mode` | "visual" \| "liquid" |  | visual (default) or liquid |
| `design` | object |  | Visual design; omitted on create = a default design for the content type |
| `liquid` | string \| null |  | Liquid markup (mode liquid) |

### `card_templates_delete`

**Delete a card template.** Permanently delete a card template: blocks and content routes using it go back to the built-in cards. Without confirm: true this only shows what would be deleted.

- Scopes: `pages:write`, `pages:delete`
- Minimum role: editor (3)
- Plan feature: none
- Destructive: yes (returns a preview unless `confirm: true`)

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `confirm` | boolean |  | Set to true to carry out this destructive action. Without it the tool only returns a preview of what would change. |

### `media_list`

**List media.** Files in the media library, newest first. Filter by file name, type (image, video, audio, application) or folder.

- Scopes: `tenant:read`
- Minimum role: scope only
- Plan feature: none
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `search` | string |  | Matches the file name |
| `type` | "image" \| "video" \| "audio" \| "application" |  |  |
| `folderId` | integer \| null |  | null for files not in a folder |
| `missingAlt` | boolean |  | Only images without alt text |
| `page` | integer |  | Page number, default 1 |
| `limit` | integer |  | Items per page, default 20, max 100 |

### `media_get`

**Get a media file.** One media file with its URLs (and resized versions for images), alt text and caption.

- Scopes: `tenant:read`
- Minimum role: scope only
- Plan feature: none
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |

### `media_upload`

**Upload media.** Add a file to the media library from a public https URL (up to 25 MB) or base64 (up to 10 MB). Accepted types: image/jpeg, image/png, image/gif, image/webp, image/avif, application/pdf, application/msword, application/vnd.openxmlformats-officedocument.wordprocessingml.document, application/vnd.ms-excel, application/vnd.openxmlformats-officedocument.spreadsheetml.sheet, audio/mpeg, video/mp4. Images need alt text or decorative: true. Counts against the plan's storage.

- Scopes: `media:write`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `url` | string |  | Public https:// URL of the file |
| `base64` | string |  | File contents as base64 (or a data: URL) |
| `mimeType` | string |  | Required with base64 unless it is a data: URL |
| `filename` | string |  |  |
| `alt` | string |  | What the image shows, for screen readers |
| `decorative` | boolean |  | Purely decorative image: no alt text needed |
| `caption` | string |  |  |
| `folderId` | integer |  |  |

### `media_update`

**Update media details.** Change alt text, the decorative flag, caption or folder of a media file.

- Scopes: `media:write`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `alt` | string \| null |  |  |
| `decorative` | boolean |  |  |
| `caption` | string \| null |  |  |
| `folderId` | integer \| null |  |  |

### `media_delete`

**Delete a media file.** Permanently delete a media file. The preview lists where it is used (pages, posts, ...), which would show a broken image. Without confirm: true nothing is deleted.

- Scopes: `media:write`, `media:delete`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Destructive: yes (returns a preview unless `confirm: true`)

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `confirm` | boolean |  | Set to true to carry out this destructive action. Without it the tool only returns a preview of what would change. |

### `navigation_menus_list`

**List navigation menus.** The site's navigation menus by location (header, footer, utility, mobile, sidebar).

- Scopes: `tenant:read`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `location` | "header" \| "footer" \| "utility" \| "mobile" \| "sidebar" |  |  |

### `navigation_menus_get`

**Get a navigation menu.** A menu with its item tree (labels in the site's primary language; page links show the page id and path, and `anchor` when they link to a section of the page).

- Scopes: `tenant:read`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |

### `navigation_menus_create`

**Create a navigation menu.** Create a menu for a location, optionally with its items. The site shows the active menu for each location.

- Scopes: `settings:write`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes |  |
| `location` | "header" \| "footer" \| "utility" \| "mobile" \| "sidebar" | yes |  |
| `isActive` | boolean |  |  |
| `maxDepth` | integer |  |  |
| `showIcons` | boolean |  |  |
| `items` | object[] |  | The full item tree (replaces the current items) |
| `slug` | string |  |  |

### `navigation_menus_update`

**Update a navigation menu.** Change a menu. items replaces the whole tree: start from navigation_menus_get, keep item ids for items you keep (their translations are kept, and so are their stored icon and description when you leave those out), and send the full list. Labels are in the site's primary language. A page item can link to a section of the page with anchor (a block's Anchor ID, no "#"): the link becomes /#anchor on the home page, else <path>#anchor; send it again on update to keep it.

- Scopes: `settings:write`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `name` | string |  |  |
| `location` | "header" \| "footer" \| "utility" \| "mobile" \| "sidebar" |  |  |
| `isActive` | boolean |  |  |
| `maxDepth` | integer |  |  |
| `showIcons` | boolean |  |  |
| `items` | object[] |  | The full item tree (replaces the current items) |

### `tenant_launch_checklist`

**Launch checklist.** Check that the site's custom domain is ready to go live: DNS resolves, the TLS certificate is valid and not expiring, and security headers are sent. Probes the site's primary active custom domain (or another active one).

- Scopes: `tenant:read`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Read only

No input.

### `documents_list`

**List documents.** List documents in the library (agendas, minutes, forms...), newest first. Filter by category, status or title.

- Scopes: `tenant:read`
- Minimum role: scope only
- Plan feature: `documentLibrary`
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `category` | "form" \| "ordinance" \| "resolution" \| "report" \| "policy" \| "permit" \| "notice" \| "application" \| "budget" \| "contract" \| "agenda" \| "minutes" \| "other" |  |  |
| `status` | "draft" \| "published" \| "archived" |  |  |
| `search` | string |  |  |
| `page` | integer |  | Page number, default 1 |
| `limit` | integer |  | Items per page, default 20, max 100 |

### `documents_get`

**Get a document.** Get one document's metadata.

- Scopes: `tenant:read`
- Minimum role: scope only
- Plan feature: `documentLibrary`
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |

### `documents_create`

**Create a document.** Add a document to the library from a file already uploaded to the media library (fileId). Created as a draft unless publicationStatus is set.

- Scopes: `content:write`
- Minimum role: editor (3)
- Plan feature: `documentLibrary`
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `title` | string | yes |  |
| `slug` | string |  |  |
| `description` | string |  |  |
| `fileId` | integer | yes | Media id of the uploaded file in this site's library |
| `category` | "form" \| "ordinance" \| "resolution" \| "report" \| "policy" \| "permit" \| "notice" \| "application" \| "budget" \| "contract" \| "agenda" \| "minutes" \| "other" |  |  |
| `departmentIds` | integer[] |  |  |
| `tags` | string[] |  |  |
| `publicationStatus` | "draft" \| "published" \| "archived" |  |  |
| `publishedAt` | string \| null |  |  |
| `expiresAt` | string \| null |  |  |
| `versionNotes` | string |  |  |
| `visibility` | object |  |  |

### `documents_update`

**Update a document.** Change a document's metadata or replace its file. Send only the fields to change. bumpVersion: true records a new version without a new file.

- Scopes: `content:write`
- Minimum role: editor (3)
- Plan feature: `documentLibrary`
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `title` | string |  |  |
| `slug` | string |  |  |
| `description` | string |  |  |
| `fileId` | integer |  | Media id of the uploaded file in this site's library |
| `category` | "form" \| "ordinance" \| "resolution" \| "report" \| "policy" \| "permit" \| "notice" \| "application" \| "budget" \| "contract" \| "agenda" \| "minutes" \| "other" |  |  |
| `departmentIds` | integer[] |  |  |
| `tags` | string[] |  |  |
| `publicationStatus` | "draft" \| "published" \| "archived" |  |  |
| `publishedAt` | string \| null |  |  |
| `expiresAt` | string \| null |  |  |
| `versionNotes` | string |  |  |
| `visibility` | object |  |  |
| `bumpVersion` | boolean |  |  |

### `documents_delete`

**Delete a document.** Remove a document from the library (the media file stays). Without confirm: true this only previews.

- Scopes: `content:write`, `content:delete`
- Minimum role: tenant-admin (4)
- Plan feature: `documentLibrary`
- Destructive: yes (returns a preview unless `confirm: true`)

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `confirm` | boolean |  | Set to true to carry out this destructive action. Without it the tool only returns a preview of what would change. |

### `departments_list`

**List departments.** List departments in display order. parentDepartmentId: 0 lists top-level departments only.

- Scopes: `tenant:read`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `search` | string |  |  |
| `parentDepartmentId` | integer |  |  |
| `page` | integer |  | Page number, default 1 |
| `limit` | integer |  | Items per page, default 20, max 100 |

### `departments_get`

**Get a department.** Get one department with its description as Markdown.

- Scopes: `tenant:read`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |

### `departments_create`

**Create a department.** Create a department.

- Scopes: `content:write`
- Minimum role: editor (3)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes |  |
| `slug` | string |  |  |
| `descriptionMarkdown` | string |  |  |
| `contactEmail` | string \| null |  |  |
| `contactPhone` | string \| null |  |  |
| `contactFax` | string \| null |  |  |
| `address` | object |  |  |
| `operatingHours` | object |  | Per weekday { open, close, closed } plus an optional note string |
| `parentDepartmentId` | integer \| null |  |  |
| `headStaffId` | integer \| null |  | Staff directory id of the department head |
| `pageId` | integer \| null |  | Page id for the department page |
| `order` | integer |  |  |

### `departments_update`

**Update a department.** Change a department. Send only the fields to change.

- Scopes: `content:write`
- Minimum role: editor (3)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `name` | string |  |  |
| `slug` | string |  |  |
| `descriptionMarkdown` | string |  |  |
| `contactEmail` | string \| null |  |  |
| `contactPhone` | string \| null |  |  |
| `contactFax` | string \| null |  |  |
| `address` | object |  |  |
| `operatingHours` | object |  | Per weekday { open, close, closed } plus an optional note string |
| `parentDepartmentId` | integer \| null |  |  |
| `headStaffId` | integer \| null |  | Staff directory id of the department head |
| `pageId` | integer \| null |  | Page id for the department page |
| `order` | integer |  |  |

### `departments_delete`

**Delete a department.** Delete a department. Refused while staff or sub-departments belong to it. Without confirm: true this only previews.

- Scopes: `content:write`, `content:delete`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Destructive: yes (returns a preview unless `confirm: true`)

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `confirm` | boolean |  | Set to true to carry out this destructive action. Without it the tool only returns a preview of what would change. |

### `departments_reorder`

**Reorder departments.** Set the display order of departments. Ids from other sites are reported as not found.

- Scopes: `content:write`
- Minimum role: editor (3)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `items` | object[] | yes | New display order: [{ id, order }] |

### `staff_list`

**List staff.** List the staff directory in display order. Filter by department or a name/title search.

- Scopes: `tenant:read`
- Minimum role: scope only
- Plan feature: none
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `departmentId` | integer |  |  |
| `search` | string |  |  |
| `page` | integer |  | Page number, default 1 |
| `limit` | integer |  | Items per page, default 20, max 100 |

### `staff_get`

**Get a staff member.** Get one staff directory entry with the bio as Markdown.

- Scopes: `tenant:read`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |

### `staff_create`

**Add a staff member.** Add someone to the staff directory.

- Scopes: `content:write`
- Minimum role: editor (3)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `firstName` | string | yes |  |
| `lastName` | string | yes |  |
| `title` | string | yes | Job title |
| `departmentId` | integer | yes |  |
| `suffix` | string \| null |  |  |
| `credentials` | string \| null |  |  |
| `email` | string \| null |  |  |
| `phone` | string \| null |  |  |
| `extension` | string \| null |  |  |
| `showEmail` | boolean |  |  |
| `officeLocation` | string \| null |  |  |
| `officeHours` | string \| null |  |  |
| `photoId` | integer \| null |  | Image media id |
| `bioMarkdown` | string |  |  |
| `order` | integer |  |  |
| `isPublic` | boolean |  | Show in the public staff directory (default true) |

### `staff_update`

**Update a staff member.** Change a staff directory entry. Send only the fields to change.

- Scopes: `content:write`
- Minimum role: editor (3)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `firstName` | string |  |  |
| `lastName` | string |  |  |
| `title` | string |  | Job title |
| `departmentId` | integer |  |  |
| `suffix` | string \| null |  |  |
| `credentials` | string \| null |  |  |
| `email` | string \| null |  |  |
| `phone` | string \| null |  |  |
| `extension` | string \| null |  |  |
| `showEmail` | boolean |  |  |
| `officeLocation` | string \| null |  |  |
| `officeHours` | string \| null |  |  |
| `photoId` | integer \| null |  | Image media id |
| `bioMarkdown` | string |  |  |
| `order` | integer |  |  |
| `isPublic` | boolean |  | Show in the public staff directory (default true) |

### `staff_delete`

**Delete a staff member.** Remove someone from the staff directory. Without confirm: true this only previews.

- Scopes: `content:write`, `content:delete`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Destructive: yes (returns a preview unless `confirm: true`)

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `confirm` | boolean |  | Set to true to carry out this destructive action. Without it the tool only returns a preview of what would change. |

### `staff_reorder`

**Reorder staff.** Set the display order of staff members. Ids from other sites are reported as not found.

- Scopes: `content:write`
- Minimum role: editor (3)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `items` | object[] | yes | New display order: [{ id, order }] |

### `branding_get`

**Get branding.** Read the site's branding: logo, dark-mode logo, footer logo, favicon and social image (media ids), colours (hex), fonts, heading styles (H1-H3; null = built-in), card colours (null = site default), menu colours (popovers; null = the card colours), links (useDefault true = the site ignores the link colours), dark mode, inverse section colours, the accessibility menu and layout. Colour roles: primary = brand (site header, headings, identity) and the action colour when the accent is too light; secondary = highlight (badges, highlights); accent = action (buttons and links) when it reaches 4.5:1 on the page background, otherwise the primary colour darkened until it reads; tertiary is stored but not used on the site yet. background, foreground, muted, mutedForeground, border, success, warning and error are the page and status colours. darkMode: enabled = visitors can switch to dark mode (off: always light; contrast checks skip dark mode). defaultMode = what visitors see before they choose: light, dark or system (the device setting); null = system when the older autoDetect is on, else light. colors = dark mode colours (hex; null = the built-in dark colour: background #111827, text #f9fafb, cards and menus #1f2937, muted #374151, muted text #a8b1bd, borders #374151; links and buttons derived from the brand colours). Text, card text, menu text, muted text, link and action colours are moved on the site until they reach 4.5:1 on the dark background, cards, menus and muted panels; a dark background without card, muted or border colours gets tints of itself. action = buttons and action links in dark mode (its text colour is picked to read on it); without it the light-mode rule applies on the dark page (the accent when it reads there, else the primary colour lightened). Sections set to the inverse (dark) scheme use a set dark background as their surface and the other dark colours too, even with dark mode off. inverseScheme: colours of sections with style.scheme "inverse" (works with dark mode on or off). background = the section surface (darkened on the site only if the text cannot reach 10:1 on it; a set background stops the dark mode colours being used in those sections); foreground = text (a light colour; a dark one is ignored); accent = buttons and links (moved until it reaches 4.5:1; button text picked to read on it). null = derived: the dark mode colours when set, else the brand colour darkened. Precedence: inverseScheme > darkMode.colors > brand-derived. accessibilityControl: fallbackButton 'auto' (default) = a floating accessibility button on pages whose layout has no accessibility panel in a widget bar; 'always' = on every page; 'hidden' = never. WARNING: hidden on a site with no widget bar accessibility panel leaves visitors with no text size, contrast or motion controls. position = the floating button's corner (bottom-left, bottom-right, top-left, top-right; default bottom-left). options = which controls the menu offers on the floating button and every widget bar accessibility panel (fontSize: Text size, contrast: High contrast, reducedMotion: Reduce motion, dyslexiaFont: Dyslexia-friendly font, linkHighlight: Highlight links); default all true.

- Scopes: `tenant:read`
- Minimum role: editor (3)
- Plan feature: none
- Read only

No input.

### `branding_update`

**Update branding.** Change logos (media ids), colours, fonts, heading styles (sizeMobile = phone size), card and menu colours, links, dark mode (on/off, default mode, dark colours), inverse section colours (inverseScheme), the accessibility menu (accessibilityControl) or layout. Send only the groups and fields to change; the rest are kept. Changes the whole public site immediately. Fonts must be bundled with the site: Inter (inter), Open Sans (open-sans), Roboto (roboto), Source Sans 3 (source-sans-pro), Lato (lato), Montserrat (montserrat), Poppins (poppins), Nunito (nunito), PT Sans (pt-sans), Public Sans (public-sans), Space Grotesk (space-grotesk), Playfair Display (playfair-display), Merriweather (merriweather), Source Serif 4 (source-serif-4). Returns `warnings` for colour pairs below WCAG AA that the site will adjust, and when hiding the floating accessibility button. accessibilityControl: fallbackButton 'auto' (default) = a floating accessibility button on pages whose layout has no accessibility panel in a widget bar; 'always' = on every page; 'hidden' = never. WARNING: hidden on a site with no widget bar accessibility panel leaves visitors with no text size, contrast or motion controls. position = the floating button's corner (bottom-left, bottom-right, top-left, top-right; default bottom-left). options = which controls the menu offers on the floating button and every widget bar accessibility panel (fontSize: Text size, contrast: High contrast, reducedMotion: Reduce motion, dyslexiaFont: Dyslexia-friendly font, linkHighlight: Highlight links); default all true.

- Scopes: `branding:write`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `logos` | object |  |  |
| `colors` | object |  | Colour roles: primary = brand (site header, headings, identity) and the action colour when the accent is too light; secondary = highlight (badges, highlights); accent = action (buttons and links) when it reaches 4.5:1 on the page background, otherwise the primary colour darkened until it reads; tertiary is stored but not used on the site yet. background, foreground, muted, mutedForeground, border, success, warning and error are the page and status colours. |
| `fonts` | object |  |  |
| `headingStyles` | object |  | Heading styles for H1-H3 (Heading block and rich-text headings). Each level is merged over its current values |
| `cards` | object |  |  |
| `links` | object |  |  |
| `popovers` | object |  | Menus and dropdowns (language, accessibility and navigation menus) in light mode; dark mode uses darkMode.colors.popover |
| `darkMode` | object |  | darkMode: enabled = visitors can switch to dark mode (off: always light; contrast checks skip dark mode). defaultMode = what visitors see before they choose: light, dark or system (the device setting); null = system when the older autoDetect is on, else light. colors = dark mode colours (hex; null = the built-in dark colour: background #111827, text #f9fafb, cards and menus #1f2937, muted #374151, muted text #a8b1bd, borders #374151; links and buttons derived from the brand colours). Text, card text, menu text, muted text, link and action colours are moved on the site until they reach 4.5:1 on the dark background, cards, menus and muted panels; a dark background without card, muted or border colours gets tints of itself. action = buttons and action links in dark mode (its text colour is picked to read on it); without it the light-mode rule applies on the dark page (the accent when it reads there, else the primary colour lightened). Sections set to the inverse (dark) scheme use a set dark background as their surface and the other dark colours too, even with dark mode off. |
| `inverseScheme` | object |  | inverseScheme: colours of sections with style.scheme "inverse" (works with dark mode on or off). background = the section surface (darkened on the site only if the text cannot reach 10:1 on it; a set background stops the dark mode colours being used in those sections); foreground = text (a light colour; a dark one is ignored); accent = buttons and links (moved until it reaches 4.5:1; button text picked to read on it). null = derived: the dark mode colours when set, else the brand colour darkened. Precedence: inverseScheme > darkMode.colors > brand-derived. |
| `accessibilityControl` | object |  | accessibilityControl: fallbackButton 'auto' (default) = a floating accessibility button on pages whose layout has no accessibility panel in a widget bar; 'always' = on every page; 'hidden' = never. WARNING: hidden on a site with no widget bar accessibility panel leaves visitors with no text size, contrast or motion controls. position = the floating button's corner (bottom-left, bottom-right, top-left, top-right; default bottom-left). options = which controls the menu offers on the floating button and every widget bar accessibility panel (fontSize: Text size, contrast: High contrast, reducedMotion: Reduce motion, dyslexiaFont: Dyslexia-friendly font, linkHighlight: Highlight links); default all true. |
| `spacing` | object |  |  |

### `domains_list`

**List custom domains.** List the site's custom domains with verification, DNS and certificate status, plus the domain limit and the built-in address.

- Scopes: `tenant:read`
- Minimum role: editor (3)
- Plan feature: none
- Read only

No input.

### `domains_get`

**Get a custom domain.** One custom domain's status and the DNS records to create at the domain registrar.

- Scopes: `tenant:read`
- Minimum role: editor (3)
- Plan feature: none
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |

### `domains_add`

**Add a custom domain.** Add a custom domain (e.g. www.millbrook.gov). Needs custom domains in the plan (or the add-on) and room under the domain limit, and is refused with trial_restricted during a free trial without a card (the owner must choose a plan in Billing > Plans first; do not retry). Returns the DNS records to create; then call domains_check_dns.

- Scopes: `settings:write`
- Minimum role: editor (3)
- Plan feature: none
- Free trial without a card: refused (`trial_restricted`, locks `customDomains`); the owner must choose a plan first
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `domain` | string | yes | Host name only, no scheme or path |

### `domains_check_dns`

**Check a domain's DNS.** Check whether the DNS records are in place; when they are, the certificate is requested. Limited to one check per 30 seconds per domain. A pending domain cannot go live during a free trial without a card (trial_restricted).

- Scopes: `settings:write`
- Minimum role: editor (3)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |

### `domains_remove`

**Remove a custom domain.** Remove a custom domain and its certificate. Visitors using it will no longer reach the site. Without confirm: true this only shows what would be removed.

- Scopes: `settings:write`
- Minimum role: editor (3)
- Plan feature: none
- Destructive: yes (returns a preview unless `confirm: true`)

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `confirm` | boolean |  | Set to true to carry out this destructive action. Without it the tool only returns a preview of what would change. |

### `forms_list`

**List forms.** List this site's forms, most recently changed first.

- Scopes: `tenant:read`
- Minimum role: editor (3)
- Plan feature: `forms`
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `page` | integer |  | Page number, default 1 |
| `limit` | integer |  | Items per page, default 20, max 100 |

### `forms_get`

**Get a form.** Get one form: settings, layout (sections) and the fields of its linked database.

- Scopes: `tenant:read`
- Minimum role: editor (3)
- Plan feature: `forms`
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |

### `form_templates_list`

**List form templates.** Platform form templates ("Start from a template"). Pass a template id to forms_create as templateId.

- Scopes: `tenant:read`
- Minimum role: editor (3)
- Plan feature: `forms`
- Read only

No input.

### `forms_create`

**Create a form.** Create a form. Either pass templateId (from form_templates_list) to copy a template, or databaseFields (+ sections; without sections all fields go in one section) to create the form with a new responses database. With neither, the form is created empty.

- Scopes: `forms:write`
- Minimum role: tenant-admin (4)
- Plan feature: `forms`
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes |  |
| `slug` | string |  | Generated from the name when omitted |
| `templateId` | integer |  |  |
| `databaseFields` | object[] |  | The questions, as custom-database fields: { id?, name, label, type (FIELD_TYPES key), required?, options?: [{ label, value }], conditions? }. name is lowercase with underscores; id is a UUID, generated when omitted (keep existing ids on update); other field settings take their defaults |
| `sections` | object[] |  | Form layout: [{ id, title, description?, fields: [{ id, databaseField: <field id or name>, labelOverride?, ... }], conditions? }] |
| `description` | string |  |  |
| `formType` | "public" \| "admin" \| "both" |  | public (default), admin (staff-only) or both |
| `submitButtonText` | string |  |  |
| `enableCaptcha` | boolean |  |  |
| `requireAuthentication` | boolean |  |  |

### `forms_update`

**Update a form.** Change a form. Send only what changes. databaseFields replaces the linked database's fields (the form must have one); sections replaces the layout, and every layout field must exist in the fields.

- Scopes: `forms:write`
- Minimum role: tenant-admin (4)
- Plan feature: `forms`
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `name` | string |  |  |
| `slug` | string |  |  |
| `description` | string |  |  |
| `formType` | "public" \| "admin" \| "both" |  | public (default), admin (staff-only) or both |
| `submitButtonText` | string |  |  |
| `enableCaptcha` | boolean |  |  |
| `requireAuthentication` | boolean |  |  |
| `successMessage` | string \| null |  | Plain text shown after submitting |
| `allowAnonymous` | boolean |  |  |
| `acceptingSubmissions` | boolean |  |  |
| `maxSubmissions` | integer \| null |  |  |
| `openDate` | string \| null |  |  |
| `closeDate` | string \| null |  |  |
| `closedMessage` | string \| null |  |  |
| `successRedirect` | string \| null |  | URL to send people to after submitting, instead of the success message |
| `allowSaveDraft` | boolean |  | Let people save a draft and come back |
| `notifyEmails` | string[] \| null |  | Staff email addresses notified of each submission (replaces the list) |
| `notifyWebhook` | string \| null |  | https URL that receives a JSON POST for each submission |
| `sendConfirmationEmail` | boolean |  | Email the submitter (the first email field on the form) |
| `confirmationEmailTemplate` | string \| null |  | Plain-text confirmation message |
| `rateLimitPerIp` | integer \| null |  | Max submissions per IP per hour, 0 = unlimited |
| `databaseFields` | object[] |  | The questions, as custom-database fields: { id?, name, label, type (FIELD_TYPES key), required?, options?: [{ label, value }], conditions? }. name is lowercase with underscores; id is a UUID, generated when omitted (keep existing ids on update); other field settings take their defaults |
| `sections` | object[] |  | Form layout: [{ id, title, description?, fields: [{ id, databaseField: <field id or name>, labelOverride?, ... }], conditions? }] |

### `forms_delete`

**Delete a form.** Permanently delete a form. Its linked database and submissions are kept. Without confirm: true this only shows what would be deleted.

- Scopes: `forms:write`, `forms:delete`
- Minimum role: tenant-admin (4)
- Plan feature: `forms`
- Destructive: yes (returns a preview unless `confirm: true`)

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `confirm` | boolean |  | Set to true to carry out this destructive action. Without it the tool only returns a preview of what would change. |

### `form_submissions_list`

**List form submissions.** Submissions of one form, newest first, drafts excluded: the same fields as the form editor's Submissions tab (status, date, answers, attached file names).

- Scopes: `tenant:read`
- Minimum role: editor (3)
- Plan feature: `forms`
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `formId` | integer | yes |  |
| `page` | integer |  | Page number, default 1 |
| `limit` | integer |  | Items per page, default 20, max 100 |

### `databases_list`

**List custom databases.** This site's custom databases ("Collections" in the admin), including form response databases.

- Scopes: `tenant:read`
- Minimum role: viewer (1)
- Plan feature: `databases`
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `page` | integer |  | Page number, default 1 |
| `limit` | integer |  | Items per page, default 20, max 100 |

### `databases_get`

**Get a database schema.** A custom database: settings, linked workflow and its full field definitions (id, name, label, type, required, options, conditions, ...).

- Scopes: `tenant:read`
- Minimum role: viewer (1)
- Plan feature: `databases`
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |

### `database_templates_list`

**List database templates.** Platform collection templates (the "Start from a template" gallery). locked: true means the site's plan cannot use it. Pass an id to databases_create as templateId.

- Scopes: `tenant:read`
- Minimum role: editor (3)
- Plan feature: `databases`
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `category` | string |  |  |
| `search` | string |  |  |
| `page` | integer |  | Page number, default 1 |
| `limit` | integer |  | Items per page, default 20, max 100 |

### `status_workflows_list`

**List status workflows.** This site's entry status workflows (they come from collection templates; there is no workflow editor): statuses and transitions. Link one to a database with databases_update workflowId.

- Scopes: `tenant:read`
- Minimum role: viewer (1)
- Plan feature: `databases`
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `page` | integer |  | Page number, default 1 |
| `limit` | integer |  | Items per page, default 20, max 100 |

### `databases_create`

**Create a database.** Create a custom database. Either pass templateId (from database_templates_list; copies its fields, forms and workflow, optionally sample entries) or fields (+ settings). The slug is generated from the name when omitted and cannot be changed later.

- Scopes: `forms:write`
- Minimum role: tenant-admin (4)
- Plan feature: `databases`
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes |  |
| `slug` | string |  |  |
| `templateId` | integer |  |  |
| `includeSampleData` | boolean |  | Template only: also copy its sample entries |
| `fields` | object[] |  |  |
| `description` | string \| null |  |  |
| `icon` | string |  | Lucide icon name, e.g. building, calendar |
| `visibility` | "admin_only" \| "public_read" \| "public_submit" |  | admin_only (default): staff only; public_read: entries can be shown on the site; public_submit: also accepts public submissions |
| `requireApprovalForPublic` | boolean |  | When true (default) only published entries (database_entries_publish) show on the site |
| `enableVersionHistory` | boolean |  |  |
| `enablePublicDirectory` | boolean |  |  |
| `enableApi` | boolean |  |  |
| `enableWebhooks` | boolean |  |  |
| `titleField` | string \| null |  | Field name used as the entry title (text, number, choice or date field) |
| `displayFields` | string[] |  | Up to 6 field names shown as list columns |

### `databases_update`

**Update database settings.** Change a database's settings (the General, Display, Access and Workflow tabs). Send only what changes. Fields are changed with database_fields_add / _update / _remove / _reorder; the slug cannot change.

- Scopes: `forms:write`
- Minimum role: tenant-admin (4)
- Plan feature: `databases`
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `name` | string |  |  |
| `description` | string \| null |  |  |
| `icon` | string |  | Lucide icon name, e.g. building, calendar |
| `visibility` | "admin_only" \| "public_read" \| "public_submit" |  | admin_only (default): staff only; public_read: entries can be shown on the site; public_submit: also accepts public submissions |
| `requireApprovalForPublic` | boolean |  | When true (default) only published entries (database_entries_publish) show on the site |
| `enableVersionHistory` | boolean |  |  |
| `enablePublicDirectory` | boolean |  |  |
| `enableApi` | boolean |  |  |
| `enableWebhooks` | boolean |  |  |
| `titleField` | string \| null |  | Field name used as the entry title (text, number, choice or date field) |
| `displayFields` | string[] |  | Up to 6 field names shown as list columns |
| `workflowId` | integer \| null |  | Link a status workflow (status_workflows_list), or null to unlink |

### `database_fields_add`

**Add database fields.** Add fields to a database, at the end or at position (0-based). Existing entries keep their data; a new required field applies to new and edited entries.

- Scopes: `forms:write`
- Minimum role: tenant-admin (4)
- Plan feature: `databases`
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `databaseId` | integer | yes |  |
| `fields` | object[] | yes |  |
| `position` | integer |  |  |

### `database_fields_update`

**Update a database field.** Change one field's settings (label, required, options, help text, validation, conditions, visibility, ...). Entry data is keyed by the field name, so renaming a field or changing its type on a database with entries strands the stored values: that is refused unless acknowledgeDataChange is true (the error says how many entries and what refers to the field). The entry title and list columns follow a rename.

- Scopes: `forms:write`
- Minimum role: tenant-admin (4)
- Plan feature: `databases`
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `databaseId` | integer | yes |  |
| `field` | string | yes | The field id or name |
| `changes` | object | yes | The settings to change (same shape as a field; id cannot change) |
| `acknowledgeDataChange` | boolean |  | Required to rename or retype a field when the database has entries |

### `database_fields_remove`

**Remove a database field.** Remove a field. Stored values stay in the entries but are no longer shown, validated or exported. Refused while a form layout or another field's conditions or calculation uses it. Without confirm: true this only shows what would change (entry count and what refers to the field).

- Scopes: `forms:write`
- Minimum role: tenant-admin (4)
- Plan feature: `databases`
- Destructive: yes (returns a preview unless `confirm: true`)

| Input | Type | Required | Description |
|---|---|---|---|
| `databaseId` | integer | yes |  |
| `field` | string | yes | The field id or name |
| `confirm` | boolean |  | Set to true to carry out this destructive action. Without it the tool only returns a preview of what would change. |

### `database_fields_reorder`

**Reorder database fields.** Set the field order: every field id or name, each once, in the new order.

- Scopes: `forms:write`
- Minimum role: tenant-admin (4)
- Plan feature: `databases`
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `databaseId` | integer | yes |  |
| `order` | string[] | yes |  |

### `databases_delete`

**Delete a database.** Permanently delete a custom database. Refused while it has entries (including deleted ones kept for history), as in the admin: delete the entries first. Without confirm: true this only shows what would be deleted.

- Scopes: `forms:write`, `forms:delete`
- Minimum role: tenant-admin (4)
- Plan feature: `databases`
- Destructive: yes (returns a preview unless `confirm: true`)

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `confirm` | boolean |  | Set to true to carry out this destructive action. Without it the tool only returns a preview of what would change. |

### `database_entries_list`

**List database entries.** Entries of one custom database, newest first. Only fields your role may view are included; sensitive fields are masked.

- Scopes: `tenant:read`
- Minimum role: viewer (1)
- Plan feature: `databases`
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `databaseId` | integer | yes |  |
| `status` | string |  |  |
| `page` | integer |  | Page number, default 1 |
| `limit` | integer |  | Items per page, default 20, max 100 |

### `database_entries_get`

**Get a database entry.** One entry, with the same field filtering as database_entries_list.

- Scopes: `tenant:read`
- Minimum role: viewer (1)
- Plan feature: `databases`
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |

### `database_entries_create`

**Add a database entry.** Add an entry. data is checked against the fields (type, required, options, conditions) and errors name the field. status: one of the linked workflow's statuses (default: its default status); leave it out when there is no workflow. New entries are not public; see database_entries_publish.

- Scopes: `content:write`
- Minimum role: author (2)
- Plan feature: `databases`
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `databaseId` | integer | yes |  |
| `data` | object | yes | Field values keyed by field name. Upload fields take media ids; lookup fields take entry ids of the lookup database |
| `title` | string |  | Only used when the database has no title field |
| `status` | string |  |  |

### `database_entries_bulk_create`

**Add several database entries.** Add up to 50 entries to one database. Every entry is checked first; if any is invalid nothing is saved and the errors list each one by index.

- Scopes: `content:write`
- Minimum role: author (2)
- Plan feature: `databases`
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `databaseId` | integer | yes |  |
| `entries` | object[] | yes |  |

### `database_entries_update`

**Update a database entry.** Change some of an entry's field values (send only the fields that change; null clears one). Authors can change only entries they created. Status changes go through database_entries_transition; publishing through database_entries_publish.

- Scopes: `content:write`
- Minimum role: author (2)
- Plan feature: `databases`
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `data` | object | yes | Field values keyed by field name. Upload fields take media ids; lookup fields take entry ids of the lookup database |
| `assignedToId` | integer \| null |  | Editors: assign the entry to an admin user of this site, or null |

### `database_entries_delete`

**Delete database entries.** Delete up to 100 entries (soft delete, as in the admin: they disappear from lists and the site, the database's entry count drops, workflows and webhooks are told, and each deletion is in the collection's history). Without confirm: true this only shows what would be deleted.

- Scopes: `content:write`, `content:delete`
- Minimum role: editor (3)
- Plan feature: `databases`
- Destructive: yes (returns a preview unless `confirm: true`)

| Input | Type | Required | Description |
|---|---|---|---|
| `ids` | integer[] | yes |  |
| `confirm` | boolean |  | Set to true to carry out this destructive action. Without it the tool only returns a preview of what would change. |

### `database_entries_publish`

**Publish or unpublish database entries.** Approve and publish (publish: true) or unpublish entries of databases that require approval (requireApprovalForPublic), up to 100 at a time. Only published entries of a public_read or public_submit database show on the site (Collection List block).

- Scopes: `content:write`
- Minimum role: editor (3)
- Plan feature: `databases`
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `entryIds` | integer[] | yes |  |
| `publish` | boolean | yes |  |

### `database_entry_transitions_list`

**List an entry's status transitions.** The entry's current workflow status and the transitions you may run on it now (empty when the database has no workflow).

- Scopes: `tenant:read`
- Minimum role: viewer (1)
- Plan feature: `databases`
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |

### `database_entries_transition`

**Move an entry through its workflow.** Run one workflow transition (id from database_entry_transitions_list) on an entry, with the same checks as the admin (allowed roles, required fields, assignment, comment) and its actions (emails, webhooks). Authors can move only entries they created.

- Scopes: `content:write`
- Minimum role: author (2)
- Plan feature: `databases`
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `transitionId` | string | yes |  |
| `comment` | string |  |  |

### `database_entry_comments_list`

**List entry comments.** Staff comments on an entry, newest first. Internal comments are shown to Editors and above only.

- Scopes: `tenant:read`
- Minimum role: author (2)
- Plan feature: `databases`
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `entryId` | integer | yes |  |
| `page` | integer |  | Page number, default 1 |
| `limit` | integer |  | Items per page, default 20, max 100 |

### `database_entry_comments_add`

**Comment on an entry.** Add a staff comment to an entry. isInternal (staff-only note) is honoured for Editors and above.

- Scopes: `content:write`
- Minimum role: author (2)
- Plan feature: `databases`
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `entryId` | integer | yes |  |
| `text` | string | yes |  |
| `isInternal` | boolean |  |  |

### `users_list`

**List admin users.** List the admin users of this site, newest first. Filter by role level, active status or a name/email search.

- Scopes: `tenant:read`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `roleLevel` | integer |  |  |
| `isActive` | boolean |  |  |
| `search` | string |  |  |
| `page` | integer |  | Page number, default 1 |
| `limit` | integer |  | Items per page, default 20, max 100 |

### `users_get`

**Get an admin user.** Get one admin user. Like the admin screen, Tenant Admins can open anyone up to Tenant Admin (never a super admin).

- Scopes: `tenant:read`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |

### `users_invite`

**Invite an admin user.** Invite someone to administer this site. They get an email with a link (valid 24 hours) to set their password. roleLevel: 1 viewer, 2 author, 3 editor, 4 Tenant Admin; You can give any role up to Tenant Admin. Counts against the plan's user (and admin) seats.

- Scopes: `users:write`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `email` | string | yes |  |
| `firstName` | string | yes |  |
| `lastName` | string | yes |  |
| `roleLevel` | integer | yes |  |
| `roleName` | string |  | Optional custom title, e.g. "Deputy Clerk" |

### `users_change_role`

**Change a user's role.** Change an admin user's role level (1 viewer, 2 author, 3 editor, 4 Tenant Admin). You can change anyone up to Tenant Admin and give any role up to Tenant Admin; never your own role, and never remove the last Tenant Admin.

- Scopes: `users:write`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `roleLevel` | integer | yes |  |

### `users_deactivate`

**Deactivate a user.** Stop an admin user from signing in (reversible with users_reactivate). Not your own account, and not the last Tenant Admin. Without confirm: true this only previews.

- Scopes: `users:write`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Destructive: yes (returns a preview unless `confirm: true`)

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `confirm` | boolean |  | Set to true to carry out this destructive action. Without it the tool only returns a preview of what would change. |

### `users_reactivate`

**Reactivate a user.** Let a deactivated admin user sign in again. Without confirm: true this only previews.

- Scopes: `users:write`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Destructive: yes (returns a preview unless `confirm: true`)

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `confirm` | boolean |  | Set to true to carry out this destructive action. Without it the tool only returns a preview of what would change. |

### `subscribers_list`

**List email subscribers.** List email subscribers, newest first. Filter by status, topic or an email search.

- Scopes: `tenant:read`
- Minimum role: tenant-admin (4)
- Plan feature: none
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `status` | "pending" \| "confirmed" \| "unsubscribed" \| "bounced" \| "spam_complaint" |  |  |
| `topic` | string |  |  |
| `search` | string |  | Matches email |
| `page` | integer |  | Page number, default 1 |
| `limit` | integer |  | Items per page, default 20, max 100 |

### `subscription_groups_list`

**List subscription groups.** The site's email subscription groups (the lists residents sign up to), newest first, with confirmed subscriber counts. Put a group's id in a Subscription block's groups prop (pages_update / templates_update) or a newsletter's targetGroupIds. Only active groups accept signups.

- Scopes: `tenant:read`
- Minimum role: editor (3)
- Plan feature: `newsletters`
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `status` | "active" \| "archived" |  |  |
| `search` | string |  | Matches name or slug |
| `page` | integer |  | Page number, default 1 |
| `limit` | integer |  | Items per page, default 20, max 100 |

### `subscription_groups_create`

**Create a subscription group.** Create an active email subscription group residents can sign up to. Nobody is subscribed or emailed by this. Returns the id for a Subscription block's groups prop or a newsletter's targetGroupIds.

- Scopes: `content:write`
- Minimum role: tenant-admin (4)
- Plan feature: `newsletters`
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes | Shown to residents on signup forms and the preference centre |
| `slug` | string |  | Defaults to one made from the name; unique on this site |
| `description` | string |  | Shown on signup forms and the preference centre |
| `requireDoubleOptIn` | boolean |  | Residents confirm by email before they are subscribed. Default true |
| `sendWelcomeEmail` | boolean |  | Email new subscribers a welcome message. Default true |
| `welcomeEmailSubject` | string |  |  |
| `welcomeEmailBody` | string |  |  |

### `newsletters_list`

**List newsletters.** List newsletters (drafts, scheduled and sent), most recently changed first.

- Scopes: `tenant:read`
- Minimum role: editor (3)
- Plan feature: `newsletters`
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `status` | "draft" \| "scheduled" \| "sent" |  |  |
| `page` | integer |  | Page number, default 1 |
| `limit` | integer |  | Items per page, default 20, max 100 |

### `newsletters_get`

**Get a newsletter.** Get one newsletter with its introduction as Markdown.

- Scopes: `tenant:read`
- Minimum role: editor (3)
- Plan feature: `newsletters`
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |

### `newsletters_create`

**Create a newsletter draft.** Create a newsletter as a draft. Nothing is sent; use newsletter_send to send it.

- Scopes: `content:write`
- Minimum role: editor (3)
- Plan feature: `newsletters`
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `title` | string | yes |  |
| `subject` | string |  |  |
| `preheader` | string |  |  |
| `introductionMarkdown` | string |  | Introduction at the top of the email, Markdown |
| `postIds` | integer[] |  | Posts to include, from posts_list |
| `targetGroupIds` | integer[] |  | Subscription group ids to send to |

### `newsletters_update`

**Update a newsletter draft.** Change a draft newsletter. Send only the fields to change. Scheduled or sent newsletters cannot be changed here.

- Scopes: `content:write`
- Minimum role: editor (3)
- Plan feature: `newsletters`
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `title` | string |  |  |
| `subject` | string |  |  |
| `preheader` | string |  |  |
| `introductionMarkdown` | string |  | Introduction at the top of the email, Markdown |
| `postIds` | integer[] |  | Posts to include, from posts_list |
| `targetGroupIds` | integer[] |  | Subscription group ids to send to |

### `newsletter_send`

**Send a newsletter.** Send a newsletter to its subscription groups now. Cannot be undone. Without confirm: true this only shows the recipient count. During a free trial without a card it is refused with trial_restricted unless every recipient is one of the site's own staff; tell the owner to choose a plan in Billing > Plans rather than retrying.

- Scopes: `engage:send`
- Minimum role: tenant-admin (4)
- Plan feature: `newsletters`
- Destructive: yes (returns a preview unless `confirm: true`)

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `confirm` | boolean |  | Set to true to carry out this destructive action. Without it the tool only returns a preview of what would change. |

### `sms_broadcasts_list`

**List SMS broadcasts.** List SMS broadcasts with delivery counts, newest first.

- Scopes: `tenant:read`
- Minimum role: editor (3)
- Plan feature: `sms`
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `status` | "scheduled" \| "sending" \| "sent" \| "failed" \| "cancelled" |  |  |
| `page` | integer |  | Page number, default 1 |

### `sms_broadcast_send`

**Send an SMS broadcast.** Text a message to SMS subscribers now, or schedule it with sendAt (within the allowed window). A STOP footer is added. Refused when the month's texts cannot cover every recipient. Without confirm: true this only shows recipients and texts needed.

- Scopes: `engage:send`
- Minimum role: tenant-admin (4)
- Plan feature: `sms`
- Free trial without a card: refused (`trial_restricted`, locks `bulkMessaging`); the owner must choose a plan first
- Destructive: yes (returns a preview unless `confirm: true`)

| Input | Type | Required | Description |
|---|---|---|---|
| `message` | string | yes |  |
| `audience` | string | yes | 'all', 'department:<id>' or 'category:<topic>' |
| `sendAt` | string \| null |  |  |
| `confirm` | boolean |  | Set to true to carry out this destructive action. Without it the tool only returns a preview of what would change. |

### `analytics_summary`

**Analytics summary.** Traffic summary for a date range (default: the last 30 days): visitors, sessions, page views, bounce rate, top pages, top search terms and searches with no results, and form submission count.

- Scopes: `analytics:read`
- Minimum role: editor (3)
- Plan feature: none
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `start` | string |  | ISO 8601 date-time, e.g. 2026-12-24T18:00:00-05:00 |
| `end` | string |  | ISO 8601 date-time, e.g. 2026-12-24T18:00:00-05:00 |
| `topLimit` | integer |  | How many top pages and search terms, default 10 |

### `translations_status`

**Translation status.** The site's languages (primary first) and, per language, how many translatable fields are translated, need review (machine translated) or missing, plus the automatic-translation allowance used this month.

- Scopes: `tenant:read`
- Minimum role: viewer (1)
- Plan feature: none
- Read only

No input.

### `translations_list`

**List translations.** Translatable fields of pages, posts, events, navigation menus, post categories, tags and event types, with every site language's text and status (reviewed, auto = machine translated and needs review, missing). Filter by content type, one document, title search, or a language and status (e.g. language "es", status "missing").

- Scopes: `tenant:read`
- Minimum role: editor (3)
- Plan feature: none
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `contentType` | "page" \| "post" \| "event" \| "navigation" \| "category" \| "tag" \| "event-type" |  | page, post, event, navigation, category (post category), tag or event-type |
| `contentId` | integer |  | One document (needs contentType) |
| `search` | string |  | Matches the content title |
| `language` | string |  | Language code, e.g. "es" |
| `status` | "missing" \| "auto" \| "reviewed" |  | With language: that language's status; without: any non-primary language |
| `page` | integer |  |  |
| `limit` | integer |  | Fields per page, default 50 |

### `translations_update`

**Edit a translation.** Set one language of one translatable field (from translations_list). With value, the text is replaced and marked reviewed (or status "auto"); without value only the status changes. Rich text fields are edited in the content tools, and primary-language page text in the page builder.

- Scopes: `content:write`
- Minimum role: editor (3)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `contentType` | "page" \| "post" \| "event" \| "navigation" \| "category" \| "tag" \| "event-type" | yes | page, post, event, navigation, category (post category), tag or event-type |
| `contentId` | integer | yes |  |
| `fieldPath` | string | yes | The field path from translations_list, e.g. "title" or "items.0.label" |
| `languageCode` | string | yes | Language code, e.g. "es" |
| `value` | string |  |  |
| `status` | "auto" \| "reviewed" |  | Default reviewed |

### `translations_mark_reviewed`

**Mark translations reviewed.** Mark machine translations as reviewed (up to 100 fields). Items in the same document are saved together; each failure is reported with its reason.

- Scopes: `content:write`
- Minimum role: editor (3)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `items` | object[] | yes |  |

### `translations_auto_translate`

**Machine-translate a field.** Machine-translate one field (from translations_list) into one language now, replacing that language's text (even a hand-written one). The result is marked "auto" (needs review). Uses translation memory; counts toward the monthly automatic-translation allowance.

- Scopes: `content:write`
- Minimum role: editor (3)
- Plan feature: `translationApi`
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `contentType` | "page" \| "post" \| "event" \| "navigation" \| "category" \| "tag" \| "event-type" | yes | page, post, event, navigation, category (post category), tag or event-type |
| `contentId` | integer | yes |  |
| `fieldPath` | string | yes | The field path from translations_list, e.g. "title" or "items.0.label" |
| `targetLanguage` | string | yes | Language code, e.g. "es" |

### `translations_translate_language`

**Translate the site into a language.** Queue machine translation of all published pages, posts, events and menus into one language (fields that are missing or out of date in that language). Runs in the background within the monthly allowance; check progress with translations_status.

- Scopes: `content:write`
- Minimum role: tenant-admin (4)
- Plan feature: `translationApi`
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `targetLanguage` | string | yes | Language code, e.g. "es" |

### `media_folders_list`

**List media folders.** The media library's folders (flat list with parentId; null = top level), in display order. Use folder ids with media_list, media_upload, media_update and media_move.

- Scopes: `tenant:read`
- Minimum role: author (2)
- Plan feature: none
- Read only

No input.

### `media_folders_create`

**Create a media folder.** Create a folder in the media library, optionally inside another folder.

- Scopes: `media:write`
- Minimum role: editor (3)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes |  |
| `parentId` | integer \| null |  |  |
| `description` | string \| null |  |  |

### `media_folders_update`

**Rename or move a media folder.** Rename a folder, move it under another folder (parentId, null = top level), or change its description or display order.

- Scopes: `media:write`
- Minimum role: editor (3)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `name` | string |  |  |
| `parentId` | integer \| null |  |  |
| `description` | string \| null |  |  |
| `sortOrder` | integer |  |  |

### `media_folders_delete`

**Delete a media folder.** Delete a folder. Its files and sub-folders are not deleted: they move to the top level. Without confirm: true this only shows what would move.

- Scopes: `media:write`, `media:delete`
- Minimum role: editor (3)
- Plan feature: none
- Destructive: yes (returns a preview unless `confirm: true`)

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `confirm` | boolean |  | Set to true to carry out this destructive action. Without it the tool only returns a preview of what would change. |

### `media_usage`

**Where a media file is used.** Pages, posts, events, newsletters, staff, documents and layouts that use a media file ("Used on" in the media library).

- Scopes: `tenant:read`
- Minimum role: author (2)
- Plan feature: none
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |

### `media_move`

**Move media files to a folder.** Move up to 200 media files into a folder (folderId null = top level). Ids not in this site are reported as not found.

- Scopes: `media:write`
- Minimum role: editor (3)
- Plan feature: none
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `ids` | integer[] | yes |  |
| `folderId` | integer \| null | yes |  |

### `form_submissions_get`

**Get a form submission.** One submission (not drafts), with the same fields as form_submissions_list: status, date, answers and attached file names.

- Scopes: `tenant:read`
- Minimum role: editor (3)
- Plan feature: `forms`
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |

### `forms_duplicate`

**Duplicate a form.** Copy a form as "<name> (copy)" with its layout, settings and a new, empty responses database. Submissions are not copied, and the copy is closed to submissions until you open it (forms_update acceptingSubmissions: true).

- Scopes: `forms:write`
- Minimum role: tenant-admin (4)
- Plan feature: `forms`
- Writes: yes

| Input | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |

### `docs_search`

**Search the documentation.** Search the Commons Kit help documentation by title or summary. Read a result with resources/read on its uri.

- Scopes: `tenant:read`
- Minimum role: scope only
- Plan feature: none
- Read only

| Input | Type | Required | Description |
|---|---|---|---|
| `query` | string | yes |  |
| `limit` | integer |  |  |
