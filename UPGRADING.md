# Upgrading CMS Builder

View this file online: https://github.com/interactivetools-com/cms-builder/blob/main/UPGRADING.md

Contents:

- [The Easy Way to Upgrade](#the-easy-way-to-upgrade) - upgrade, then fix
  anything that shows up
- [The Careful Way to Upgrade](#the-careful-way-to-upgrade) - check first,
  for sites where even a brief error is too costly
- [The AI-Assisted Way to Upgrade](#the-ai-assisted-way-to-upgrade) - an AI
  coding agent checks your code and makes the changes you approve
- [Library Upgrades](#library-upgrades) - ZenDB, SmartArray and SmartString
- [Version-Specific Changes](#version-specific-changes)
  - [v4.0.0](#v400)
  - v3.59 to v3.83 -
    [UPGRADING-3.x.md](https://github.com/interactivetools-com/cms-builder/blob/main/docs/archive/UPGRADING-3.x.md)

Full release history: [CHANGELOG.md](CHANGELOG.md).

---

## The Easy Way to Upgrade

Most sites upgrade with no errors. Use these steps if you'd rather fix a
problem after the upgrade, in the rare case one shows up:

1. **Skim the notes** - read the bold line of each note under
   [Version-Specific Changes](#version-specific-changes). A few changes
   have to be made before you upload, and a few show no error afterward.
2. **Back up** - create a Website Backup under `Admin → Backup & Restore`. On
   versions before 3.69, back up the database and the website files
   yourself manually.
3. **Upload** - upload the new version's files over your old files. If you
   moved your data folder (with `data_folder.php`), also upload the files in
   the zip's `/cmsb/data/` folder into that folder.
4. **Log in to the CMS** - right after the upload. The first admin page
   you open runs the upgrade, and website logins don't work until it has.
5. **Test** - click around the CMS and the website, or run a link checker
   on the website.
6. **Check for errors** - fix any errors listed in `Admin → Developer Log`,
   and check it again the next day.

---

## The Careful Way to Upgrade

Use these steps if even a brief error is too costly. If the site can't have
any downtime, upgrade and test a copy on a staging server first. If the copy
refuses the admin login, see
[Trusted hosts](#for-server-admins-and-site-owners-trusted-hosts).

`/cmsb/` in these steps is your CMS folder, whatever it's named.

1. **Check requirements** - at the top of the new version's entry in
   [CHANGELOG.md](CHANGELOG.md).
2. **Read the notes** - [Library Upgrades](#library-upgrades), then every
   version section newer than yours. Some changes have to be made before
   you upload.
3. **Back up the database** -
   `Admin → Backup & Restore → Database Backup → Backup` (saved in
   `/cmsb/data/backups/`), or phpMyAdmin for a very large database or an
   older CMS version.
4. **Back up your files** - download `/cmsb/` and your uploads folder.
5. **Upload the new version** - everything under `/cmsb/` in the zip, over
   your old files. Your settings and your own sections aren't changed. If
   you moved your data folder (with `data_folder.php`), also upload the
   files in the zip's `/cmsb/data/` folder into that folder.
6. **Log in to the CMS** - right after the upload. The first admin page
   you open runs the upgrade, and website logins don't work until it has.
   The page reloads while the upgrade runs.
7. **Test** - click around the CMS and the website, or run a link checker.
   Fix any errors in `Admin → Developer Log`, and check it again the next
   day.

### "Internal Server Error" After Upgrading

Most servers support the optional config files in `/cmsb/`, but some don't.
If you see this error, try these in order until it stops:

1. Rename `/cmsb/php.ini` to `php.ini.disabled`
2. Rename `/cmsb/.htaccess` to `.htaccess.disabled`
3. Rename `/cmsb/.user.ini` to `.user.ini.disabled`
4. Contact support

---

## The AI-Assisted Way to Upgrade

**Using an AI coding agent?** It can check your code against these notes,
report what needs a change, and make the changes you approve:

1. **Back up** - step 2 of [The Easy Way](#the-easy-way-to-upgrade), before
   the agent changes anything.
2. **Run the check** - open your agent in your web root, the folder that
   holds `/cmsb/`, and give it the prompt below. It asks which version
   you're upgrading from, then writes a report.
3. **Make the before-upload changes** - the first part of the report. Tell
   the agent which ones to make, and ask it about anything you're not sure
   of.
4. **Upload and log in** - steps 3 and 4 of
   [The Easy Way](#the-easy-way-to-upgrade).
5. **Make the rest of the changes** - the same way as step 3.
6. **Test** - click around the CMS and the website, and check
   `Admin → Developer Log`.

```text
We're upgrading this site's CMS. Before anything else, ask me which
version we're upgrading from, and tell me where to find it: beside
Program Name on Admin → General Settings, if the new files aren't
uploaded yet. Don't look it up in the code, which may already be the new
version.

Then download https://raw.githubusercontent.com/interactivetools-com/cms-builder/main/UPGRADING.md
with curl and check this site against every note that applies to that
version, including the upgrade notes it links to. Don't open the settings
or .env files, which hold passwords.

Report in this order: changes to make before the upload, changes to make
after it (with the file, line and note for each), lines you're not sure
about, what I have to check myself, and one line per search for matches
that need none. Then ask me which changes to make, and don't change any
files until I say.
```

---

## Library Upgrades

If your custom PHP code runs `DB::` queries (ZenDB), or uses the SmartArray
and SmartString objects they return, check the upgrade notes of all three
libraries. Each section there says which CMS versions it's for:

- **ZenDB** -
  [Upgrade Notes](https://github.com/interactivetools-com/ZenDB/blob/main/UPGRADING.md),
  [Changelog](https://github.com/interactivetools-com/ZenDB/blob/main/CHANGELOG.md)
- **SmartArray** -
  [Upgrade Notes](https://github.com/interactivetools-com/SmartArray/blob/main/UPGRADING.md),
  [Changelog](https://github.com/interactivetools-com/SmartArray/blob/main/CHANGELOG.md)
- **SmartString** -
  [Upgrade Notes](https://github.com/interactivetools-com/SmartString/blob/main/UPGRADING.md),
  [Changelog](https://github.com/interactivetools-com/SmartString/blob/main/CHANGELOG.md)

---

## Version-Specific Changes

Read every section newer than the version you're upgrading from.

### v4.0.0

*Follow this section when upgrading from a CMS version before 4.0.0.*

4.0.0 has important security fixes. We recommend every site upgrade as
soon as possible.

The notes are grouped by who they're for: server admins, site owners, then
programmers.

**Search commands.** Many notes have a `grep` command that finds the code
or setting the note is about, for you or an AI coding agent to run.

- Run them from your web root, the folder that holds `/cmsb/`. If your CMS
  folder has another name, or your data folder was moved, use that path in
  place of `cmsb/` or `cmsb/data/`.
- The PHP searches skip `vendor` and every folder named `lib`. If your own
  code is in a folder named `lib`, search that folder too: put its path in
  place of the `.` at the end and remove `--exclude-dir=lib`.
- If your web root has another app, such as phpMyAdmin or WordPress, add
  `--exclude-dir=` with its folder name to the PHP searches.
- A match is a line to check, not always a line to change. The note above
  each search says which code needs a change.
- A match in a file from the CMS zip needs no change. The upgrade
  replaces it. In `/cmsb/plugins/`, only `developerConsole`, `offlineMode`
  and the `_example_*.php` files are from the zip, so check the matches in
  every other plugin.

#### For server admins

> - **MySQL 5.7.32 or later is required** (released October 2020), or
>   MariaDB 10.2 or later, with PHP 8.1 or later. An older MySQL can't
>   connect, and every page shows "This program requires MySQL v5.7.32+
>   or compatible."
>
> - **Table prefixes can't have a dot.** If you changed your table prefix
>   and it has a `.`, rename the tables and change the prefix before you
>   upgrade.

#### For server admins and site owners: Trusted hosts

> The CMS now only accepts the domain names you've set: the one in the
> Program URL, and those under `Admin → General Settings → Trusted Hosts`.
> For any other domain, it uses the Program URL's domain instead. Most
> sites don't need to do anything.
>
> - **Sites on more than one domain:** add every domain to Trusted Hosts.
>   Until you do, links on the other domains use the Program URL's domain
>   instead, and the admin login and Forgot Password are refused there,
>   with a message that names the domain to add.
> - **A site copied to a new domain:** install the CMS again there, by
>   deleting `data/isInstalled.php` and opening the admin. If you keep
>   the old settings file, the admin login is refused until the new
>   domain is in `trustedHosts` in that file. The login page says what
>   to add.
> - **Custom code** that needs the hostname the browser sent: use
>   `$_SERVER['ORIG_HTTP_HOST'] ?? $_SERVER['HTTP_HOST']`, and treat it as
>   untrusted input. Code that uses `HTTP_HOST` to build a link to this
>   site needs no change.
>
>   ```bash
>   grep -rn --include='*.php' --exclude-dir=vendor --exclude-dir=lib --exclude=cron.php 'HTTP_HOST' .
>   ```

#### For site owners

> - **HTML content check:** a record whose WYSIWYG content has unknown or
>   potentially unsafe HTML shows a notice with the reasons and can't be
>   saved until the HTML is removed. The modify page has a button for that.
>   - Flagged: scripts, on* event handlers, javascript: links, object and
>     embed tags, forms (a pasted PayPal button, for example), `data-*`
>     attributes, inline `<svg>`, tags that aren't standard HTML, and
>     iframes from sites not listed under Allowed embeds (default: YouTube,
>     Vimeo and Google Maps; add others there).
>   - If editors need to keep saving this HTML, turn off "Prevent saving"
>     under `Admin → Advanced Settings → Security Settings → Content Filtering`.
>     "check existing" on that page lists every record affected.
>
> - **Links into the admin from outside the CMS show a page first.** A
>   link with values (`?menu=news&action=edit&num=5`) from another site,
>   your own website, an email or a bookmark opens only after a click on
>   "I trust this link".
>   - **The upgrade turns Check Referer on**
>     (`Admin → Advanced Settings → Security Settings`), including on sites
>     that had it off. If logins fail with "A form submission from an
>     external source has been detected", set `checkReferer` to `0` in your
>     settings file.
>
> - **RSS feeds from the Code Generator:** new feed code encodes the
>   record's title and description. For a feed made by an earlier version,
>   generate the code again, or change the two lines by hand:
>
>   ```php
>   // before
>   <title><?php echo htmlencode($record['title']) ?></title>
>   <description><![CDATA[<?php echo $record['content'] ?>]]></description>
>
>   // after
>   <title><?php echo h($record['title']) ?></title>
>   <description><?php echo h($record['content']) ?></description>
>   ```
>
>   The search may also match a page's own `<title>` line.
>
>   ```bash
>   grep -rnE --include='*.php' --exclude-dir=vendor --exclude-dir=lib '<description><!\[CDATA\[<\?php echo \$|<title><\?php echo htmlencode\(\$record\[' .
>   ```
>
> - **Viewer code from the Code Generator:** new list and detail code wraps
>   list values, list labels and category names in `htmlencode()`. For
>   code made by an earlier version, generate it again, or add
>   `htmlencode()` by hand:
>
>   ```php
>   // before
>   <?php echo $record['department:label'] ?>
>   <?php echo join(', ', $record['colors:labels']); ?>
>   <?php echo $categoryRecord['name'] ?></a>
>
>   // after
>   <?php echo htmlencode($record['department:label']) ?>
>   <?php echo htmlencode(join(', ', $record['colors:labels'])) ?>
>   <?php echo htmlencode($categoryRecord['name']) ?></a>
>   ```
>
>   The search finds the label, values, labels and category name lines.
>   Check a single-value list's plain `$record['department']` line by eye.
>
>   ```bash
>   grep -rnE --include='*.php' --exclude-dir=vendor --exclude-dir=lib 'echo (join\(.{1,4}, )?\$[A-Za-z_]+\[.[^]]+:(label|values|labels).\]|\[.name.\] \?></a>' .
>   ```
>
> - **Table names must be lowercase.** A table with uppercase characters
>   in its name now stops with a "must be lowercase" error. Only custom
>   code or a plugin can have created one. Rename the table and its schema
>   file, then update any code that uses the old name.
>
>   ```bash
>   ls cmsb/data/schema/ | grep '^[^.]*[A-Z]'
>   ```
>
> - **Deprecation notices are no longer printed for website visitors.**
>   They're saved under `Admin → Developer Log`, and shown on the page to
>   a logged-in admin when Admin Error View is on. To see them while you
>   test, log in to the CMS as an admin or read the Developer Log, on a
>   `localhost` copy of the site as well.
>   - "Hide Deprecation Notices" is now "Log deprecation notices"
>     (`Admin → Advanced Settings → Security Settings`). **The upgrade
>     turns it on**, including on sites that hid them before. If the log
>     fills with notices from code you can't change, uncheck it.
>
> - **A language you added yourself:** the CMS no longer reads
>   `cmsb/lib/languages/adminMenu/`. Copy the entries from your
>   `adminMenu/<code>.php` into `lib/languages/<code>.php`. Until you do,
>   the Admin, CMS Setup and Code Generator pages show in English.

#### Site code

> - **Password fields, and fields named `password`, are no longer returned
>   by `getRecords()`.** To get them, pass `'includePasswordFields' => true`
>   (boolean `true`). The old `getRecord()` and `getListRows()` viewers
>   leave them out too and have no such option, so a page that needs the
>   value uses `getRecords()`. The search also lists login forms,
>   `$_REQUEST['password']` and `$CURRENT_USER['password']`, which need no
>   change.
>
>   ```bash
>   grep -rnE --include='*.php' --exclude-dir=vendor --exclude-dir=lib "\[['\"]password['\"]\]|->password\b" .
>   ```
>
> - **Custom login code** that compares a password from a `getRecords()`
>   row with `==` or `!=` now refuses every real password and accepts a
>   blank one. With `===` it refuses every login. Add
>   `'includePasswordFields' => true`, or load the row with
>   `DB::selectOne()`. Website Membership isn't affected.
>
>   ```bash
>   grep -rnE --include='*.php' --exclude-dir=vendor --exclude-dir=lib "\[['\"]password['\"]\]\s*(==|!=)[^=]|[^=!](==|!=)\s*\\\$\w+\[['\"]password['\"]\]" .
>   ```
>
> - **URL searches skip "Show For" fields on website pages.** A page that
>   filters on one from the URL or a form (`?status=active`) now lists
>   every record. Password fields can't be searched at all. Move the
>   filter into the viewer's `'where'` option. Schema files with such
>   fields (older ones store Show For as `adminOnly`):
>
>   ```bash
>   grep -rlE --exclude='accounts.*' "'showFor' *=> *'[^']+'|'adminOnly' *=> *'?[12]" cmsb/data/schema/
>   ```
>
>   The field name is the key a few lines above `showFor` or `adminOnly`.
>   Then search for each field name, here `status`:
>
>   ```bash
>   grep -rnE --include='*.php' --exclude-dir=vendor --exclude-dir=lib "[?&;,]status(_[a-z]+)?=|name=[\"']status(_[a-z]+)?[\"']" .
>   ```
>
>   A link that starts with `?menu=` is a CMS admin link and isn't
>   affected.
>
> - **SEO URLs: name-value pairs in the URL path are no longer read as form
>   input.** `list.php/category-News/page-2/` (the `useSeoUrls` link
>   style) now shows page 1 with no filter. Use
>   `list.php?category=News&page=2`. The `useSeoUrls` viewer option is
>   ignored: record links (`_link`) are always `detail.php?title-123` and
>   page links `?page=2`. For links in records and menus, also search a
>   database backup's `.sql` file for `.php/`.
>
>   ```bash
>   grep -rnE --include='*.php' --exclude-dir=vendor --exclude-dir=lib '\.php/[^"'"'"' ?#/]+-[^"'"'"' ?#/]*([/"'"'"' ?#]|$)' .
>   ```
>
>   `detail.php/title-123/` record links match too and still work.
>
> - **A website page with a known unsafe SQL pattern is stopped.** The CMS
>   checks the file that calls `saveUpload()` or `mysql_get_query()` for
>   known unsafe patterns, where a request value is added to a query
>   without escaping it. A match shows "This page needs to be updated by
>   the website owner before it can be used." and `Admin → Developer Log`
>   names the file and says how to fix it ("Potentially unsafe SQL pattern
>   in ..."). A page logged as "Potentially unsafe pattern in ..." still
>   runs: the entry says what to review. It's logged once a day for each
>   page, and again when the page's code changes. There's no search for
>   this one: after the upgrade, load each page that has custom code,
>   upload a file through each upload form, then check the Developer Log.

#### Custom code that calls internal CMS functions

*Pages built from Code Generator code don't need this section.*

> - **A plugin action runs right away only from a form post with the CSRF
>   token.** Any other request for `?_pluginAction=...` shows a "Run this
>   plugin action?" page first. Without the token, an ajax call or another
>   server gets a 403. Links added with `pluginAction_addHandlerAndLink()`,
>   or with `pluginAction_addLink()` and a URL that starts with `?`, work
>   as before. For everything else:
>
>   - A link you print yourself: add `data-method="post"`. Its `href` has
>     to start with `?`
>   - A form or ajax call: POST the token as `_csrf`.
>     `echo Security::getCsrfField()` prints the field (id `_csrf`). In a
>     plugin that also runs on 3.x, `security_getHiddenCsrfTokenField()`
>     does
>   - An action that only shows a page, or that another server calls: pass
>     `'allowGet'` as the third argument of `pluginAction_addHandler()`
>     (fourth of `pluginAction_addHandlerAndLink()`), or
>     `'allowGetWithParams'` when its links have other values, such as
>     `&id=5`. Code in it that saves or deletes still calls
>     `Security::assertValidCsrfToken()` first
>     (`security_dieOnInvalidCsrfToken()` in a plugin that also runs on
>     3.x). An action that another site calls and that saves (an OAuth
>     callback, a webhook) does its own check first. The
>     `Plugin::registerPluginAction()` docblock has examples
>
>   A file that calls `Security::` has `use Itools\Cmsb\Security;` below
>   its `<?php` line. Without it PHP stops with
>   `Class "Security" not found`
>
>   ```bash
>   grep -rnE --include='*.php' --include='*.js' --exclude-dir=vendor --exclude-dir=lib --exclude-dir=developerConsole --exclude='developerConsole.php' --exclude-dir=offlineMode --exclude='_example_*.php' 'pluginAction_(addHandler\(|getLink)|_pluginAction\b' .
>   ```
>
> - **`$GLOBALS['PLUGIN_ACTION_MENU_LINKS']` is removed.** To get the links
>   a plugin adds under its name on the Plugins page, capture the
>   `plugin_actions` hook's output, which works in 3.84 too. `$pluginPath`
>   is the plugin's path under the plugins folder, such as
>   `myPlugin/myPlugin.php`:
>
>   ```php
>   $linksHtml = ob_capture(fn() => Plugin::action('plugin_actions', $pluginPath));
>   ```
>
> - **Some older code still works, with a note in the Developer Log.** A
>   few functions and options that 3.x code may still use were replaced
>   in 4.0.0. The old form keeps working, and the CMS writes an entry
>   under `Admin → Developer Log` with the file, the line and what to use
>   instead. After the upgrade, use the site and its plugins for a few
>   days, then read the log. An entry comes back once a day until the code
>   is changed.

#### For programmers: Libraries

If your code uses ZenDB (`DB::`), SmartArray or SmartString directly, read
the linked notes. Each has a search for every change.

| Library     | 3.84  | 4.0.0 | Read                                                      |
|-------------|-------|-------|-----------------------------------------------------------|
| ZenDB       | 0.9.1 | 1.2.2 | [v1.2.2][zendb-v122]                                      |
| SmartArray  | 2.6.7 | 3.0.1 | [v3.0.1][smartarray-v301] and [v2.7.0][smartarray-v270]   |
| SmartString | 2.6.3 | 3.0.1 | [v3.0.1][smartstring-v301] and [v2.7.0][smartstring-v270] |

**Exception messages are plain text.** Code that catches an exception and
prints its message into a page has to encode it:
`echo h($e->getMessage());`. In 3.84, `->orThrow()` and a few CMS functions
HTML-encoded their messages. Now none do, so a message can hold `<`, `&` or
a quote exactly as it was typed. The search lists every `getMessage()`
call; one that's passed to `h()` or `htmlencode()`, or written to a log,
needs no change.

```bash
grep -rn --include='*.php' --exclude-dir=vendor --exclude-dir=lib --exclude-dir=developerConsole --exclude='developerConsole.php' --exclude='mcp*.php' --exclude=api.php --exclude=cron.php 'getMessage()' .
```

[zendb-v122]: https://github.com/interactivetools-com/ZenDB/blob/main/UPGRADING.md#v122
[smartarray-v301]: https://github.com/interactivetools-com/SmartArray/blob/main/UPGRADING.md#v301
[smartarray-v270]: https://github.com/interactivetools-com/SmartArray/blob/main/UPGRADING.md#v270
[smartstring-v301]: https://github.com/interactivetools-com/SmartString/blob/main/UPGRADING.md#v301
[smartstring-v270]: https://github.com/interactivetools-com/SmartString/blob/main/UPGRADING.md#v270

---

Upgrade notes for 3.x: [UPGRADING-3.x.md](https://github.com/interactivetools-com/cms-builder/blob/main/docs/archive/UPGRADING-3.x.md)
