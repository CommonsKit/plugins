# Troubleshooting

Tool failures come back as a tool result with `isError: true` and a JSON body `{ "error": "<code>", "message": "..." }`. The message is meant to be read; show it to the human when it needs their action.

| Code | Meaning | What to do |
|---|---|---|
| `insufficient_scope` | The token lacks a scope the tool lists (the message names it). Delete tools need the `:delete` scope as well as `:write`. Sending to residents (`newsletter_send`, `sms_broadcast_send`) needs `engage:send`, which the consent screen leaves unticked until the human ticks it. | Ask the human to reconnect the app and grant that scope. If consent does not offer it, their role is too low. |
| `forbidden` | The user's role is below the tool's floor, or the action is not allowed for this record (users above your level, your own account). From a publish tool with `overrideAccessibility: true` it means only a tenant admin can override the accessibility check (also when the check could not run). | Do not retry. Tell the human which role is needed (see `tools.md`), or ask a Tenant Admin. For an accessibility override, fix the listed issues instead. |
| `accessibility_blocked` | `pages_publish`, `templates_publish` or `layouts_publish` found critical accessibility issues (an image with no alt text, a button with no text); the message lists each one with its block id. Nothing was published. | Fix each listed issue (`pages_update` / `templates_update` / `layouts_update`) and publish again. Override with `overrideAccessibility: true` only when a tenant admin explicitly asks. See `page-building.md`. |
| `accessibility_check_failed` | The accessibility check could not run, so nothing was published (a failed check never publishes). | Retry once. If it repeats, tell the human; a tenant admin may publish anyway with `overrideAccessibility: true` (recorded). |
| `accessibility_override_not_recorded` | A tenant admin's accessibility override could not be written to the audit log, so nothing was published. | Retry once; if it repeats, stop and tell the human. |
| `plan_feature_unavailable` | The site's plan does not include the feature (news, events, documents, forms, databases, newsletters, sms). | Tell the human; upgrading is done in the admin billing page. |
| `trial_restricted` | The site is on a free trial without a card. Custom domains, the email sending domain, bulk email and SMS to subscribers (newsletters, broadcasts, alert email/SMS), search indexing and online payments wait until it chooses any plan. | Tell the human to choose a plan in Billing > Plans (/billing/plans); the lock lifts at once. Do not retry or work around it. Sends to the site's own staff accounts still work (a test goes to the sender); a test to any other address is refused. |
| `quota_exceeded` | The plan's limit is reached: pages (one on the Page plan, 25 on Site), forms (one on Page, 5 on Site), storage or seats. The message says what is included and what to add. | Tell the human; they upgrade or add a package in the admin under Billing > Plans. Do not delete content to make room unless they ask. |
| `feature_disabled` | The feature is in the plan but switched off for the site. | A Tenant Admin can turn it on in the admin settings. |
| `subscription_inactive` | The subscription is past due, cancelled or paused. | Tell the human; billing must be fixed in the admin. |
| `not_found` | No such record on this site (wrong id, deleted, or it belongs to another tenant). Foreign and missing ids look the same on purpose. | List again (`*_list`) and use an id from the result. |
| `invalid_input` | The input failed schema checks; the message lists `path: problem`. | Fix the named fields; check `tools.md` for types and enums. |
| `validation_error` | Content failed deeper checks: page blocks (unknown type, bad props, nesting, unknown slot, foreign media), template `fieldValues`, form fields. | Read every listed problem; call `blocks_schema` / `templates_get` / `forms_get` and resend. See `page-building.md`. |
| `conflict` | A slug is already taken, or the record still has dependants (a page with child pages, a department with staff or sub-departments). | Pick another slug, or move the dependants first (the message says which). |
| `invalid_state` | The record is in the wrong state (newsletter already sent, newsletter with no target groups). | Fix the precondition first (the message says which). |
| `last_tenant_admin` | The change would leave the site with no active Tenant Admin. | Promote someone else first. |
| `fetch_failed`, `too_large` | `media_upload` could not download the URL (not public https, private address, HTTP error, timeout, too many redirects), or the file is over the limit (25 MB by URL, 10 MB base64). A disallowed type (SVG, HTML, scripts) is `invalid_input`. | Ask for a different public URL, a smaller file, or an allowed format (JPEG, PNG, GIF, WebP, AVIF, PDF, Word, Excel, MP3, MP4). |
| `rejected` | A server-side rule refused the change (a quota such as storage or seats, a review rule, or a domain service refusal); the message says why. | Tell the human; most need an admin or plan change. |
| `rate_limited` | More than 120 calls per minute on this connection. | Wait the number of seconds in the message, then continue more slowly. |
| `unknown_tool` | No such tool (or a typo). | Check `tools/list`; tools you lack scopes for are hidden. |
| `internal_error` | Unexpected failure on the server. | Retry once. If it repeats, stop and suggest doing it in the admin dashboard. |

## Previews instead of results

Destructive tools called without `confirm: true` return `{ "preview": true, "message": "Nothing was changed...", ... }`. This is not an error. Show the human what the preview says will happen, and call again with `confirm: true` only after they agree.

## Connection problems

- **401 with `WWW-Authenticate`**: the access token expired or was revoked. The client should refresh or redo the OAuth flow.
- **Consent page says MCP is off**: a Tenant Admin must enable it in Settings → Connected apps.
- **Consent refused for a platform account**: super admins without a tenant, and impersonation sessions, cannot connect.
- **Everything stopped working at once**: MCP was turned off for the site, the grant was revoked in Connected apps, the user was deactivated, or the site was suspended.
