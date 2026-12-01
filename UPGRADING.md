# Upgrading CMS Builder

View this file online: https://github.com/interactivetools-com/cms-builder/blob/main/UPGRADING.md

Contents:

- [The Easy Way to Upgrade](#the-easy-way-to-upgrade) - upgrade, then fix
  anything that shows up
- [The Careful Way to Upgrade](#the-careful-way-to-upgrade) - check first,
  for sites where even a brief error is too costly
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
3. **Upload** - upload the new version's files over your old files.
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
   your old files. Your data files aren't changed.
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
- A match is a line to check, not always a line to change. The note above
  each search says which code needs a change.
- A match in a file from the CMS zip needs no change. The upgrade
  replaces it.

#### For server admins

> - **MySQL 5.7.32 or later is required** (released October 2020), or
>   MariaDB 10.2 or later, with PHP 8.1 or later. An older MySQL can't
>   connect, and every page shows "This program requires MySQL v5.7.32+
>   or compatible."
>
> - **The upgrade updates a column in the `uploads` and `_sessions`
>   tables.** You don't need to do anything. If you have hundreds of
>   thousands of uploads, the upgrade may take longer the first time you
>   log in to the CMS.
>
> - **Table prefixes no longer support dots.** If you've never changed
>   your table prefix, you don't need to do anything. If yours has a `.`,
>   rename the tables and change the prefix before you upgrade to 4.0.0.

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
>   untrusted input.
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
> - **LastPass on account pages:** if LastPass fills your own login into
>   an account record, turn on its "Respect AutoComplete=off" setting.
>   1Password needs no change.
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
>   ls cmsb/data/schema/ | grep '[A-Z]'
>   ```
>
> - **The `dateCalendar` field type is removed.** Only a schema file
>   edited by hand has it. A section with one stops on its edit, view and
>   save pages with "unknown field type of 'DateCalendar'". The dates it
>   saved are still in the `_datecalendar` table.
>
>   ```bash
>   grep -rni 'datecalendar' cmsb/data/schema/
>   ```

#### Site code

> - **Password fields, and fields named `password`, are no longer returned
>   by `getRecords()`.** To get them, pass `'includePasswordFields' => true`
>   (boolean `true`). The search also lists login forms,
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
>   grep -rlE --exclude='accounts.schema.php*' "'showFor' *=> *'[^']+'|'adminOnly' *=> *'?[12]" cmsb/data/schema/
>   ```
>
>   The field name is the key a few lines above `showFor` or `adminOnly`.
>   Then search for each field name, here `status`:
>
>   ```bash
>   grep -rnE --include='*.php' --exclude-dir=vendor --exclude-dir=lib "[?&;,]status(_[a-z]+)?=|name=[\"']status(_[a-z]+)?[\"']" .
>   ```
>
> - **New sections name their primary key `id`.** Existing sections, and
>   copies of them, keep `num`, so nothing changes on upgrade. In viewer
>   code copied from an existing section to a new one, change `num` to
>   `id`, or get the key name from
>   `\Itools\Cmsb\Schema::getPrimaryKey('news')`.
>
> - **The `useSeoUrls` viewer option is removed.** A viewer that passes it,
>   true or false, stops with "Unknown option 'useSeoUrls'"; delete that
>   line. Record links (`_link`) are always `detail.php?title-123` and
>   page links `?page=2`.
>
>   ```bash
>   grep -rn --include='*.php' --exclude-dir=vendor --exclude-dir=lib 'useSeoUrls' .
>   ```
>
> - **SEO URLs: name-value pairs in the URL path are no longer read as form
>   input.** `list.php/category-News/page-2/` (the `useSeoUrls` link
>   style) now shows page 1 with no filter. Use
>   `list.php?category=News&page=2`. For links in records and menus, also
>   search a database backup's `.sql` file for `.php/`.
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
>   - A link you print yourself: add `data-method="post"`
>   - A form or ajax call: POST the token as `_csrf`.
>     `security_getHiddenCsrfTokenField()` prints the field (id `_csrf`)
>   - An action that only shows a page, or that another server calls: pass
>     `'allowGet'` as the third argument of `pluginAction_addHandler()`
>     (fourth of `pluginAction_addHandlerAndLink()`), or
>     `'allowGetWithParams'` when its links have other values, such as
>     `&id=5`. Code in it that saves or deletes still calls
>     `assertValidCsrfToken()` first (`security_dieOnInvalidCsrfToken()` in
>     a plugin that also runs on 3.x)
>
>   ```bash
>   grep -rnE --include='*.php' --include='*.js' --exclude-dir=vendor --exclude-dir=lib --exclude-dir=developerConsole --exclude-dir=offlineMode --exclude='_example_*.php' 'pluginAction_(addHandler|getLink)|_pluginAction\b' .
>   ```
>
> - **A `data-method="post"` link only posts when its `href` starts with `?`
>   or is a file name in the same folder** (`cron.php?force=1`). Any other
>   `href` shows "Developer Error: data-method="post" only works on "?"
>   links and files in this folder" and isn't sent.
>
>   ```bash
>   grep -rn --include='*.php' --include='*.js' --exclude-dir=vendor --exclude-dir=lib --exclude-dir=developerConsole --exclude-dir=offlineMode --exclude='_example_*.php' 'data-method' .
>   ```
>
> - **`removeUpload()`** takes the table and field as its 4th and 5th
>   arguments:
>   `removeUpload($uploadNum, $recordNum, $preSaveTempId, 'news', 'images')`.
>   Each call without them still works and writes a Developer Log entry.
>
>   ```bash
>   grep -rnE --include='*.php' --exclude-dir=vendor --exclude-dir=lib '(^|[^>$[:alnum:]_])removeUpload\(' .
>   ```
>
> - **`request()` no longer takes a second argument and never returns an
>   array.** Change `request('ids', true)` to `requestArray('ids')`, which
>   works in 3.80 and later too. An unchanged call returns null, not `[]`,
>   when the field isn't sent, and stops with "Bad Request: \`ids\` must be
>   a single value, not an array" when it's sent as `ids[]`.
>
>   ```bash
>   grep -rnE --include='*.php' --exclude-dir=vendor --exclude-dir=lib 'request\([^)]+,\s*true\)' .
>   # any second argument
>   grep -rnE --include='*.php' --exclude-dir=vendor --exclude-dir=lib '(^|[^>$[:alnum:]_])request\([^()]*,' .
>   ```
>
> - **`whereRecordNumberInUrl()` in your own JOIN:** it returns
>   `` `_rowid` = '123' `` where it returned `num = '123'` (`_rowid` is
>   MySQL's name for the primary key, so it matches `num` or `id`). Code
>   that passes it to `getRecords()`, with or without `leftJoin`, needs no
>   changes. Your own query on more than one table can fail with "Unknown
>   column '_rowid' in 'where clause'", so put the table name in front:
>
>   ```php
>   // before
>   $sql = "SELECT * FROM cms_news n JOIN cms_news_tags t ON t.newsNum = n.num WHERE " . whereRecordNumberInUrl(0);
>
>   // after
>   $sql = "SELECT * FROM cms_news n JOIN cms_news_tags t ON t.newsNum = n.num WHERE n.`_rowid` = " . getLastNumberInUrl();
>   ```
>
>   ```bash
>   grep -rn --include='*.php' --exclude-dir=vendor --exclude-dir=lib 'whereRecordNumberInUrl' .
>   ```
>
> - **Each scheduled task starts with the memory limit cron.php started
>   with, and no time limit.** A limit one task sets no longer carries
>   over to the next. A task that needs more memory sets it at the start
>   of its function, with `ini_set('memory_limit', '1024M');`.
>
> - **`updateCategoryMetadata()`** requires the table name, without the
>   table prefix: `updateCategoryMetadata('categories')`.
>
>   ```bash
>   grep -rnE --include='*.php' --exclude-dir=vendor --exclude-dir=lib 'updateCategoryMetadata\(\s*\)' .
>   ```
>
> - **`alert()`, `notice()`, `success()` and `warning()`** no longer accept
>   JavaScript.
>
>   ```bash
>   grep -rniE --include='*.php' --exclude-dir=vendor --exclude-dir=lib '(^|[^>$.[:alnum:]_])(alert|notice|success|warning)\(.*(on[a-z]+\s*=|<script|javascript:)' .
>   ```
>
> - **Three functions are removed.** Delete any call to
>   `security_disableExternalReferers()` or
>   `security_warnOnInputWithNoReferer()`: admin.php runs the referer check
>   by itself. Change `isIpAllowed()` to `!isLoginIpBlocked(isAdmin: false)`.
>
>   ```bash
>   grep -rnE --include='*.php' --exclude-dir=vendor --exclude-dir=lib 'security_disableExternalReferers|security_warnOnInputWithNoReferer|isIpAllowed' .
>   ```
>
> - **Record lookups match on the table's primary key, not on `num`.**
>   This covers `mysql_get()`, `whereRecordNumberInUrl()` and the record
>   lookups inside `getRecords()`. Section tables work as before. Only a
>   table you made by hand in MySQL can be affected: one with no primary
>   key, a primary key of more than one column, or a `num` column that
>   isn't the primary key.

#### For programmers: Libraries

If your code uses ZenDB (`DB::`), SmartArray or SmartString directly, read
the linked notes. Each has a search for every change.

| Library     | 3.84  | 4.0.0 | Read                                                      |
|-------------|-------|-------|-----------------------------------------------------------|
| ZenDB       | 0.9.1 | 1.2.1 | [v1.2.1][zendb-v121]                                      |
| SmartArray  | 2.6.7 | 3.0.0 | [v3.0.0][smartarray-v300] and [v2.7.0][smartarray-v270]   |
| SmartString | 2.6.3 | 3.0.0 | [v3.0.0][smartstring-v300] and [v2.7.0][smartstring-v270] |

The other packages need no changes unless your own code uses Guzzle or
has a function named `clamp()`.

| Package                  | 3.84   | 4.0.0  | What changed                                                               |
|--------------------------|--------|--------|----------------------------------------------------------------------------|
| `guzzlehttp/guzzle`      | 7.10.0 | 7.17.0 | security fixes for host checks and cookie scope                            |
| `guzzlehttp/psr7`        | 2.9.0  | 2.13.6 | URI host checks; `Header::parse()` no longer cuts a value at the first `=` |
| `symfony/polyfill-php86` | -      | 1.43.0 | new; adds `clamp()` before PHP 8.6                                         |

**A function of your own named `clamp()`.** Rename it. The CMS now adds a
global `clamp()` on PHP before 8.6, and PHP 8.6 has its own, so the file
that declares yours can stop with a "Cannot redeclare" error. The search
also lists methods and namespaced functions named `clamp()`, which need no
change.

```bash
grep -rniE --include='*.php' --exclude-dir=vendor --exclude-dir=lib 'function\s+clamp\s*\(' .
```

> The two changes most likely to show on a page:
>
> - **`??` on a field uses its fallback when the column is NULL.** On a
>   SmartArray row, `$row->nickname ?? 'Guest'` now prints `Guest`;
>   `isset()` and `empty()` change the same way. For a fallback on blank
>   values too, use `$row->nickname->or('Guest')`. See
>   [SmartArray's notes][smartarray-v300].
>
>   ```bash
>   grep -rnE --include='*.php' --exclude-dir=vendor --exclude-dir=lib --exclude-dir=developerConsole --exclude='mcp*.php' -e '->\w+ \?\?' .
>   # also isset() and empty() on row fields; this one lists many lines that don't change
>   grep -rnE --include='*.php' --exclude-dir=vendor --exclude-dir=lib --exclude-dir=3rdParty --exclude='mcp*.php' '(isset|empty)\(\$\w+->\w+' .
>   ```
>
> - **`->nl2br()` returns a plain string,** so a call chained after it is a
>   fatal error. With `->maxChars()`, remove `->nl2br()`. See
>   [SmartString's notes][smartstring-v300].
>
>   ```bash
>   grep -rnE --include='*.php' --exclude-dir=vendor --exclude-dir=lib -e '->nl2br\([^)]*\)->' .
>   ```

[zendb-v121]: https://github.com/interactivetools-com/ZenDB/blob/main/UPGRADING.md#v121
[smartarray-v300]: https://github.com/interactivetools-com/SmartArray/blob/main/UPGRADING.md#v300
[smartarray-v270]: https://github.com/interactivetools-com/SmartArray/blob/main/UPGRADING.md#v270
[smartstring-v300]: https://github.com/interactivetools-com/SmartString/blob/main/UPGRADING.md#v300
[smartstring-v270]: https://github.com/interactivetools-com/SmartString/blob/main/UPGRADING.md#v270

---

Upgrade notes for 3.x: [UPGRADING-3.x.md](https://github.com/interactivetools-com/cms-builder/blob/main/docs/archive/UPGRADING-3.x.md)
