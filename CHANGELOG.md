# CMS Builder Changelog

View this file online: https://github.com/interactivetools-com/cms-builder/blob/main/CHANGELOG.md

## 4.0.0 - 2026-11-30 (Security Updates)

4.0.0 is a security release. We reviewed all of the CMS code by hand and with the latest AI models from OpenAI and Anthropic, the same kind of tools an attacker can now run against any software. That led to 104 security changes to the 3.84 code: fixes for issues someone could use, and hardening, where we found no way to use the code but it now follows a stricter rule. Much of the code was rewritten along the way: more than 1,000 hours of development and testing since 3.84, with contributions from every member of our team. Automated tests now run on every change, against the oldest and newest versions of PHP, MySQL and MariaDB we support, and against every major version in between for a release.

**Requirements:** PHP 8.1+ and MySQL 5.7.32+ (or MariaDB 10.2+).

Before upgrading, read the v4.0.0 section of [UPGRADING.md](UPGRADING.md): it lists what to check on your site and how to find it.

### Highlights

- **Security: we recommend every site upgrade.** See Security below
- **WYSIWYG fields: HTML that could be unsafe is flagged and can't be saved** - the modify page shows the reasons and has a button that removes the flagged HTML. Forms, `data-*` attributes and inline `<svg>` are flagged too
  - After upgrading, under `Admin → Advanced Settings → Security Settings → Content Filtering`: add any sites your iframes load from besides YouTube, Vimeo and Google Maps to Allowed embeds, then run "check existing" to list the records affected. Turn off "Prevent saving" if editors need to keep saving them. See [UPGRADING.md](UPGRADING.md)
- **SVG uploads: files that could run scripts or load anything from outside the file are refused** - the error lists the reasons, and "check existing" under Security Settings lists the SVG files already uploaded. While the check is on, `.svgz` files are refused, and so is every SVG on a server without PHP's `xmlreader` extension
- **Languages: the admin can be shown in German and Japanese** - pick one under `Admin → General Settings → Program Language`. French, Spanish, Portuguese and Hebrew went from 5-20% translated to 98% or more
- **Scheduled Tasks: schedules work the same as Linux cron** - `*/15`, a range inside a list (`1-5,10`) and 7 for Sunday now work; before, a task with `*/15` or `1-5,10` never ran. A schedule that sets both a day of the month and a day of the week runs on either day

### Security

Most of the security issues fixed in 4.0.0 needed a CMS login, or a logged-in user to open a link. On a default install, the most serious kinds (SQL injection and code execution) needed an editor or admin account, or an editor or admin to open a link sent to them. Below are the changes you'll see or may need to act on.

- **Trusted Hosts: the CMS only accepts the domain names you've set** - the Program URL's domain and those under `Admin → General Settings → Trusted Hosts`. On any other domain, the links and emails the CMS builds use the Program URL's domain, and the admin login and Forgot Password are refused. Most web hosts already turn such requests away, and this covers the servers that don't. Sites on one domain don't need to do anything
  - Sites on more than one domain: add each one under Trusted Hosts. See [UPGRADING.md](UPGRADING.md)
  - A site copied to a new domain: add the new domain to `trustedHosts` in the settings file, or install again. See [UPGRADING.md](UPGRADING.md)
  - The first admin page after the upgrade adds the Program URL's domain to Trusted Hosts. When a logged-in admin opens the admin from a new address, the Program URL updates and that domain is added too. A notice and the Audit Log show each change
- **Admin: a link into the admin from outside the CMS asks before it opens** - a link from an email, a bookmark or a website (your own included) shows a page first, and "I trust this link" opens it. So a link someone sends you can't open admin pages as you without your click. Links to a section or an Admin menu page, and the password reset link, open directly. This replaces the "External link disabled" alert
  - The upgrade turns Check Referer on, including on sites that had it off. See [UPGRADING.md](UPGRADING.md)
- **Plugins: a link that runs a plugin action asks first** - in the admin or on a website page, it shows a "Run this plugin action?" page, and Continue runs it. So a link someone sends you can't run a plugin action as you without your click. The links on `CMS Setup → Plugins` run as before
  - A plugin's own links, forms and ajax calls to its actions may need a change. See [UPGRADING.md](UPGRADING.md)
- **Website pages: a search in the page address skips password fields and fields hidden with Show For** - a filter on one of those fields, in the address or a search form (`?status=active`), is ignored. Before, a visitor could search those fields, and work out a hidden value from which records the search returned
  - A page that relied on such a filter now lists every record. Move the filter into the page's viewer code. See [UPGRADING.md](UPGRADING.md)
- **Website pages: password fields are left out of records** - a site with its own login page may need a change; see For Programmers
- **Website pages: a page with a known unsafe SQL pattern is stopped** - the check runs when custom code calls `saveUpload()` or `mysql_get_query()`. A page that matches shows "This page needs to be updated by the website owner before it can be used." and the Developer Log names the file
  - Sites with their own upload forms: test an upload after the upgrade. See [UPGRADING.md](UPGRADING.md)
- **A section's view page shows text fields exactly as typed** - HTML in a text field shows as text and doesn't run. Before, a user who could edit a record could add script that ran for anyone who viewed it
- **`CMS Setup → Code Generator`: new viewer code shows list values, list labels and category names as text**
  - Pages built from code generated by an earlier version: generate the code again, or edit it by hand as [UPGRADING.md](UPGRADING.md) shows
- **`CMS Setup → Code Generator`: new RSS feed code encodes each record's title and description**
  - Feeds generated by an earlier version: generate the feed code again. See [UPGRADING.md](UPGRADING.md)
- **`Admin → Backup & Restore`: a caution shows for backups saved in the web root** - anyone who knows a backup's address can download it, so download and delete the ones the caution names. New website backups end in 12 random characters
- **Sessions: on some servers, everyone logs in once more after the upgrade**

### Added

- **New sections number their records in an `id` field instead of `num`** - edit links end in `&id=5`. Existing sections keep `num`, and viewers, categories and the bundled plugins work with both
- **`Admin → Advanced Settings → Audit Log`: saving General Settings, Security Settings, Branding or Advanced Settings is logged**, with each old and new value. Passwords and keys show as `***REDACTED***`
- **`Admin → Advanced Settings → Security Settings`: Restrict Admin IP Access** sets which IP addresses admins can log in from, separate from Restrict IP Access. Both lists take one IP address or CIDR range per line (IPv4 or IPv6), and `#` starts a comment. The upgrade moves your current list to one IP per line
- **`Admin → General Settings → Server Info`: a "Last Patched" line** shows when the server's operating system updates were last installed, so you can see whether your web host is keeping the server up to date. Security updates come out at least once a month, so a well-kept server shows a month or less. The line is red at 90 days or more, or when updates are installed but the server needs a restart. Red isn't always a problem, but it's worth asking your web host

### Changed

- **`CMS Setup → Database Editor`: erasing an upload field deletes its files** - erasing a whole section still leaves them, so erase its upload fields first
- **`CMS Setup → Database Editor`: indexes you added in MySQL yourself are shown and kept** - before, changing a field removed every index on its column
- **`Admin → Backup & Restore`: website backups are up to 2x faster** - files that are already compressed (images, video, archives) aren't compressed again
- **`CMS Setup → Plugins`: opening the Plugins menu turns off a plugin that needs a newer CMS version**, with a message that names the plugin and the version it needs
- **Table names must be lowercase** - a table with uppercase letters in its name stops with a "must be lowercase" error. Only custom code or a plugin can have made one
  - Rename the table and its schema file. See [UPGRADING.md](UPGRADING.md)

### Removed

- **SEO URLs: links with name-value pairs in the path no longer filter** - `list.php/category-News/page-2/`, the link style the `useSeoUrls` viewer option made, now shows page 1 with every record. Record links such as `detail.php/title-123/` still work
  - Change those links to the query string form: `list.php?category=News&page=2`. See [UPGRADING.md](UPGRADING.md)
- **The old, undocumented `dateCalendar` field type is removed** - a section with a field of this type stops with an error. See [UPGRADING.md](UPGRADING.md)

### Fixed

- **A section's pages**
  - **Edit page: a multi-select pulldown filtered by another field shows the new options when that field changes** - before, it showed an error or kept the old options
  - **Edit page: "Select from media library" keeps to the field's maximum uploads** - before, a field set to one upload could end up with several
  - **Category section's edit page: saving no longer moves an author's category to the top level** - it happened for users with Author access when another user created the category's parent
  - **List page: a multi-select search field no longer shows an error after a search** - before, the error came back on every later visit
  - **Uploads: uploading many files at once no longer fails with "Unable to remove file"**
- **Admin menus**
  - **`CMS Setup → Database Editor`: Cancel on a confirmation dialog stops the action** - erasing a section, and other links that ask first, could run after clicking Cancel
  - **`Admin → Email Settings`: SSL and TLS use the right port when the port is left blank** - before, email failed or timed out
  - **`Admin → General Settings`: "convert existing images" to WebP keeps files that share a name** - before, `banner.jpg` and `banner.png` both became `banner.webp` and one of the originals was deleted
  - **`Admin → Backup & Restore`: a website backup that didn't finish no longer counts as your latest backup** - it has `-incomplete` in its name, and the website Restore button stays off until a finished backup is newer than your last change
  - **Sessions: "Remove empty & expired" no longer logs everyone off** when MySQL's time zone is behind UTC
- **`Admin → Scheduled Tasks`**
  - **A task that throws an exception no longer stops the tasks after it** - the Scheduled Tasks Log shows "Returned errors"
  - **A task that stops cron.php no longer keeps the tasks after it from running** - after a fatal error or `exit`, the next run starts with the task after it
  - **A run the host stopped is marked "Stopped before finishing" and emailed** - the log row no longer stays at "Running..."
  - **A task scheduled for a set minute no longer runs twice**
  - **A memory or time limit one task sets no longer applies to the tasks after it.** See [UPGRADING.md](UPGRADING.md)
- **Web hosts with less common settings**
  - **`CMS Setup → Database Editor`: a second save no longer undoes the first** on hosts that set `opcache.restrict_api`
  - **General Settings, Backup & Restore and Server Info: no fatal error on hosts that turn off `disk_free_space()`, `disk_total_space()` or `phpinfo()`**
  - **Admin: a Content-Security-Policy in the website's root `.htaccess` no longer applies in the admin**, where it broke the install page and tabs
  - **API: `/api/` addresses such as `/api/mcp` work on servers that run PHP as CGI or FastCGI** - they returned 404
- Misc code and other minor improvements

### For Programmers

- **`getRecords()` no longer returns password fields, or fields named `password`** - code that reads one, such as a site's own login page, has to pass `'includePasswordFields' => true`. See [UPGRADING.md](UPGRADING.md)
- **`request()` takes no second argument and never returns an array** - a field sent as an array (`name[]`) stops the page with a 400 status. Use `requestArray()` for those fields. See [UPGRADING.md](UPGRADING.md)
- **The `useSeoUrls` viewer option is removed** - a viewer that passes it stops with "Unknown option", so delete that line. See [UPGRADING.md](UPGRADING.md)
- **`whereRecordNumberInUrl()` returns `` `_rowid` = '123' `` where it returned `num = '123'`** - `_rowid` is MySQL's name for a table's primary key (`num` or `id`). Code that passes it to `getRecords()` needs no changes. A hand-written JOIN may need the table name in front of `_rowid`. See [UPGRADING.md](UPGRADING.md)
- **`mysql_insert()` and `mysql_update()` send values as quoted strings again** - this fixes the wrong ENUM values and "cannot be null" errors that started in 3.83
- **`alert()`, `notice()`, `success()` and `warning()` no longer accept JavaScript.** See [UPGRADING.md](UPGRADING.md)
- **A failed form token, POST or referer check returns an HTTP error status** - 400, 403, 405 or 413 instead of 200. Only a failed form token (403) is logged, so bots no longer fill the error log
- **Settings file: new `mysql.tableCollation` setting** - default `utf8mb4_unicode_ci`, used for tables the CMS creates or converts to utf8mb4. A restore now makes every table utf8mb4 with it, so backups with older utf8 tables and a `utf8_bin` column now restore. Existing tables aren't converted, and no admin page sets it
- **Plugins can have their own translations again: new `addTranslations()` function.** A plugin with a `languages` folder calls `addTranslations(__DIR__ . '/languages')`. With `override: true` its wording replaces the CMS's, so a site can keep its own translations in a plugin that an upgrade doesn't replace. See `lib/languages/how_to_add_languages.txt`
- **Sessions: the CMS no longer changes PHP's `session.serialize_handler` setting**, following PHP's guidance for CVE-2026-115560, a security issue in PHP itself
- **Libraries: ZenDB 1.2.1, SmartArray 3.0.0 and SmartString 3.0.0** - code that calls `DB::` or uses SmartArray and SmartString values may need changes. Code Generator viewer code doesn't use them. See [UPGRADING.md](UPGRADING.md)

---

Older versions: [CHANGELOG-3.x.md](https://github.com/interactivetools-com/cms-builder/blob/main/docs/archive/CHANGELOG-3.x.md)
