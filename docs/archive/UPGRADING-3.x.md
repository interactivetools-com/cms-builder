# Upgrading CMS Builder: 3.x

Newer versions: [UPGRADING.md](../../UPGRADING.md)

Before 3.59, the upgrade notes are inside the changelog entries: see [CHANGELOG-3.x.md](CHANGELOG-3.x.md).

### v3.83

*Follow this section when upgrading from CMS Builder before 3.83.*

#### Admin behavior changes

> - Field Access: restricted fields are now hidden in list view as well as
>   the edit page (previously list view still showed them).
> - Textbox fields: "Auto Format" is renamed "Line Breaks" (nl2br) and
>   deprecated - off by default for new fields; existing fields can turn it
>   off but not re-enable it.

#### Database queries return native PHP types

> Query results return int and float values as their native types instead of
> strings, so strict comparisons against strings stop matching:
>
> ```php
> $row = mysqli()->query("SELECT * FROM users")->fetch_assoc();
> $row['id'] === '5';          // before: true - after: false ($row['id'] is int 5)
> $row['id'] === $_GET['id'];  // same - request values are always strings
> (string)$row['id'] === '5';  // works either way
> ```
>
> Which code is affected depends on how it queried:
>
> - Raw mysqli queries on the shared connection (`mysqli()` or `DB::$mysqli`)
>   returned strings in every earlier version, so this changes for every
>   upgrade.
> - ZenDB results (`DB::select()` and the other query methods, via the raw
>   values behind each field) already returned native types in 3.63-3.78,
>   returned strings in 3.79-3.82 only ([v3.79](#v379)), and are native
>   again from 3.83 on. Only upgrades from 3.79-3.82 see a change here.
>
> Fix:
>
> - Check `===` and `!==` comparisons of query values against strings; cast
>   with `(string)` where code expects strings

#### MySQL queries throw exceptions instead of returning false

> `or die(...)` error handling never fires again because a failing query
> throws before the `or` runs:
>
> ```php
> // before
> $result = mysqli()->query($sql) or die("MySQL Error: " . mysqli()->error);
>
> // after
> try {
>     $result = mysqli()->query($sql);
> } catch (mysqli_sql_exception $e) {
>     die("MySQL Error: " . $e->getMessage());
> }
> ```
>
> Search: `->query(` with `or die` or false checks

#### ZenDB moved to composer (v0.9.0)

> `DB::get()` is renamed to `DB::selectOne()` (the old name still works but
> is deprecated), along with several other renames and deprecations. From
> this version on, ZenDB changes are tracked in ZenDB's own UPGRADING.md
> and CHANGELOG: https://github.com/interactivetools-com/ZenDB/
> Before 3.83, ZenDB shipped inside CMS Builder with no version number of
> its own; its earlier changes are covered by the sections below.
>
> Search: `DB::get(`

### v3.82

*Follow this section when upgrading from CMS Builder before 3.82.*

#### `.env.php` values: `$_ENV` no longer works

> Code reading `.env.php` values through `$_ENV['key']` must switch to
> `CMS::env('key')`. Only applies if you set up the optional `.env.php`
> credentials file. Search: `$_ENV`

#### SmartArray type hints and array access

> SmartArray was refactored for ~50% better performance. Functions with
> `SmartArray` parameter or return types must use `SmartArrayBase` to accept
> both modes, and `$array['key']` access is deprecated in favor of
> `$array->key`. Details and searches in SmartArray's UPGRADING.md
> (v2.6.7 section).

### v3.79

*Follow this section when upgrading from CMS Builder before 3.79.*

#### ZenDB query results return strings in 3.79-3.82

> In versions 3.79 through 3.82 only, int and float values in ZenDB query
> results come back as strings (`'5'` instead of `5`). Versions before 3.79
> returned native types, and 3.83+ returns native types again - if you're
> upgrading past 3.82, skip this and read [v3.83](#v383) instead. If you're
> installing 3.79-3.82, two things break in custom code:
>
> **Passing a query value back in as a record number throws.** ZenDB
> rejects numeric strings as record numbers, so code that worked before
> 3.79 dies with "Numeric string detected, convert to integer with (int)
> $num to search by record number":
>
> ```php
> $ticket = DB::get('tickets', $row['ticket_num']);       // throws - $row['ticket_num'] is now the string '5'
> $ticket = DB::get('tickets', (int)$row['ticket_num']);  // works - cast query values used as record numbers
> ```
>
> **Strict comparisons against numbers stop matching.** A query value
> compared with `===` or `!==` against an int is now a string against an
> int, which never matches:
>
> ```php
> $row = DB::selectOne('users', ['num' => 1])->toArray();
> $row['num'] === 1;         // before 3.79: true - now: false ($row['num'] is the string '1')
> $row['num'] === $userNum;  // same, whenever the other variable holds an int
> (int)$row['num'] === 1;    // works either way
> ```
>
> **Or fix both at once:** restore native types for the whole install with
> one line in `cmsb/lib/ZenDB/DB.php`, right after the other `options()`
> calls in `connect()` (~line 123):
>
> ```php
> self::$mysqli->options(MYSQLI_OPT_INT_AND_FLOAT_NATIVE, 1); // return ints/floats as native types (matches CMSB 3.83+)
> ```
>
> This is the same line 3.83+ uses, so custom code you write against it
> carries forward. It applies to the whole connection: `mysqli()` and
> `mysql_*()` queries return ints too (they returned strings in every
> version before this line) - check them for strict comparisons the same
> way, see [v3.83](#v383).

#### Removed setting

> The `set_innodb_strict_mode` settings key was removed; devs who need it
> can uncomment the line left in `DB::connect()`.
> Search: `set_innodb_strict_mode`

### v3.78

*Follow this section when upgrading from CMS Builder before 3.78.*

#### PHP 8.1+ required

> Up from PHP 8.0, which reached end of life in December 2023. Check your
> PHP version under Admin > General > Server Info before upgrading.

#### Optional renames - plugin API

> No required changes: the old names still work. New names, 33% faster
> dispatch:
>
> | Old name (still works)        | Current name       |
> |-------------------------------|--------------------|
> | `addAction()` / `addFilter()` | `Plugin::on()`     |
> | `doAction()`                  | `Plugin::action()` |
> | `applyFilters()`              | `Plugin::filter()` |

### v3.77

*Follow this section when upgrading from CMS Builder before 3.77.*

#### Data repairs for issues in v3.67-3.76

> Upgrading to 3.77 or later automatically repairs two issues from earlier
> versions:
>
> - v3.67-3.74: uploads in single-record sections weren't permanently
>   linked to their parent record and could be deleted by automatic
>   cleanup; upgrading reconnects any orphaned uploads still in the
>   database.
> - v3.75-3.76: uploading a file in a WYSIWYG editor could replace the
>   field's content if the record wasn't saved afterward; upgrading
>   prevents further loss.

### v3.76

*Follow this section when upgrading from CMS Builder before 3.76.*

#### Schema files renamed: `.ini.php` → `.schema.php`

> Old schema files are converted automatically, and internal CMS functions
> adapt to the new format. Only code that reads or writes
> `/data/schema/*.ini.php` files directly needs updating.
> Search: `ini.php`

#### Plugin `/language/` folders no longer supported

> Move plugin translations into the main language file.

### v3.75

*Follow this section when upgrading from CMS Builder before 3.75.*

#### ZenDB method renames

> Some ZenDB method names changed. Old names keep working and log
> deprecation warnings, visible in the Developer Log when
> Admin > Security > Developer Warnings is enabled.

#### Upload columns store counts

> Upload field columns now store a count of the uploads, for use in
> database queries. Custom SQL that reads upload columns should expect
> counts.

Also in this release: SmartArray values became raw by default (previously
auto-converted to SmartStrings) - covered in SmartArray's UPGRADING.md,
v2.0.1 section.

### v3.72

*Follow this section when upgrading from CMS Builder before 3.72.*

#### ZenDB throws exceptions for all MySQL errors

> Code that checked query return values for failure stops seeing failures -
> errors throw instead, e.g. "MySQL Error(1064) ... in [file] on [line]".
> `->orThrow()` is ignored; use try/catch.
>
> Search: `->orThrow(`

#### `ResultSet->toArray()` returns original values instead of HTML-encoded

> Templates that echo `toArray()` values output raw, unencoded data - encode
> on output where the values reach HTML.
>
> Search: `->toArray(`

#### Encoding methods must be last in method chains

> `htmlEncode()`, `urlEncode()`, and `jsEncode()` return plain strings, so
> any call chained after them is fatal ("Call to a member function ... on
> string").
>
> Regex: `->(htmlEncode|urlEncode|jsEncode)\([^)]*\)->`

#### Undefined column access outputs a Warning

> Reading a column a row doesn't have outputs "Warning: Undefined column
> $row->name2 in [file] on [line]" instead of failing silently. Follow the
> file and line in each warning.

### v3.71

*Follow this section when upgrading from CMS Builder before 3.71.*

#### All users log in again

> Cookie names changed (v3.70 made session cookie names unique per install,
> v3.71 regenerated them again for new cookie settings), so everyone logs
> in again after upgrading.

### v3.70

*Follow this section when upgrading from CMS Builder before 3.70.*

#### Blank numeric values save as NULL

> Saving a blank value into a numeric column now stores NULL instead of 0
> when the column allows NULL. Custom code that treats 0 as "blank" for
> those columns should also handle NULL.

### v3.67

*Follow this section when upgrading from CMS Builder before 3.67.*

#### Sessions now stored in MySQL

> PHP sessions moved from the filesystem to MySQL for improved security and
> performance; the "session.save_path" setting was removed. Also removed:
> "Use Datepicker" (now always on), "Disable HTML5 Uploader", and the
> Viewers "Turbo Cache" option.

### v3.65

*Follow this section when upgrading from CMS Builder before 3.65.*

#### Re-create `wysiwyg_custom.php`

> If you added `/lib/wysiwyg_custom.php`, re-create it from the new
> `wysiwyg.php` and re-apply your customizations.

#### Removed features

> - Experimental ViewerAPI code and demo mode
> - Bundled third-party JS/CSS libraries - now loaded from CDNs (install
>   the Offline Mode plugin for servers without internet access)

### v3.64

*Follow this section when upgrading from CMS Builder before 3.64.*

#### MySQL 5.7.32+ or MariaDB 10.2+ required

> Increased from MySQL 5.5+. Check with your hosting provider that these
> are installed before upgrading.

### v3.59

*Follow this section when upgrading from CMS Builder before 3.59.*

#### PHP 8.0+ required

> **Superseded in v3.78** (see [v3.78](#v378)): PHP 8.1+ is now required -
> when jumping multiple versions, go straight to PHP 8.1+. Originally this
> release raised the requirement from PHP 7.3 to PHP 8.0.

---

*End of upgrade notes. ZenDB arrived in CMS Builder 3.63 (November 2023);
versions before that use the old mysql_* wrapper functions. In older
releases only server requirements changed in ways that still matter - the
changelogs in this folder show each release's requirements, and v3.56
notes that some plugins may need updates when coming from v2.xx.*
