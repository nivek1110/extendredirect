# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.3.1] - 2026-12-01

### Fixed
- `request` mode: the frontend sub-request of a check started while `$GLOBALS['TYPO3_REQUEST']` still held the backend
  request of the editor, so core code that looks at the global request (for example the storage permissions listener,
  which then calls `getBackendUser()`) took the backend path and failed with a `TypeError`, as the backend user is not
  available in the sub-request. That counted as a server error and could disable a healthy redirect. The global request
  is now removed for the duration of the sub-request, as in a normal frontend request, and restored afterwards. TYPO3
  13.4 was not affected, as it sets the global request early in the frontend.

## [1.3.0] - 2026-10-28

### Added
- CSV import: the option "Overwrite existing redirects". A row whose source host and source path match an existing
  redirect exactly now updates it instead of being skipped (looser matches, such as a wildcard row against a host row, are
  still skipped). Only changed values are written, identical rows are reported as unchanged, an empty cell of an optional
  column in the file switches that option off, and optional columns missing from the file stay as they are. Together
  with the export this makes "export, edit in a spreadsheet, import again" work; an unchanged export imports as a no-op.
- CSV import: the option "Preview only (change nothing)": shows row by row what the import would import, update (old and
  new value), leave unchanged or skip (with the reason), and the totals, without saving anything.
- `RedirectCsvImportService::importFromCsvFile()` takes the two options (`$overwrite`, `$dryRun`) and returns the
  additional keys `updated`, `unchanged`, `dryRun`, `rows` and `rowsTruncated`; the existing keys are unchanged.

### Fixed
- `request` mode: a redirect whose target is on another host (for example `https://example.org/page`) was disabled with
  "The page was not found!", because the in-process check requested the foreign URL as if it were one of our sites. Such
  targets are now left alone, as in `database` mode.
- TYPO3 14: a backend page rendered after a `request` mode check that really ran a frontend sub-request (the result of
  a CSV import that creates or changes redirects, for example) lost all its stylesheets, because the sub-request reset
  the shared page renderer. Its state is now restored after each check. TYPO3 13.4 was not affected.

### Changed
- Documentation: the `request` check mode was described as "over HTTP" and as needing a "reachable" site. It runs in the
  same PHP process and uses no network, so Basic Auth, IP restrictions, a firewall or a CDN in front of the site do not
  affect it (also not for the Scheduler, which runs the same code; checked with a Basic Auth in front of the site); the docs and the extension setting now say so, and that redirects defined in the web server configuration
  are not seen. The webhook documentation explains Basic Auth credentials in the URL (sent as `Authorization` header,
  masked in error messages) and how to keep them out of `settings.php`.

## [1.2.2] - 2026-10-27

### Added
- A redirect that points to itself (same path on the same host, ignoring a trailing slash; also a page link whose URL is
  the redirected path) is a loop and is disabled with the reason "The redirect points to itself", in both check modes and
  without a request. Regex redirects are not affected.
- Warning for a redirect that hides a published page: its source is the URL of a visible page, so visitors are redirected
  before they can see it (the core redirects before it resolves the page; the page stays in the tree but cannot be reached
  by its address). It is only a warning, because that can be on purpose: the editor gets a notice when saving the
  redirect, and `extendredirect:checkredirects` lists it as "Warning" (`runBulkCheck()` returns it under `warnings`).
  Nothing is disabled. Hidden, deleted and disabled pages and redirects, regex redirects and other sites or languages are
  not reported.

### Fixed
- Redirects to files were disabled by mistake: a target like `/fileadmin/docs/report.pdf` is no page, and the in-process
  frontend request of the `request` mode cannot serve static files, so the check ended with "page not found" although
  the file was there (the `database` mode had the same problem). A file target is now judged by the file: a static
  file below the public path, or a file link (`t3://file?uid=5`) whose file exists in its storage. A missing file below
  `/fileadmin` (or another local storage) is broken. Redirects an earlier version disabled for this reason are enabled
  again by the next check.

### Upgrade notes
- No database or configuration changes.
- Redirects to files that an earlier version disabled by mistake are enabled again by the next check (bulk run, command
  or Scheduler task).
- Redirects that point to themselves are now disabled as a loop, so a few redirects may show up in the disable log after
  the next check. Redirects that hide a page are only reported as a warning in the command output and when saving.
- `HealthCheckService::runBulkCheck()` returns an additional key `warnings`; the existing keys are unchanged.

## [1.2.1] - 2026-10-26

### Fixed
- Languages with a fallback chain: a page counts as available in a language if it is translated into it or one of the
  languages of its fallback chain (`fallbacks`) has it - the default language always does. This follows TYPO3, which
  applies the chain to pages in every `fallbackType` (`strict`, `free`, `fallback`); the type only decides about content
  elements. Before, only `fallbackType: fallback` was honoured, so a page link with `&_language=` into a language with a
  chain in another type was reported broken. An unknown type falls back to the default language.

### Upgrade notes
- No functional change beyond the fix above, and no database or configuration changes.

## [1.2.0] - 2026-10-26

### Added
- Redirects module: a "Last checked" column and a "Last check" filter (never checked, not checked for 1, 7 or 30
  days), so you can see whether the Scheduler actually runs.
- Redirects module: an "Export redirects" button downloads all redirects as CSV in the import format, so an export
  can be edited and imported again. The CSV import accepts the optional columns `is_regexp` and `disabled` too.
- PSR-14 event `Nivek1110\Extendredirect\Event\RedirectDisabledEvent`, dispatched for every redirect the health check
  or the page delete/hide guard disables, so your own code can react to it.
- Optional webhook for disabled redirects: the extension settings `notifyWebhookUrl` and `notifyWebhookFormat`
  (`text` for Slack/Mattermost/Rocket.Chat, or structured `json`) post the same notification as the mail, with
  the same digest/single rhythm. It is switched by `notifyOnDisable`; failures are logged and never fatal.

### Fixed
- `request` check mode, multi-site and languages: after a followed redirect ends in a page, the target is rewritten to
  the page link of the site and language that was actually requested. Before, the first page with that slug was taken -
  on several sites with the same slug that could be the page of another site, or a translation instead of the default
  language page.
- Regex redirects in `request` mode: a target with a language prefix is resolved in that language, a hidden page is
  broken, and a target on another host is left alone instead of being reported broken. A target with a capture group
  still counts as healthy (it cannot be verified).
- Page delete/hide protection: deleting or hiding a page now also covers redirects to its subpages and to the translations
  of both; DataHandler fires the delete hook for the page only.
- A faulty listener of `RedirectDisabledEvent` is logged and no longer breaks the save, the check or the page deletion.
- Page delete/hide protection: a path target now only counts as pointing at the page if it is the page's URL - the
  slug behind the base path of the page's language, on a host of that site or language. Before, any target that merely
  ended with the slug was disabled: the same path on another site, a default language redirect when only its
  translation was hidden, and (for the root page `/`) nearly every redirect with a trailing slash. A page link with
  parameters (`t3://page?uid=5&_language=1`) is recognised too, pages for all languages (`-1`) match in every
  language, and hiding a default language page also covers redirects to its translations. Redirects to the root page
  are found by page link and by their exact URL (`/`, `https://example.com/`, `/de/`).
- Languages in both check modes: a page link into a disabled language is broken, a missing translation is broken
  unless the language falls back (`fallbackType: fallback`) to the default language or to another language that has the
  page, and a page for all languages (`-1`) is available in every language.
- `database` check mode, languages: a target with a language prefix (`/de/products`) or a source host that is a language
  domain is now resolved in that language, to the translated page; `&_language=` / `&L=` on a page link is checked for
  an available translation. Before, the language prefix made such targets look broken.
- Language domains: a language with a domain of its own (for example `de.example.com`) is now a known host. Before,
  only site bases were: a redirect with such a source host was disabled as "unknown source host", and the CSV import
  rejected it. The check requests the redirect on that domain, a `*` redirect is checked on every domain including the
  language domains, and in `database` mode the site that owns the domain is used.
- `request` check mode, multi-site: a disabled redirect with a page link as target is now requested on the site (and in
  the language) of that page, built by the site router, instead of on every site of a wildcard source host. An absolute
  URL of a known site is requested there only.
- `request` check mode: a disabled redirect whose page link carries `&_language=1` (or the legacy `&L=1`) is requested
  in that language, and counts as broken if the page has no such translation. (A plain `&language=1` is not a
  language parameter in TYPO3; it only becomes a query string.)
- `request` check mode: an exception from the frontend (for example a site without TypoScript, "No page configured
  for type=0") no longer aborts the whole bulk run; it counts as a server error of that one redirect.
- `request` check mode: a disabled (auto-disabled) redirect could never heal. The core ignores disabled redirects, so
  its source URL always answered 404 and the check stayed "broken" even after the target was fixed. Disabled
  redirects are now checked via their target (page link, same-site path); a target on another host is left alone, as
  in `database` mode.
- Re-enabling or disabling a redirect through a check (bulk run) now rebuilds the core's redirect
  index. Before, the state was only written to the database: a healed redirect did not redirect on the live site
  until the cache was flushed, and the next check, which requests the source URL, disabled it again.

### Changed
- The mail transport and the webhook call run after the response (PHP-FPM: `fastcgi_finish_request()`), so a slow SMTP
  server or webhook endpoint no longer keeps an editor waiting when a save or a page change disables a redirect. In the
  CLI (command, Scheduler) they are sent at once, and without PHP-FPM nothing changes.
- `DisableNotificationService` gets the PSR-14 event dispatcher as a fourth constructor argument (only relevant
  if you instantiate it yourself).

### Upgrade notes
- The new extension settings `notifyWebhookUrl` and `notifyWebhookFormat` are optional; nothing
  changes until you set a webhook URL. Flush the caches (the new event class is excluded from dependency injection).

## [1.1.2] - 2026-10-26

### Changed
- New extension icon: a shield with a redirect arrow that turns from a dashed (broken) into a solid path, plus a
  green health-check mark, replaces the generic grey placeholder. It is used in the Extension Manager and as the
  icon of the disable log table.

### Upgrade notes
- No functional, database or configuration changes.

## [1.1.1] - 2026-10-26

### Changed
- `extendredirect:checkredirects` reports a redirect that an earlier check already disabled and that is still
  broken as "Still broken" instead of "Disabled", and the summary states how many redirects were newly disabled
  (or would be, with `--dry-run`).

### Upgrade notes
- No database changes and no new settings; only the output of the command changes.

## [1.1.0] - 2026-10-26

### Added
- Optional email notification when a redirect is disabled (health check and page delete/hide protection):
  `notifyOnDisable` (off by default), `notifyRecipients`, `notifyMode` (`digest` = one summary mail per run,
  `single` = one mail per redirect) and `notifyLanguage` (`en`/`de`). No mail on `--dry-run`; a failing mail
  transport is logged and never breaks the save or check.

### Upgrade notes
- No database changes. The new options are in the extension configuration (category *notifications*);
  the notification stays off until `notifyOnDisable` is enabled.

## [1.0.0] - 2026-10-23

First release. Makes TYPO3's Redirects module self-maintaining.

### Features
- **Health check** of every redirect target, either by following it through a frontend request (`request` mode,
  default) or purely against the `pages`/`sys_redirect` tables (`database` mode). Broken redirects are disabled.
- **Self-healing targets**: page targets are rewritten to `t3://page?uid=…`, redirect chains (up to 10 hops) are
  flattened to the final page.
- **Re-check on every edit**: changing a redirect's target re-enables and re-checks it.
- **Page delete/hide protection**: redirects pointing to a deleted or hidden page are disabled with a logged reason.
- **Broken-redirect filter** in the Redirects module.
- **Disable log** with reason, source, target and timestamp.
- **CSV import** with validation (unknown source hosts, duplicate source paths per host).
- **Commands**, both usable from the Scheduler:
  - `extendredirect:checkredirects` with `--dry-run`, `--delay=<ms>`, `--max-runtime=<s>` and `--limit=<n>`.
    Never-checked and least recently checked redirects come first; redirects you disabled by hand are never
    re-enabled.
  - `extendredirect:cleanuplog --days=<n>` deletes disable log entries older than n days (default 30).

### Requirements
- PHP 8.3 or newer
- TYPO3 13.4 LTS or 14.3 LTS

### Installation
Install the extension, then run *Admin Tools → Maintenance → Analyze Database Structure* to create the new
columns and the log table. See the README for configuration (`checkMode`) and usage.
