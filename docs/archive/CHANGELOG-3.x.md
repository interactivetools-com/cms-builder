# CMS Builder Changelog: 3.x

Newer versions: [CHANGELOG.md](../../CHANGELOG.md)

## 3.84 - 2026-05-08 (Maintenance Release)

```text
SERVER REQUIREMENTS (Since Jun 2025): PHP 8.1+ and MySQL 5.7+ (or MariaDB 10.2+)

BUG FIXES
    - Upgrade: Fixed an "Unknown column" error that could stop the upgrade partway through on older installs
        - Was caused by audit/error logging trying to write to columns the upgrade hadn't added yet
        - When the audit or error log can't write to its table, the failure and original message now go to data/_php_error.log instead
    - Developer Log: Displayed HTTP method now reads correctly from older error log entries logged in older format (was falling back to "CLI" before)
```

## 3.83 - 2026-05-08 (Show/Hide Fields & MCP Server)

```text
SERVER REQUIREMENTS (Since Jun 2025): PHP 8.1+ and MySQL 5.7+ (or MariaDB 10.2+)

FIELD EDITOR
    - Show/Hide Fields: Fields now show/hide automatically based on what users select
        - Example: Show "Speaker Name" only when Event Type is "Webinar"
        - Example: Show "Shipping Address" only when Delivery Method is "Mail"
        - Works with all field types: text, checkboxes, tabs, upload fields, related records
        - Custom expressions allow for multi-field AND rules (e.g. type=article AND status!=draft|hidden)
        - Configure in: Database > Edit Field > Visibility > Show If
    - Field Access: "Admin Only" replaced with clearer "Show for" dropdown
        - Options: Everyone, Editor and above, Admin only, or new: Nobody (completely hidden)
        - ***Behavior change***: List view now hides restricted fields as well (previously didn't)
    - Placeholder: New option for text and textbox fields to set hint text inside the field when empty
    - Lock and eye icons now mark restricted and conditional fields in your field list
    - Simplified field editor interface with cleaner organization
    - Textbox Fields: "Auto Format" renamed to "Line Breaks" (nl2br) and deprecated.
         - Off by default for new fields; existing fields can be turned off, but not re-enabled

MCP SERVER
    - AI coding assistants like Claude Code can now read and update your CMS directly
    - Read and write records, upload files, run queries, and view your database schema
    - Configure in: Admin > Advanced > MCP Server (IP allowlist, API keys, permissions)
    - Built-in /fix-cms command: AI reviews your recent PHP errors and offers fixes
    - Security: IP allowlist required, Bearer token auth, read-only enforced at MySQL session level
    - Write operations logged to the audit log

ADMIN > BACKUP & RESTORE
    - Website: Added restore button to restore from previous website backup zips
    - Website: Previous Backups dropdown now shows relative dates (e.g., "5 min ago", "yesterday")
    - Website: Removed "Only include code files" option (use .cms-no-backup marker files to exclude folders instead)
    - Database: Backup dropdown now offers option to include log tables in backup ("include skipped")

PILLBOX & FOREIGN KEY FIELDS
    - Replaced form dropdown component Select2 with Tom Select
    - Pillbox: drag pills to reorder selected values
    - Pillbox: dropdown options show checkboxes so you can see all options and their selection state at a glance
    - Type-ahead search to filter options instantly

ADMIN > ADVANCED (New Page)
    - Reorganized admin settings into "Admin Interface" and "Advanced Settings" sections
    - Admin Favicon: Pick a colored favicon (green/yellow/red) to tell CMS installs apart in your browser tabs
    - Server Links: Add dev, staging, and live server URLs for quick-switching between environments
    - Admin Shortcuts, Debug Footer, and WYSIWYG/Menu/Cookie settings moved here from General Settings

MINOR CHANGES
    - Email Settings: Developer Email now accepts multiple comma-separated addresses
    - File Uploads: Files are saved with dashes instead of underscores for better SEO, and .jpeg is normalized to .jpg
    - Audit Log: Expanded logging coverage for fields, tables, uploads, backups, and database operations
    - Security: Added additional .htaccess hardening for data directories (Apache 2.4+ compatibility)
    - PHP 8.5: Silenced deprecation warning by disabling unneeded register_argc_argv directive in shipped php.ini, .htaccess, and .user.ini
    - Improved text contrast for input fields, selects, and placeholders
    - Admin menus updated and reorganized for better usability
    - Upgraded Dependencies: PHPMailer v6 to v7, Firebase/JWT v6 to v7, and other library updates

BUG FIXES
    - SmartArray: Fixed TypeError when calling load() on SmartArrayHtml (changed type hint to SmartArrayBase)
    - Language: Fixed "No such file or directory" error when developer mode was enabled without a language selected
    - Upload Fields: Fixed "Create Thumbnail" checkbox re-enabling itself after saving when unchecked
    - Edit Page: Fixed false "unsaved changes" warning appearing after clicking in fields without editing them
    - Misc code and other minor improvements

**FOR PROGRAMMERS**
    - Modern PHP features enabled:
        - Native types: Database queries now return native PHP types (int/float) instead of strings
        - mysqli::execute_query() for one-line parameterized queries (available natively in PHP 8.2+, backported for PHP 8.1):
            $rows = DB::$mysqli->execute_query("SELECT * FROM users WHERE id = ?", [$id])->fetch_all(MYSQLI_ASSOC);
            DB::$mysqli->execute_query("UPDATE users SET name = ? WHERE id = ?", [$name, $id]);
    - Database Encryption: Key now cached as MySQL session variable @ek
        - Faster: Computed once per-connection, not per-query
        - Simpler: AES_ENCRYPT(val, @ek) instead of AES_ENCRYPT(val, UNHEX(SHA2('key',512)))
        - Cleaner: Key hidden from SHOW PROCESSLIST and error messages
        - On-demand: Only initialized when encrypted fields are used
    - MySQL Console: Record edit page database icon now opens console with that record in column mode
    - MySQL Console: New {{column}} shortcut auto-expands to AES_DECRYPT(`column`, @ek) for encrypted columns
    - Moved /api.php to /api/ to better organize future API endpoints

**FOR PROGRAMMERS (BREAKING CHANGES)**
    - Note: These changes only impact developers who have written custom PHP code
    - Database queries now return native PHP types (int/float) instead of strings
        - If your code expects strings, cast them: (string)$row['id']
    - MySQL queries now throw exceptions instead of returning false (following PHP 8.1+ standard behavior).
        - Before: $result = mysqli()->query($sql) or die("MySQL Error: " . mysqli()->error);
        - After:  try { $result = mysqli()->query($sql); } catch (mysqli_sql_exception $e) { die("MySQL Error: " . $e->getMessage()); }
    - Library Updates: ZenDB has been moved to composer with several renamed and deprecated methods
        - DB::get() renamed to DB::selectOne() (DB::get() still works but is deprecated)
        - See ZenDB docs for full list of changes: https://github.com/interactivetools-com/ZenDB/
```

## 3.82 - 2026-01-11 (Menu Count Badges & .env.php Support)

```text
SERVER REQUIREMENTS (Since Jun 2025): PHP 8.1+ and MySQL 5.7+ (or MariaDB 10.2+)

NEW FEATURES
- Menu Count Badges: Added "Show record count in menu" option to display record count next to menu items
    - This can be found in: Database > Table > Menu Link > Show Record Count
- .env.php Support: Optionally store sensitive credentials in a separate file outside your web root.
    - Safely commit settings files to git without exposing secrets
    - Back up your data folder without including credentials
    - Uses .php extension so credentials can't be viewed via direct URL access
    - See .env.example.php for details and instructions
- Database Editor: Reorganized Section Editor tabs and fields with improved layout

MINOR CHANGES
- Editor UI: Create button now supports middle-click to open in a new tab
- Editor UI: Editor instructions now display in a dashed border box for better visibility
- Example Cron: Improved documentation and examples for /plugins/_example_cron.php

FOR PROGRAMMERS
- SmartArray: Major refactor with ~50% better performance (removed ArrayObject dependency)
    - New sprintf() method - applies formatting to each element with auto HTML-encoding
        - Supports {value} and {key} as readable aliases for sprintf formats
        - Example (table cells): <tr><?= $row->sprintf("<td>{value}</td>")->implode() ?></tr>
        - Example (headers): <tr><?= $row->keys()->sprintf("<th>{value}</th>")->implode() ?></tr>
    - Array access deprecated: $array['key'] → use $array->key or $array->get('key')

FOR PROGRAMMERS (BREAKING CHANGES)
- Note: These changes only impact developers who have written custom PHP code using the following features
    - .env.php: Code using $_ENV['key'] to access .env values must be updated to CMS::env('key')
    - SmartArray: Functions with "SmartArray" type hints must be updated to use "SmartArrayBase"
        - Before: function yourCustomFunction(SmartArray $input): SmartArray
        - After:  function yourCustomFunction(SmartArrayBase $input): SmartArrayBase

BUG FIXES
- CMS Link Menus: Fixed error when Authors clicked link menus ("This section isn't configured to allow 'Author' user access")
- CMS Record Lists: Viewers can now see menus and lists even when View isn't enabled (only hides the view link)
- Misc code and other minor improvements
```

## 3.81 - 2025-12-16 (PHP 8.5 Support)

```text
SERVER REQUIREMENTS (Since Jun 2025): PHP 8.1+ and MySQL 5.7+ (or MariaDB 10.2+)

PHP 8.5 SUPPORT
- Comprehensive compatibility updates across core files and plugins to support PHP 8.5
- Added polyfills so new PHP 8.5 functions can be used on any PHP version

MINOR CHANGES
- Menu Groups: Added "Always show expanded" option to keep specific menu groups open regardless of accordion state
- Admin > Backup & Restore:
    - Website Backup now shows expandable list of excluded files/folders by category (and instructions on excluding folders)
    - Database Restore dropdown now shows relative dates (e.g., "just now", "5 min ago", "yesterday")
    - Website backups now allow up to 10 minutes for large sites (for multi-gigabyte backups)
    - Backup and restore operations are now logged to the audit log
    - Improved cross-platform reliability for database backups and restores
- Admin > General > Server Info > Recent Changes: Server IP and PHP User changes now show in expandable lists of unique values with last seen dates
- Admin > Database Menu: Row counts now load asynchronously for faster page loads with very large tables
- Libraries: Updated HTMLPurifier from 4.12 to 4.19.0 (Released 2025-10-17)
- Programmers: htmlPurify() updated with improved defaults, and better content preservation for invalid html
- Old File Cleanup: Automatically remove old CMS library files from previous versions during upgrade to reduce disk usage and prevent conflicts
- Error Log: Email alerts now include timezone in timestamps for easier debugging

BUG FIXES
- Plugins: Fixed issue where plugins were disabled after upgrading until you accessed the CMS admin interface again
- Cron: Fixed issue where duplicate "Aborting, task still running" log entries could be created for tasks running longer than 60 seconds
- MySQL 8.4+: Fixed compatibility issue with removed have_ssl system variable
- Viewer Functions: Fixed "Undefined array key 'num'" error for tables using alternative primary keys (e.g., 'id')
- Misc code and other minor improvements
```

## 3.80 - 2025-10-10 (Upload Management Features & More)

```text
SERVER REQUIREMENTS (Since Jun 2025): PHP 8.1+ and MySQL 5.7+ (or MariaDB 10.2+)

NEW FEATURES
- Upload Management:
    - Image Preview: Click images to view full-size previews in popup modal instead of opening new tabs
    - Bulk Operations: Select multiple files with checkboxes to delete or download as ZIP
    - Menu View Mode: Upload fields now display upload list with preview thumbnails instead of just a count
    - Translation Support: Added translation support for uploadifive file uploader UI messages
    - WebP Converter: Convert existing uploads to WebP format with progress tracking (Admin > General > Upload Settings)
- Admin > Backup & Restore: Database restore operations are now 3x faster
- Admin > Security
    - PHP Error Display: Errors can now be hidden, displayed as messages only (new), or displayed as messages with file:line for debugging
    - Admin Error View: Allows admins to always see full errors with file:line and backtraces, even when errors are hidden from regular users
- Plugins > Developer Console > MySQL:
    - Added dual scrollbars (top/bottom) to make it easier to scroll long tables right away
    - Re-added "Records as Columns" checkbox to swap rows/columns for easier data viewing
    - Added "JSON | View" link to export results as JSON for easy copying and pasting
    - Smarter column widths based on content length
- Admin > General > Server Info > Recent Changes: Added "Remove oldest duplicates..." link to compact server change history

MINOR CHANGES
- Admin > Website Backup: Included database backup is now zipped and saved in the 'data/backups/' folder for easy access and reduced disk usage
- For Programmers
    - SmartArray & SmartString: Added orRedirect() method to redirect to a URL when missing (null or '')
    - SmartArray: Optional new SmartArrayRaw/SmartArrayHtml subclasses provide explicit typing for IDE autocomplete and static analysis
    - SmartArray: New asRaw()/asHtml() methods to switch between raw PHP values and HTML-safe SmartStrings with IDE type hints
    - CMS Core: Added requestArray() helper function to always return arrays from form inputs

BUG FIXES
- Developer Console > Shell: Fixed issue where multi-line shell commands would return errors on Linux due to carriage return characters (\r)
- Developer Console > Shell: Fixed HTML escaping issue where some command presets weren't appearing correctly
- Admin > General: Fixed issue where general.css/js wouldn't load if Website Prefix Url was set and CMS folder wasn't under it
- Admin > Website Backup: Fixed issue where compressed SQL backup files (*.sql.zip) were incorrectly included in website backups
- Admin Debug Footer: Fixed issue where files above web root displayed error message instead of relative path
- Misc code and other minor improvements
```

## 3.79 - 2025-08-26 (Developer Tools)

```text
SERVER REQUIREMENTS (Since Jun 2025): PHP 8.1+ and MySQL 5.7+ (or MariaDB 10.2+)

DEVELOPER CONSOLE ENHANCEMENTS
- All Consoles Now Include:
  - Command Memory: Opening a console automatically displays the last command/query run in that console
  - Command History: History button shows dropdown of previous commands for easy re-execution
  - Keyboard Shortcuts: Ctrl+Enter (Cmd+Enter on Mac) to execute commands without clicking Run
  - Execution Time Display: Shows how long operations take for performance monitoring
  - ACE Editor: Syntax highlighting and code editing (expanded from MySQL-only)
- MySQL Console:
  - Multi-Query Execution: Run multiple SQL statements in a single operation
  - Hide Columns: Click [×] or double-click headers to focus on relevant data
  - Expand Cells: Click expand icon or double-click cells to view full contents
  - Quick Editing: Primary keys link directly to CMS edit page for that record
  - Export to JSON: One-click export of query results for external processing
- PHP Console:
  - Isolated Output: Results render in iframe - display images, HTML, or any content type
  - Output Format: Select Content-Type header (text/plain, HTML, JSON) via dropdown
  - Timeout Control: Choose execution limits (5s-5min) to prevent runaway scripts or allow long operations
- Shell Console:
  - Directory Browser: Visual folder navigation to set working directory
  - Real-Time Output: Live updates as commands execute (on supported servers)
  - Error Detection: Errors display in red above output, no 2>&1 needed (on supported servers)

ADMIN DEBUG FOOTER ENHANCEMENTS
- Enable in Admin > General Settings to add performance metrics as HTML comments in page footer
- MySQL Query Tracking (NEW):
  - Every MySQL query displayed with execution time and source location (file:line)
  - Queries sorted slowest-first for quick bottleneck identification
  - Total MySQL query time displayed in debug header
- Server Optimizations (NEW):
  - Displays status of high-overhead features: Xdebug, OpCache, Output Buffer, MySQL persistence, MySQL General Log
  - Each setting labeled "(faster)" or "(slower)" to guide configuration decisions

MINOR CHANGES
- Admin > Server Info: Added OPcache reset functionality with continuous refresh option for clearing cached PHP files
- Database Backups: Now use consistent snapshot transactions instead of table locking for better performance and reliability
- Upload processing: Skip image-specific operations for non-image files to improve performance
- Settings file: Removed 'set_innodb_strict_mode' setting (left commented line devs can uncomment in DB::Connect() if needed)
- ACE Editor: Changed default theme from 'chrome' to 'github_light_default' for improved readability
- ACE Editor: Theme can now be customized globally via settings('advanced.aceEditorTheme') or per-textarea with data-ace-theme attribute

FOR PROGRAMMERS
- Cache class: New file-based key-value store with TTL support for caching temporary data (see /lib/Cache.php)
- CMS Internal: Added data-disable-with="Loading..." attribute to disable buttons and change their text during form submission to prevent double-clicks.

BUG FIXES
- DateTime fields: Improved error messages for invalid dates (like February 31st) to provide clearer feedback to users
- Drag sorting: Fixed issue where table headers could become sortable when tables had only one row
- Image processing: Fixed potential error with GIF transparency when color index is out of range
- Image processing: Fixed divide-by-zero error by gracefully handling missing or invalid images
- Fixed MySQL 8.0 error when error log cleanup triggered during upload removal (Error 1093: target table for update in FROM clause)
- Fixed issue that prevented CMS from running directly in web root folder (without a subfolder)
- Fixed issue where web root detection didn't always work when using /~user/ alias urls
- Fixed form controls (checkboxes, radio buttons) showing OS accent colors in Chrome/Edge 137+
- Fixed browser caching issue where deleted and re-uploaded images with identical filenames would show old cached versions in admin interface
- Misc code and other minor improvements
```

## 3.78 - 2025-06-19 (PHP 8.1 Required, Plugin and Debug Tools)

```text
SERVER REQUIREMENTS (Since Jun 2025): PHP 8.1+ and MySQL 5.7+ (or MariaDB 10.2+)

IMPORTANT: PHP 8.1 NOW REQUIRED
- PHP 8.1+ is now required (PHP 8.0 reached end-of-life in Dec 2023 and no longer receives security updates)
- Upgrading provides ongoing security patches and improved performance

NEW FEATURES
- Admin > General Settings: Added "Admin Debug Mode" toggle for development diagnostics
- Plugins > Disable Plugins: New toggle switch to temporarily disable all plugins for troubleshooting
- Enhanced Debug Footer: Performance monitoring for developers
    - Displays execution time, memory usage, and per-plugin hook performance metrics
    - Shows time spent in each plugin hook to identify bottlenecks
    - Lists all available plugin hooks on current page
    - Works in both admin interface and frontend pages

MINOR CHANGES
  - Developer Console: Long data values now scroll within 75px containers for better readability
  - Source Files: Converted all line endings from Windows (CRLF) to Unix (LF) format

FOR PROGRAMMERS
  - Server::pathToUrl(): Converts absolute file paths to web URLs, with optional ?t=timestamp for cache-busting
  - adminUI(): New BUTTONS_HEADER and BUTTONS_FOOTER arrays for positioning action buttons above or below content
  - adminUI(): Button definitions now accept 'rawHtml' => '<custom html>' for complex button layouts
  - adminUI_toggleSwitch(): Creates Bootstrap-style toggle switches for binary settings in admin forms
  - PLUGIN SYSTEM IMPROVEMENTS
      - Modernized Plugin API with 33% performance improvement
          - New method names (old methods still work):
              - Plugin::on() replaces addAction()/addFilter()
              - Plugin::action() replaces doAction()
              - Plugin::filter() replaces applyFilters()
          - Full backward compatibility - existing plugins work unchanged
      - Added support for PHP 8.1 first-class callables
          - Traditional: pluginAction_addHandler('functionName', 'admins')
          - Modern: pluginAction_addHandler(functionName(...), 'admins')

BUG FIXES
- formatBytes(): Fixed inconsistent decimal display and missing thousands separators in file sizes
- Database Editor: Fixed menu cache not updating after manually creating schema tables
- Admin > Server Info: Improved display of very long open_basedir paths with proper line breaks
- Field Editor: Fixed default values incorrectly showing for blank upload info fields
- Related Records: Fixed colspan issue in "No records found" messages
- Admin > Server Info: Fixed error when php_ini_loaded_file() returns false
- Misc code and other minor improvements
```

## 3.77 - 2025-06-01 (CRITICAL UPDATE: Upload Fixes)

```text
SERVER REQUIREMENTS (Since Dec 2023): PHP 8.0+ and MySQL 5.7+ (or MariaDB 10.2+)

CRITICAL UPDATES
- Orphan Upload Fix (v3.67-3.74)
    - In v3.67-3.74, uploads in single-record sections weren't permanently linked to their parent record
    - Affected uploads became orphaned, making them eligible for automatic cleanup (deletion) 24 hours later when another upload was added
    - This only impacted sites using single-record sections with upload fields that received uploads while running v3.67-3.74
    - The issue was resolved by unrelated improvements introduced in v3.75 (released December 10, 2024)
    - Upgrading to v3.77+ will automatically reconnect any orphaned uploads remaining in the database
    - Added additional safeguards against single-record upload orphaning
- WYSIWYG Upload Content Loss (v3.75-3.76)
    - In v3.75-3.76, uploading files via WYSIWYG editors temporarily replaced the field's content with upload counts in MySQL
    - WYSIWYG content could be lost if the record was not saved after uploading a file (e.g., if the user navigated away)
    - This only affected WYSIWYG fields that already had uploads associated with them
    - Upgrading to v3.77+ resolves this issue

NEW FEATURES
- Admin > Backup & Restore:
    - Added ZIP compression support for manually created database backups and restores
    - Added support for restoring from MySQL/MariaDB engines with previously incompatible collation values (sorting)
    - Added "Zip uncompressed backups" link to compress existing .sql.php backup files to save disk space

MINOR CHANGES
- Security Hardening: Passwords with null bytes are now blocked to align with PHP's bcrypt password patch (CVE-2024-3096)
    Note: This is a preventative security best-practices measure only - no existing vulnerability
- CMS .htaccess: Added *.tmp and *.temp to blocked file extensions to prevent access to temporary files

BUG FIXES
- CMS Record Add/Edit: Improved errors for when a field can't display (due to SQL errors, etc.) and added "edit field" link
- Viewers: Fixed "Table doesn't exist" error when the following setting was enabled: Database > Viewers Tab:
    Disable Accounts: [X] Hide records that are "Created By" a user who is: deleted, disabled, or expiredDisable Accounts" is enabled
- searchMultipleTables() - Fixed "Warning: A non-numeric value encountered" error when numeric values provided as text strings
- getCategories() - Fixed issue where "selectedCategoryNum" used the wrong category num in preview mode
- Developer Log: Fixed issue that caused dates to be displayed as "never" instead of the actual date the error was logged
- Misc code and other minor improvements
```

## 3.76 - 2025-05-01 (Performance Optimizations)

```text
SERVER REQUIREMENTS (Since Dec 2023): PHP 8.0+ and MySQL 5.7+ (or MariaDB 10.2+)

PERFORMANCE OPTIMIZATIONS
- CMS Speed: Core CMS system loads in less than 1/100th of a second (faster than you can blink!)
- CMS Fonts: Removed old font formats and switched to faster modern ones
- Schema Files: Now load faster and formatted for easier editing (field order is now implicit for cleaner diffs)
- Plugin Hooks: Unused plugin hooks are skipped to save time
- Menu Caching: Menu data is now cached and updated on database changes instead of being rebuilt on each page load
- Database Indexes: Added indexes for dragSortOrder and commonly referenced fields
- Internal Caching: Frequently called functions now cache their results instead of recalculating them
- Autoload Speed: Optimized autoloader and manually loading essential files for faster startup

BACKWARDS INCOMPATIBLE CHANGES
- Old .ini.php schema files are automatically converted to .schema.php; if you rely on direct reads/writes of `.ini.php`
  please update your code. Internal CMS functions automatically adapt to the new format.
- Plugin /language/ folders are no longer supported, use main language file for translations instead (much faster)

FOR PROGRAMMERS
- Settings _dotEnvPath key introduced for optionally storing DB and Mail credentials in .env.php file outside of web root
- Upgraded Dependencies: Guzzle, PHPMailer, Firebase/JWT, OAuth2 libraries, etc. to latest versions
- SmartArray: Additional methods (getRawValue, contains, each, smartMap, or404, orDie, orThrow) and reorganized defaults
- SmartString: Additional methods (getRawValue, rawHtml, or404, orDie, orThrow, andPrefix) and reorganized defaults
- ZenDB: Additional methods: DB::likeContains(), likeContainsTSV(), likeStartsWith(), likeEndsWith() for simplified SQL pattern searches
- CMS: Added CMS::log($message) function for logging messages to the developer log - also accepts arrays and objects
- Programmers: Added new plugin action: plugin_menu_init
- Some older method aliases are deprecated with fallback calls

BUG FIXES
- Uploads: Fixed issue where multiple new uploads with info fields only showed edit form for the first upload
- Misc code and other minor improvements
```

## 3.75 - 2024-12-10 (DB Performance and Debug Footers)

```text
SERVER REQUIREMENTS (Since Dec 2023): PHP 8.0+ and MySQL 5.7+ (or MariaDB 10.2+)

NEW FEATURES
- Uploads Table: Optimized database and added indexes for faster performance (up to 10x faster for large databases)
- Debug Footers: Added admin debug footers (HTML comments with page/system info for troubleshooting)
    - Frontend: Add ?__debug to URL to see exec time, memory usage, and included files
    - CMS Admin: View source to see loaded menu files and plugin hooks available on any page

MINOR CHANGES
- Database Editor UI: Add colored labels for MySQL Type column and display non-utf8mb4 charsets (if present)
- Admin > General > Timezones: Current timezones are now highlighted in dropdown
- Upload fields: Columns now store a count of the uploads (for database queries)

BUG FIXES
- PHP 8.4 compatibility fixes
- Database Editor: Added option to bypass errors when unable to automatically apply schema updates
- Single Record Menus: Fixed issue where previous uploads weren't showing up in upload browse list
- Preview: Fixed issue where preview wouldn't open if record didn't contain a wysiwyg field
- Minor UI fixes for field and label spacing and alignment
- Misc code and other minor improvements

FOR PROGRAMMERS
- PHP Compatibility: Added backward-compatible polyfill functions for PHP 8.1-8.4, allowing usage regardless of the current PHP version
- New functions: Added utility functions: explodeTSV(), implodeTSV() and inTSV() for parsing multi-value list field values
- ZenDB: Results are returned as SmartArrays and SmartStrings for advanced array and string manipulation
- ZenDB: Added :: as an alternative alias for inserting table prefixes
- ZenDB: New $results->load('field') method loads records for uploads, createdByUserNum, and other list fields

FOR PROGRAMMERS: **BACKWARDS INCOMPATIBLE CHANGES**
- Note: This only applies to developers who have written custom PHP code using the following features:
- SmartArray: Values now remain as raw values by default (previously auto-converted to SmartStrings)
  - To update code: Replace SmartArray::new() with SmartArray::newSS() to maintain previous behavior
- ZenDB: Some method names have been updated (old names still work but will be removed in a future release)
  - Enable: Admin > Security > Developer Warnings, and monitor Developer Log for deprecation warnings (silently logged)
```

## 3.74 - 2024-10-31 (Maintenance Release)

```text
SERVER REQUIREMENTS (Since Dec 2023): PHP 8.0+ and MySQL 5.7+ (or MariaDB 10.2+)

MINOR CHANGES
- Accounts Menu: Password fields now show ********* instead of a blank to indicate a password exists
- CMS .htaccess: Improved <FilesMatch> regex to proactively block more types of common sensitive files (*.bak, .env, etc)
- SSL Certificates: Updated CA Root Certificates in vendor/composer/ca-bundle/res/cacert.pem
- Added new SmartArray class for advanced array manipulation and formatting (beta)

BUG FIXES
- Upload Modify: Fixed "Requested key 'uploadNums' returned an unexpected array" error
- Website Membership: Fixed reset password error "_generatePasswordResetCode: User ### not found!" with non "accounts" tables
- Improved MySQL error handling and display messages for invalid columns
- Misc code and other minor improvements
```

## 3.73 - 2024-09-30 (Admin: Login As User)

```text
SERVER REQUIREMENTS: PHP 8.0+ and MySQL 5.7+ (or MariaDB 10.2+)

NEW FEATURES
- Added "Login As User" under Accounts > Advanced Commands for admin troubleshooting and support
- Added "Login As User (Website)" for frontend website access (when using Website Membership plugin)
- Developer Log: Added "Latest Error" view for quickly reloading the most recent error when debugging

MINOR CHANGES
- All Menus: "Advanced Commands..." dropdown is now hidden if it has no options
- Database Editor: "Add Field" buttons are now hidden for link and menu group menu types that don't support fields
- Admin > Security > Audit Log: Usernames are now displayed on list page for all login attempts
- Admin > Security > Audit Log: Added detail column to list page with error details and links to affected records
- Programmers: mysql_where() - Added support for NULL value comparisons in criteria array
- Programmers: isValidEmail() - Allow leading and trailing spaces in email addresses
- Programmers: getRecords() - Added useIndex option to specify MySQL index hints
- Programmers: getRecords() - Added selectExpr option for overriding SELECT expressions
- Programmers: DB::isConnected() now supports optional parameter to verify active connection via mysqli ping

BUG FIXES
- Upload Lists: Fixed issue that prevents drag sorting on touch devices such as iPads
- loadINI: Fixed issue where loadINI() would return an error when loading legacy .ini format schema files
- Category Menus: Fixed issue where older category menus didn't allow NULL values and returned error
- Database Editor: Fixed "Undefined array key" warning when saving a menu group section
- Updated DBException() to verify connection before loading admin status for error details
- Fixed issue that prevented plugin list from loading when Cloudflare Rocket Loader was being used
- Misc code and other minor improvements
```

## 3.72 - 2024-09-16 (Multi Field Sorting, Admin Shortcuts, and Developer Console Updates)

```text
SERVER REQUIREMENTS: PHP 8.0+ and MySQL 5.7+ (or MariaDB 10.2+)

NEW FEATURES
- Database > Field Editor: Multi-field drag sorting is now supported for quickly re-ordering multiple fields
- Admin Shortcut Icons: Icons now display beside page headings on hover for admins (can be disabled in settings)
- Security: Passwords are now encrypted using Bcrypt for improved security (existing passwords are updated on login)
- Developer Console: Code window now auto-expands when typing many lines of code
- Developer Console: Clicking on admin shortcuts for a table now displays the first 20 table records on click
- Developer Console: Spacing chars (\r, \n, \t, null, unicode spaces) now displayed as symbols for easier debugging
- SmartString: Added new SmartString class for advanced string manipulation and formatting
- Major Code Updates: We've rewritten large amounts of the codebase to be more modern and efficient

MINOR CHANGES
- Database Editor: Menu names and mysql tables now link on hover to menu editors and developer console
- Security Checks: External referers/links warnings now allow users to click to continue if they trust the link
- Menu Icons: Added or updated default menu icons for Accounts and Media menus
- Composer files are now bundled as composer.json.default and composer.lock.default to prevent unintended overwrites
- SSL Certificates: Updated cacert.pem to be loaded via composer/ca-bundle, so it can be automatically updated
- Settings: settings file is now automatically created on install and not included in distribution zip
- ZenDB: Renamed some properties and methods for clarity and consistency, see $obj->help() for info (old names still work)
- ZenDB: Added Field methods: value, int, string, bool, dateFormat, numberFormat, stripTags, trim, nl2br, noEncode
- ZenDB: Added new ResultSet/Row methods: exists, isEmpty

ZenDB Backwards Incompatible Changes
- Note: These changes only impact early adopters who have written custom code using ZenDB, contact us if needed for support making updates
- Queries: Exceptions are now thrown for all MySQL errors, e.g., Error: MySQL Error(1064) ... in [file] on [line]
- Queries: orThrow method is now ignored, use try/catch blocks to catch exceptions
- ResultSet: The ->toArray() function now returns original values instead of HTML-encoded values
- Row class: Warnings are now output when you access undefined columns, e.g., Warning: Undefined column $row->name2 in [file] on [line]
- Field class: Encoding methods (htmlEncode, urlEncode, jsEncode) now return strings directly and must be last in method chains

BUG FIXES
- Database > Field Editor: "Insert Field Here" now adds fields in the correct position
- Field Editor > List: "List options from database" now remembers the previously selected label field
- Developer Console: Fixed issues where selected MySQL column from pulldown wasn't adding it to the query
- Email Templates: Fixed issue where email templates would redirect back to edit page after saving
- Misc code and other minor improvements
```

## 3.71 - 2024-06-14 (Help Tooltips & Upload Features)

```text
SERVER REQUIREMENTS: PHP 8.0+ and MySQL 5.7+ (or MariaDB 10.2+)

NEW FEATURES
- Help Tooltips: You can now add (?) help icon tooltips to field labels in the Field Editor
- Upload Metadata: Added support for text boxes and required fields for upload info fields

MINOR CHANGES & BUG FIXES
- Backup: Added code to skip non-readable files and dirs
- Cookies: Regenerate cookie names to force the use of new cookie settings (will require re-login)
- Cookies: Limited max cookie age to one year for better compatibility with modern browsers and RFC 6265bis
- Cookies: Fixed issue that could cause multiple login cookies to be sent
- Checkbox CSS: Reverted checkbox styling to previous settings as per user feedback
- Backup: Backup size estimation now stops after 6 seconds for servers with many files
- ZenDB: Added $results->map() and $collection->implode() to simplify common HTML generation tasks
- Misc code and other minor improvements
```

## 3.70 - 2024-06-03 (Mail Updates)

```text
SERVER REQUIREMENTS: PHP 8.0+ and MySQL 5.7+ (or MariaDB 10.2+)

NEW FEATURES
- Email Settings: Added "Test" button to send a test email and show mail server debug info
- Email Settings: Added links for testing email deliverability: SPF, DKIM, DMARC and blacklists
- Email Settings: Added support for sending mail via Google with OAuth2
- New CMS API: Initially being used for OAuth2 mail support, will be expanded in future versions
- Developer Console: We now use inline Ace code editor for PHP and SQL content
- Database Editor > Menu Icons: Bootstrap Icons are now supported: https://icons.getbootstrap.com/

MINOR CHANGES & BUG FIXES
- Sessions: Resolved issue that caused sessions to sometimes expire prematurely with CSRF errors
- SQL Numeric Columns: Saving blank values now saves NULL instead of 0 if numeric columns allow null
- Website Backup: Improved support for downloading very large backups without memory issues
- Website Backup: dot folders (.git, .cache, etc.) are now excluded from backups
- Website Backup: "Code Only" backups now exclude /vendor/ folder
- Settings File: Moved mail related settings under 'mail' key in settings.ini.php
- Sessions: Fixed issue where changing timezone could cause sessions to expire prematurely
- Sessions: Unique session cookie names are now generated for each CMS installation
- Database Editor > List Fields (options from database): Recommended value/label columns are preselected
- Database Editor > List Fields (options from MySQL): Added :_ placeholder for inserting table prefix
- Database Editor: Primary key 'num' can now be named 'id' for better compatibility with other systems
- Database Editor > Related Records: Default options now just work if you name your foreign keys 'tableName_primaryKey'
  - Examples: article_num or news_id
- Related Records > Create button: Now passes tableName_primaryKey for populating new records, e.g.: news_id = 123
- Programmers: Added case-insensitive utility functions: stri_starts_with, stri_ends_with, stri_contains
- Programmers: Added new plugin action: cron_postDispatch
- Security: New setting in /data/settings file: security.cookieSameSite to set SameSite cookie attribute (default: Lax)
- Improved path detection for web root and PHP binary
- Misc code and other minor improvements
```

## 3.69 - 2024-04-29 (Website Backup)

```text
SERVER REQUIREMENTS: PHP 8.0+ and MySQL 5.7+ (or MariaDB 10.2+)

NEW FEATURES
- Website Backup: New feature to back up your entire website, including files and database (under: Admin > Backup)

MINOR CHANGES & BUG FIXES
- Database Backups: Added READ LOCK to prevent changes during backup on supporting servers
- Fixed error caused when recreating sections without a primary key column
- Fixed error caused when trying to set timezone further ahead than session expiry timeout
- Added improved error reporting and instructions when Composer dependencies are not installed
- Misc code and other minor improvements
```

## 3.68 - 2024-04-18 (Maintenance Release)

```text
SERVER REQUIREMENTS: PHP 8.0+ and MySQL 5.7+ (or MariaDB 10.2+)

MINOR CHANGES & BUG FIXES
- DragSortOrder: Fixed issue where drag sorting wasn't getting set correctly or was getting reset on modify
- Admin > Server Info > Disk Space Used: Graph no longer shows in red if >1GB is free, even if disk is 90% full
- Install: Fixed error when database hostname couldn't be resolved
- Fixed error caused when url request names are numeric, e.g. ?123 or ?456=value
- getRecords: Fixed issue where record count code could sometimes return an error when no records are found
- Settings file: Removed undocumented "mysql:hostname" key options, use settings.hostname.php instead
- Server config files: php.ini, .user.ini, .htaccess
  - Increased upload limits to 200M, enable errors for parse errors, disabled gzip compression for CMS pages
- Misc code and other minor improvements
```

## 3.67 - 2024-04-12 (MySQL Sessions)

```text
SERVER REQUIREMENTS: PHP 8.0+ and MySQL 5.7+ (or MariaDB 10.2+)

NEW FEATURES
- Field Editor: Added "Use Code Editor" option for textboxes to edit content with code formatting and highlighting
- Database Editor: Separator fields now use inline Ace HTML/PHP editor for HTML content
- Database Editor: Upload fields have a new option to add new uploads at the top or bottom of the list
- Live SQL Monitor: Added keyword searches and filter buttons for easier query monitoring
- Database > Quick Add Fields: Added "Field Position" option to insert fields at top or bottom of table
- Admin > General Settings: Reorganized and improved the layout of settings for better usability
- CMS Internals: PHP Sessions are now stored in MySQL instead of the filesystem for improved security and performance

MINOR CHANGES & BUG FIXES
- Admin > General Settings > Advanced: "session.cookie_domain" converted to pulldown with valid options
- Uploads: Display helpful message when uploads exceed PHP 'post_max_size' limit (in php.ini)
- Uploads: Improved SVG detection to prevent false positives on non-SVG files
- Checkbox: Fixed SQL error for new checkboxes with both "Unchecked" and "Update all records with this value" selected
- Database Editor: Fixed issue where "Add Field Here" added field in the wrong position
- Install: Build number in settings file now updates on each install
- Viewers: Fixed MySQL Error "Column in order clause is ambiguous" when using getRecords and left joins
- Settings: Added "set_innodb_strict_mode" to settings.ini.php to set/unset/ignore innodb_strict_mode setting as needed
- Developer Log: Added message when "display_errors" is disabled to help developers find error logs and debug issues
- Removed: Admin > General Settings > Advanced: "Use Datepicker" setting removed (now enabled by default)
- Removed: Admin > General Settings > Advanced: "session.save_path" setting removed as it's no longer needed with MySQL sessions
- Removed: Admin > General Settings > Advanced: "Disable HTML5 Uploader" setting removed (not required and rarely used)
- Removed: Viewers > Turbo Cache: Removed old "Turbo Cache" option that is seldom used and not optimized for modern servers
- Misc code and other minor improvements
```

## 3.66 - 2024-03-21 (Admin Shortcuts & Developer Console)

```text
SERVER REQUIREMENTS: PHP 8.0+ and MySQL 5.7+ (or MariaDB 10.2+)

NEW FEATURES
- Admin Shortcut Icons: Shortcut menu icons allow quick access to table editor for admins (can be disabled in settings)
- Developer Console: Now included by default, allows developers to run MySQL queries, shell commands and PHP code

MINOR CHANGES
- Section Editors > Menu Icon: Latest Font Awesome icons can now be used (preview widget and search link updated)
- Database Editor: Code Generator & Editor buttons can be middle-clicked to open in new tab (buttons are now links)
- Admin > General: Re-organized settings for easier access

BUG FIXES
- Error logging: Caught exceptions are now displayed with the correct file and line number
- Field Editor: Fixed issue where insert field icon wasn't showing when using Font Awesome Pro
- Uploads Sorting: Fixed issue where drag sort icon wasn't displaying
- Database Editor > "Input Type Hidden" fields: Fixed issue where updated field issue wasn't saving
- List Fields: Fixed issue where multi-value lists with no selections saved "\t\t" instead of an empty field
- Database Editor: num fields can now be saved in field editor (previously output an error)
- Database Editor: Fixed double encoding of displayed MySQL column types in field editor
- Increase default size of image preview thumbnails and added custom css options in custom.css.readme
- Wysiwyg now outputs <br> instead of <br/>, added element_format: 'html', in /lib/wysiwyg.php
- Email Templates and Media Library schemas now maintain modified label text when upgrading
- Added support for servers without mysqlnd (MySQL Native Driver) installed
- Misc code and other minor improvements
```

## 3.65 - 2024-02-09 (New Advanced Field Types)

```text
SERVER REQUIREMENTS: PHP 8.0+ and MySQL 5.7+ (or MariaDB 10.2+)

UPGRADING
- Note: If you added /lib/wysiwyg_custom.php, you'll need to re-create it from wysiwyg.php and re-apply your customizations

NEW FEATURES
- New Field Type: "Generated Columns" let you create virtual columns that are calculated from other fields in the same row
- New Field Type: "Foreign Keys" for relational links between records, ensuring data integrity and preventing orphan records
- Live SQL Monitor: Monitor SQL queries in realtime, found under: Admin > General > Server Info > Database Server
- Cloud Mode: Reduced CMS codebase by 10 megs and over 200 files by switching to CDNs for common library delivery
- Offline Mode: Added support for new plugin with all CDN files bundled for offline use
- Setup > Database Editor > Table Editor: Added "MySQL Source" tab for referencing MySQL table definitions

MINOR CHANGES
- Session Names: Cookie name is now set under: Admin > General > Advanced
- ZenDB: Added $results->row($pos) to get a row based on its position, e.g. $firstRow = $results->row(0)
- ZenDB: Added $results->col($nameOrPos) to get a list of column values by name or position
- ZenDB: Added $row->col($nameOrPos) to get single row column value by name or position
- ZenDB: Added $row->isFirst, $row->isLast
- ZenDB: Added $field->toString() to force a string representation of a field value
- ZenDB: Added DBException class for displaying standardized error messages
- ZenDB: Added DB::query()->orThrow($message) chainable method to throw exceptions with a custom error message
- ZenDB: Added DB::config('useSmartJoins') option for disabling smart join functionality
- Upgraded PHP Mailer from v6.8.1 to v6.9.1

REMOVED FEATURES
- Removed experimental ViewerAPI code (not updated or available through CMS interface since 2017)
- Removed demo mode: It took significant resources to maintain and was not widely used (previous versions can still be used for demo sites)
- Removed bundled libraries: Now loaded via CDNs and available in Offline Mode plugin
- Removed feature that disabled autocomplete for browsers that ignore HTML5 autocomplete standard (as it no longer works)

BUG FIXES
- Database Tables: Convert all tables to ROW_FORMAT=DYNAMIC if not already, to avoid "Row size too large" errors with InnoDB
- Misc code and other minor improvements
```

## 3.64 - 2023-12-08 (MySQL 5.7 Required)

```text
SERVER REQUIREMENTS: PHP 8.0+ and MySQL 5.7+ (or MariaDB 10.2+)

*** NEW DATABASE REQUIREMENTS
- This version now requires: MySQL 5.7.32+ or MariaDB 10.2+ (increased from MySQL 5.5+)
- Please check with your hosting provider to ensure you have these installed BEFORE upgrading

MINOR CHANGES
- Admin Menu > Security: Added option to ignore PHP development warnings (E_STRICT, E_DEPRECATED)
- Admin Menu > Server Info: Display PHP Caching Modules to help debug caching issues
- Admin Menu > Server Info: Display CMS Folder and chroot status (to help debug filesystem issues)
- Section Editors: Renamed "Section Editors" to "Database Editor" in CMS Setup menu
- Database: Newly created fields have default values in MySQL now so values don't have to be specified on INSERT
- Database: New createdDate and updatedDate fields now default to current datetime (not 0000-00-00 00:00:00)
- Database: "MySQL Type" is now displayed in its own column under: Admin > Database

ZenDB Improvements
- ZenDB: Added DB::identifier() for `quoting` and escaping MySQL identifiers such as table and column names
- ZenDB: Added $row->toArray() to get an array structure of HTML-encoded values
- ZenDB: Added $resultSet->toArray() to get an array structure of HTML-encoded values
- ZenDB: Added $resultSet->getColumn() to get values from a single column
- ZenDB: Added $resultSet->indexBy() for a column to record map, e.g. $emailToRecord = $resultSet->indexBy('email')
- ZenDB: Added $resultSet->groupBy() for a nested column to record map, e.g. $cityToUsers = $resultSet->groupBy('city')
- ZenDB: Brackets and "get" prefix are now optional for chainable methods, e.g. ->getValues() can be called as ->values

BUG FIXES & Minor Changes
- PHP 8.2 compatibility fixes
- Install: Fixed issue where restoring from backup on installation required new admin account info to be entered
- MySQL 8.0: Fixed error when SET innodb_strict_mode was called without SESSION_VARIABLES_ADMIN access
- Error Logging: Improved how error logging catches and logs fatal errors that halt script execution
- View Menus & Tab Groups: Fixed issue where first tab in a tab group wouldn't display correctly
- View Menus & Tab Groups: Fixed issue where upload lists wouldn't automatically resize on tab switch
- View Menus: Fixed issue where non-displaying fields with internal category menu fields were incorrectly showing
- View Menus > Advanced Commands: Resolved double HTML-encoding issue that caused actions to not function correctly
- Admin > General: Fixed open_basedir warning for fileinode()
- Misc code and other minor improvements
```

## 3.63 - 2023-11-07 (ZenDB Database Library)

```text
SERVER REQUIREMENTS: PHP 8.0+ and MySQL 5.5+

NEW FEATURES
- ZenDB Database Library - Added new next-generation database library for improved performance and security

MINOR CHANGES & BUG FIXES
- Email Templates: Email templates can now include attachments
- Developer Log: Replaced "Backtrace" with sequential "Call Stack" to make debugging faster and easier
- Hide PHP Errors: Now only applies to web requests and displays full errors for cronjobs and logged-in admins
- showme() no longer outputs HTML tags when Content-type is "text/plain" (for debugging)
- Security: Automatically remove X-Powered-By: PHP/x.x header to prevent information disclosure
- Programmers: Added new plugin filter 'headers' for adding or modifying headers sent to the browser
- Misc code and other minor improvements
```

## 3.62 - 2023-10-12 (Improved Section Editor Sorting and New Mailer)

```text
SERVER REQUIREMENTS: PHP 8.0+ and MySQL 5.5+

NEW FEATURES
- Section Editors: Multi-record drag sorting is now supported for quickly re-ordering tables
- Sending Mail: Switched to PHP Mailer v6.8.1 (instead of Swift Mailer)

MINOR CHANGES & BUG FIXES
- Debugging Info: Added additional .htaccess check for mod_security to help identify server restrictions
- Code Cleanup: Removed Suhosin detection and workarounds, as they're no longer widely used
- Code Generator: Resolved error: Undefined array key "function"
- Misc code and other minor improvements
```

## 3.61 - 2023-09-02 (Maintenance Release)

```text
SERVER REQUIREMENTS: PHP 8.0+ and MySQL 5.5+

MINOR CHANGES
- CMS Record List: Record lists now show in stacked format for small screens (<768px) - see /3rdParty/clipone/css/main-small.css
- Developer Log: Filepath report now summarizes errors by line number and provides a "clear" link
- Server Info: "Admin > General > Server" now displays server uptime as days since "Last Rebooted"
- CMS Setup > Section Editors: Table row count and disk size now displayed as columns
- CMS Record List: You can now shift-click to select a range of checkboxes
- Permalinks Plugin: searchMultipleTables() now returns a permalink field if it's set (requires Permalinks v1.11)
- Programmers: New function: isMac() to detect macOS servers
- Programmers: New functions: errorlog_lastError() & error_get_last_message() for getting last error message
- Programmers: Added data-label="column title" to each <td> in CMS record lists
- Added no-cache headers to CMS pages to prevent caching
- Menus: Renamed "Background Tasks" to "Scheduled Tasks"

BUG FIXES
- Maintenance: Removed legacy MySQL library support (mysqli used since PHP 7)
- Maintenance: Replaced $php_errormsg references (not supported in PHP 8)
- Admin > General: Fixed open_basedir warnings on some servers
- CMS Record Lists: Fixed drag sorting for iPads
- Cron: Updated old references to `function` column to `functionName` (previous is now MySQL reserved keyword)
- Misc code and other minor improvements
```

## 3.60 - 2023-07-12 (Enhanced Server Management & Error Tracking)

```text
SERVER REQUIREMENTS: PHP 8.0+ and MySQL 5.5+

NEW FEATURES
- Server Info: "Admin > General > Server" now shows some additional details about the current server
- Server Changes: "Admin > General > Server" now shows change history for server components (PHP, etc.)
- Developer Log: New "Filepath Report" groups errors by filepath for easier debugging
- Developer Log: Improved detection of source filepath and line num of errors
- Developers: Added shellCommand() function to try various PHP shell execution methods and/or fail gracefully

BUG FIXES
- Error reporting: Fixed issue where @ silenced variables will still return errors
- Default Data Files: Updated defaults to: ENGINE=InnoDB CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
- mysql_escape now properly escapes backslashes ("\") so they match in searches
- Misc code and other minor improvements
```

## 3.59 - 2023-06-02 (PHP 8 now required)

```text
SERVER REQUIREMENTS: PHP 8.0+ and MySQL 5.5+

MINOR CHANGES
- Server Info: "Admin > General > Server" has been updated to display more info about server
- Server Info: "Admin > General > Server" now provides links for viewing MySQL status and variables
- Backups: CMS Backups are now created as temp files and renamed on completion to prevent partial backups on error
- Translations: Added some additional text to the translation system
- Viewers: date searches now work with special createdDate and updatedDate fields
- Languages: Made some additional text translatable

BUG FIXES & CODE UPDATES
- MySQL 8 Support: Renamed _cron_log table column "function" to "functionName" (reserved name)
- Database: Fixed bug where MariaDB 'null' defaults in backups couldn't be restored in MySQL - https://jira.mariadb.org/browse/MDEV-13132
- Swift Mailer: Fixed some additional PHP 8.x warnings and errors
- Fixed minor bug in SVG detection causing false positives in non-SVG images
- Developer Log: Removed Symbol Table as PHP 8 set_error_handler() function no longer supports it
- Libraries: Updated HTML Purifier from 4.14 to 4.15
- Remove /3rdParty/PHP_Compat/ PHP compatibility libraries that aren't required with PHP 8
- Prevented "Erase" button from appearing on Single Record Sections where it's not functional
- Updated CA Root Certificates in /3rdParty/cacert.pem - used by curl_ functions
- Additional PHP 8.x support fixes
- Misc code and other minor improvements
```

## 3.58 - 2023-03-17 (Maintenance Release)

```text
SERVER REQUIREMENTS: PHP 7.3+ and MySQL 5.5+

MINOR CHANGES
- Security: Added .htaccess code to prevent it from being loaded in a frame (to prevent clickjacking)
- Developer Log: Optimized memory usage to prevent memory limit errors when listing many error records
- Performance: Optimized getRecords() to load results faster in many cases (by replacing SQL_CALC_FOUND_ROWS)
- Programmers: getEvalOutput() now returns errors instead of halting execution.  See function header for details

BUG FIXES
- Fixed PHP 8 transparent image error that returned imagecolorsforindex(): Argument #2 ($color) is out of range
- Added workaround for Maria 10.5.16 where COLUMN_DEFAULT of NULL is instead of an empty string for text columns
- Separator fields: Fixed PHP 8.2 error: Deprecated: Creation of dynamic property SeparatorField::$order is deprecated
- Additional PHP 8.x support fixes
- Misc code and other minor improvements
```

## 3.57 - 2022-09-26 (Maintenance Release)

```text
SERVER REQUIREMENTS: PHP 7.3+ and MySQL 5.5+

MINOR CHANGES
- Restoring databases on install now uses incremental restore to support large backups

BUG FIXES
- Additional PHP 8.1 support fixes
- Patched issue where emails would sometimes be received as raw HTML with PHP 8
- Fixed issue where cms admin searches for zero would be ignored
- Misc code, security and other minor improvements
```

## 3.56 - 2022-03-22 (PHP 8.1 Support)

```text
SERVER REQUIREMENTS: PHP 7.3+ and MySQL 5.5+
- NOTE: Some plugins may need to be updated when upgrading from v2.xx

NEW FEATURES
- PHP 8.1 Support: Updates to support PHP 8.1
- License updates: Removed license key requirements for white-label branding
- WebP Support: Added default plugin for converting media files to webp

MINOR CHANGES
- License: Updated license agreement to remove references to registration and license keys
- Updated jQuery to 3.6.0

BUG FIXES
- Misc media library bug fixes
- Misc code and other minor improvements
```

## 3.55 - 2021-11-10 (PHP 8 Support)

```text
SERVER REQUIREMENTS: PHP 7.3+ and MySQL 5.5+
- NOTE: Some plugins may need to be updated when upgrading from v2.xx

NEW FEATURES
- PHP 8 Support: Updates to support PHP 8
- WebP Support: Added option to automatically convert uploads to webp format.
- Media Library: WYSIWYG media files can now be updated via media library (images must be the same size)
- Media Library: Added paging to media lists
- Media Library: Added multi-file uploader to the media library

MINOR CHANGES
- Plugin System: Added hooks for: list_postListTable_inner

BUG FIXES
- Fixed issue where MySQL timezone wasn't being correctly set
- Fixed issue where converting mysql localhost hostname to 127.0.0.1 prevented connections on some servers
- Fixed issue where incorrect warning was displayed about version of MariaDB being too old
- Fixed issue where media library wouldn't if there was more than one image field on a page
- Fixed error when saving category records
- Misc Code and other minor improvements.
```

## 3.54 - 2020-10-29 (Media Library Beta)

```text
SERVER REQUIREMENTS
- This software version REQUIRES: PHP 7.2+ and MySQL 5.5+
- NOTE: Some plugins may need to be updated when upgrading from v2.xx

NEW FEATURES
- Media Library (BETA): Use uploaded images in multiple sections
  You can enable this feature under: Admin > General > Advanced > Use Media Library

MINOR CHANGES
- "removeDate" special field is now ignored when left blank. **SEE UPGRADE NOTES BELOW**
- Automated schema sync now also adds missing indexes for fields that already exist (for better
  compatibility with uploading schema files edited externally)

BUG FIXES
- Fixed issue stopping 'all' search field working when section has a tab field type.
- Disable database encryption when MySQL hostname is set to "localhost"
- Update for iframe sizing in Firefox
- Code updates to add support for PHP 7.4
- Updates for MySQL 8 compatibility
- Upgraded the HTML purifier library to version 4.12.0
- Blank passwords are no longer allowed (previously only possible by erasing password with a mysql query)
- Tabs no longer appear if users do not have permission to access them
- Misc Code and other minor improvements.

REMOVEDATE UPGRADE NOTES
Prior to this version, the default behavior for removeDate was to hide a post if 
the field was blank. We've reversed this so that posts with a blank removeDate are now shown.
Before upgrading from older versions, verify that no sections are relying on the old behavior.
```

## 3.53 - 2019-08-12

```text
BUG FIXES
- Allowed editing of fields that start with an underscore.
- Fixed issue with WYSIWYG uploads when in demo mode.
- Fixed issue stopping upgrade completing successfully. 
```

## 3.52 - 2019-07-26

```text
SERVER REQUIREMENTS
- This software version REQUIRES: PHP 7.1+ and MySQL 5.5+
- NOTE: Some plugins may need to be updated when upgrading from v2.xx

NEW FEATURES
- Section Editors: Added "Insert Field Here" (+) link to allow inserting a new field beside an existing field
- Section Editors: New "Tab Group" field for organizing section editor fields
- Section Editors: New '<input type="hidden">' advanced field for inserting hidden fields in sections.
- Server Admin: Admin > General > Disk Space now has an option to show largest files (for linux servers)
- Server Admin: Admin > Background Tasks now includes setup instructions for cPanel, Plesk, Windows, and Linux
- Database: Switched default storage engine from MyISAM to InnoDB
- Field Editor: "Update all existing records" feature available when adding a new field with a default value.
- Background Tasks: New option to limit the number of entries stored in the background task log.
- Category Menus: Now possible to assign Author/Viewer access to category menu sections.
- Admin Menu: Security Settings have been moved to their own menu
- Audit Log: Now logs login events and record add/modify/delete

MINOR CHANGES
- Select upload dialog only shows matching file extensions.
- Libraries: Updated TinyMCE from v4.9.0 to v4.9.4 (Released 2019-03-20)
- Libraries: Upgraded jQuery to v3.4.1
- Section Editors: New menu groups get default table suffix of "_menugroup" for usability

BUG FIXES
- Plugins: Added fix for issue that may cause plugins to get deactivated when they're being uploaded
- Category Menu: drag-order functionality no longer dependent on "name" column.
- Misc Code and other minor improvements.
```

## 3.51 - 2019-04-11 (PHP 7 Upgrade)

```text
SERVER REQUIREMENTS
- This software version REQUIRES: PHP 7.1+ and MySQL 5.5+
- NOTE: Some plugins may need to be updated when upgrading from v2.xx

NEW FEATURES
- Server Requirements: PHP 7.1+ is now required (older versions will return an error)

BUG FIXES & MINOR CHANGES
- Upgraded to FontAwesome 5
- HTML 5 Style: Removed trailing slashes from single tags in Code Generator and CMS code
- Admin Menu: Updated admin menu warning to recommend latest supported PHP versions
- Libraries: Updated HTML Purifier from 4.9.3 to 4.10.0 (Released 2018-02-22)
- Fixed HTMLPurifier/PHP 7.2 warning: E_DEPRECATED: idn_to_ascii(): INTL_IDNA_VARIANT_2003 is deprecated
- Updated backup process to use considerably less memory
- MySQL 8 compatibility: Remove deprecated SQL mode, addressing case-sensitivity in information schema fields.
- Fix error when restoring encrypted fields to a blank database.
- Fix issue with Chrome autocomplete activating on admin pages.
- Removed unused libraries: swfObject, mobile_detect
- Misc Code and other minor improvements.

CSS UPDATES/CUSTOM THEMES
As part of the FontAwesome 5 update, some updates have been made to the base CSS theme templates included with CMSB.
If you use a custom CSS theme that is based on these theme templates, it will likely need to be updated.
Please compare to the new versions to match these changes if necessary. The specific changes are:
- The selector ".dragger, .label" (original line 17) has been changed to ".label"
- The block "ul.main-navigation-menu > li > ul > li.current > a:after { ... }" (original lines 64-71) has been fully reworked.
To see the differences compare /3rdParty/clipone/css/theme_blue.css.old with theme_blue.css

Also note that if your custom theme added any FontAwesome icons using pseudo-elements, they will also need to be updated
as per: https://fontawesome.com/how-to-use/on-the-web/advanced/css-pseudo-elements
```

## 3.50 - 2018-12-18 (Free Version)

```text
SERVER REQUIREMENTS
- This software version REQUIRES: PHP 5.6+ and MySQL 5.5+
- Future versions will require:   PHP 7.1+
- NOTE: Some plugins may need to be updated when upgrading from v2.xx

NEW FEATURES
- Free Version: Removed "Powered By" link from the footer of unlicensed versions.
  There is now no branding on generated website pages.  You can purchase a license
  if you want to private-label the CMS backend/admin program.

BUG FIXES & MINOR CHANGES
- WYSIWYG: Updated TinyMCE from v4.7.2 to v4.9.0 (Released 2018-11-27)
- WYSIWYG: Fixed issue where tinymce cache files weren't getting saved in data folder
- Improved support for automatic image orientation on upload using ImageMagick
- File Uploading: Uploader now reports mime type on forbidden file errors (for debugging)
- Prevent "Copy of" from being added to separator field labels when using Save and Copy plugin
- Misc Code and other minor improvements.
```

## 3.15 - 2018-09-17 (Maintenance Release)

```text
SERVER REQUIREMENTS
- This software version REQUIRES: PHP 5.6+ and MySQL 5.5+
- NOTE: Some plugins may need to be updated when upgrading from v2.xx

NEW FEATURES
- Section Editors: Added new field "Section Description" for HTML to be displayed below section titles.
- Usability: Uploaded jpegs are now automatically rotated as needed while being saved.

BUG FIXES & MINOR CHANGES
- Image Resizing: Updated resizing code to use less memory (resizing might be slightly slower).
- File Uploading: Updated error reporting to show more descriptive errors.
- File Uploading: Fixed bug when uploading file with no extension.
- utf8mb4 upgrading: Improved error reporting, misc improvements.
- utf8mb4 upgrading: Fixed bug when using multiple CMSB databases with same table prefix.
- Fixed javascript error on advanced filter list fields.
- Fixed broken link on Searching and Sorting tabs for multi-record sections.
- Fixed "view" pages in multi-record sections that use upload fields.
- Misc Code and other minor improvements.
```

## 3.14 - 2018-08-22 (HTML5 Multi-File Uploader)

```text
SERVER REQUIREMENTS
- This software version REQUIRES: PHP 5.6+ and MySQL 5.5+
- NOTE: Some plugins may need to be updated when upgrading from v2.xx

NEW FEATURES
- File Uploader: Implemented new HTML5 uploader for easier multi-file uploading.
- Security: Added new option under Admin > General > Security "Encrypt Database Connections" for using SSL with MySQL
- Security: Added new option in Field Editor > Advanced Options > Data Encryption - Automatically encrypt data stored in database
- Security: /data/ folder can now be stored outside of the web root.  See /data/how_to_move_data_folder.txt for details
- Backup & Restore: Restore operations are now incremental and reload the browser to avoid timeouts with large backups

BUG FIXES & MINOR CHANGES
- Email Delivery: Added tips to "Email Settings" on how to resolve delivery issues with Microsoft email services (hotmail, etc)
- Database: Fixed issue where not all fields would get converted to 4-byte UTF8 (utf8mb4)
- Field Editor: Added new 'MySQL Column Type' of MEDIUMBLOB (max: 16 megs)
- Backup Menu: Skipped tables are now listed under Backup pulldown
- Programmers: Added new plugin filters: loginExpirySeconds
- Programmers: Added utility function: makeWritable
- Misc Code and other minor improvements
```

## 3.13 - 2018-02-20 (Maintenance Release)

```text
SERVER REQUIREMENTS
- This software version REQUIRES: PHP 5.6+ and MySQL 5.5+
- NOTE: Some plugins may need to be updated when upgrading from v2.xx

BUG FIXES & MINOR CHANGES
- Usability: Admin > General > Server Info now reports which config files PHP is using (.htaccess, php.ini, etc)
- Compatibility: Removed rename_winsafe() function (not needed for modern PHP versions)
- Compatibility: Fixes PHP 7.2 error: ob_start(): Cannot use output buffering in output buffering display handlers
- Programmers: Added utility function: composerAutoload
- Misc Code and other minor improvements
```

## 3.12 - 2017-12-05 (New multi-select pillbox field)

```text
SERVER REQUIREMENTS
- This software version REQUIRES: PHP 5.6+ and MySQL 5.5+
- NOTE: Some plugins may need to be updated when upgrading from v2.xx

NEW FEATURES
- New Pillbox Field: Replaced multi-select pulldown with select2 pillbox (searchable pulldown with tags)
- Legacy MySQL Scanner: Added new plugin for detecting PHP/mysql code that needs to be updated for PHP 7
- Plugin Developers: View-source on any CMS page to see a list of all plugin hooks available to be called
- WYSIWYG: Added "Code Sample" button for showing formatted source code

BUG FIXES & MINOR CHANGES
- Programmers: Added utility function: curl_post
- Plugin System: Added hooks for: listRow_html
- Fixed issue that caused uploads and uploads paths not to display correctly (bug in endWith() function)
- WYSIWYG: The "Browse" button on the insert link popup now shows an error message if uploads aren't enabled.
- WYSIWYG: Updated TinyMCE from v4.6.0 to v4.7.2 (Released 2017-11-07)
- Misc Code and other minor improvements
```

## 3.11 - 2017-11-06 (User Requests)

```text
SERVER REQUIREMENTS
- This software version requires: PHP 5.6+ and MySQL 5.5+
- NOTE: Some plugins may need to be updated when upgrading from v2.xx

NEW FEATURES
- Unsaved changes warning: when you navigate away from an add/edit form after making changes it warns you
- Developer Email: we've added a field for this so error reports can go to a separate email and not the default site email
- Emoji Support: We've switched to 4-byte UTF8 (utf8mb4) to support storing of extended charset languages and emojis in database
- Lastpass Usability: Added workaround for issue where LastPass would automatically fill out username and password fields when modifying accounts
- Image Uploads: CMYK "print" images are now automatically converted to browser-safe RGB images on upload (instead of just showing an error)
- Email Delivery: Added tips on the bottom of the Email Settings menu on what to do when emails aren't getting delivered
- Offline Mode: Switched to storing and caching resources locally to speed up access for offline and limited internet access installations
- Server Security: Added new options for setting file permissions and umask (search 'permissions' in /data/settings file)
- Database Order: MySQL columns are now automatically reordered in database to match order shown in field list
- Clearing Task Log: Added link in header to "Clear Log" in: Admin > Background Tasks > Task Log
- Server Requirements: PHP 5.6 is now required (older versions will return an error)
- Plugin System: Added hooks for: admin_footer_preButtons

MINOR CHANGES
- Programmers: New functions: schema_isMultiValueField, listValues_pack, listValues_unpack, js_escapef
- Compatibility: Updated included "Sample Section Generator" plugin to support PHP 7 and mysqli
- Libraries: Added PHP 5.6 compatibility functions for: random_bytes, random_int
- Libraries: Updated TinyMCE from v4.6.0 to v4.6.4 (Released 2017-06-13)
- Libraries: Updated HTML Purifier from 4.7.0 to 4.9.3 (Released 2017-06-02)
- Libraries: Updated SwiftMailer from 5.4.1 to 5.4.8 (Released 2017-05-01)
- Libraries: Updated Mobile Detect from 2.5.3 to 2.8.25 (Released 2017-03-29)
- Usability: Editor fields with no size specified now default to medium size instead of small

BUG FIXES
- Related Records: Fixed issue where drag sorting wouldn't work on edit pages with multiple related records fields
- Advanced Commands: Fixed issue where Advanced Commands that didn't redirect the page would get triggered twice
- Schema Presets: Updated date fields to default to showing options for 5 years before and the current date
- Code Generator: Fixed issue where direct linking to Category Menu Generator from a non-category section caused an error
- WYSIWYG: Temporarily disabled WYSIWYG content menu as it was interfering with browser based spellcheckers
- Misc Code and other minor improvements
```

## 3.10 - 2017-06-16 (Maintenance Release)

```text
SERVER REQUIREMENTS
- This software version requires: PHP 5.6+ and MySQL 5.5+
- NOTE: Some plugins may need to be updated when upgrading from v2.xx

NEW FEATURES
- Experimental: New Code Generators and Viewers

MINOR CHANGES
- Programmers: Added utility function: mysql_do, curl_get
- Programmers: Added readme file: /how to upgrade from v3.08 (mysql to mysqli).txt

BUG FIXES
- Plugins: Fixed caching issue that caused some plugins to not install or upgrade properly
- Zend OPcache: We now call opcache_invalidate() when loading saved data files to prevent loading old cached versions
- PHP 7: Fixed error displayed on CMS view menus "Using $this when not in object context"
- Misc Code and other minor improvements
```

## 3.09 - 2017-05-08 (PHP 7 Support)

```text
SERVER REQUIREMENTS
- This software version requires: PHP 5.6+ and MySQL 5.5+
- NOTE: Some plugins may need to be updated when upgrading from v2.xx

NEW FEATURES
- Added support for PHP 7 (switched from mysql to mysqli libraries)
- MySQL Legacy Support: Can be enabled with checkbox under: Admin > General > Advanced
- MySQL Legacy Support: (automatically enabled when upgrading from earlier versions)
- WYSIWYG: Updated TinyMCE from v4.4.3 to v4.6.0 (Released 2017-05-04)
- Backup & Restore: Backup files can now be downloaded directly from the admin menu.
- Section Editors: Added more menu icons

MINOR CHANGES
- Disabled auto-capitalization and auto-complete on the username field on login page.
- MySQL reserved keywords can no longer be used as fieldnames
- Upgraded Font Awesome from 4.6.3 to 4.7.0 (more menu icons)

BUG FIXES
- Fixed TinyMCE issue where images couldn't be selected in latest Chrome browser: https://github.com/tinymce/tinymce/issues/3611
- Misc Code and other minor improvements
```

## 3.08 - 2017-02-24 (New Server Requirements)

```text
NEW SERVER REQUIREMENTS
- This software version now requires: PHP 5.6+ and MySQL 5.5+
- The following additional PHP extensions are now required: mysqli, openssl, curl
- Please check with your hosting provider to ensure you have these installed BEFORE upgrading.
- NOTE: Some plugins may need to be updated when upgrading from v2.xx

MINOR CHANGES
- Images: Resized JPEGs are now saved as progressive JPEGs so they display as they load.
- Admin Menu > Email Settings > Outgoing Mail: Added "Clear Log" option to page header to erase outgoing mail log.

BUG FIXES
- Database: Fixed MySQL 5.7 error when adding date fields: Incorrect datetime value: '0000-00-00 00:00:00'
- Database: Fixed issue where mysql locks were server wide and would slow down servers with many CMS installs
- Field Editor: Fixed error that appeared on some sections: "Notice: Undefined index: separatorHTML"
- WYSIWYG: Fixed issue with linking to a file not working if the file isn't an image.
- Misc Code and other minor improvements
```

## 3.07 - 2016-12-07 (Upgraded WYSIWYG Editor)

```text
SERVER REQUIREMENTS:
- This software version requires: PHP 5.5+ and MySQL 5.0+
- Future versions will require:   PHP 5.6+ and MySQL 5.5+ (and PHP extensions: mysqli, openssl, curl)
- NOTE: Some plugins may need to be updated when upgrading from v2.xx

NEW FEATURES
- WYSIWYG: Updated TinyMCE from v3 to v4.4.3 (Released 2016-09-01)
- WYSIWYG: NOTE: Custom wysiwyg scripts will need to be updated.  Upgrade process provides instructions.

MINOR CHANGES
- Image types: Added SVG to the list of default image types allowed and added emulated SVG thumbnails
- CMS Editors: Multi-value fields now show a warning when 1000 or more options are listed
- Field Editor: HTML Separators now support HTML in separator titles
- Field Editor: HTML Separators now show manually entered field labels in field list (for ease of use)
- Languages: Made some additional text translatable and set lang="xx" in CMS <html> tag
- Programmers: dieAsCaller() now logs error messages to Developer Log

BUG FIXES
- Category section: Fixed the issue where selecting a parent category would sometimes cause the current category branch depth to exceed the max depth
- Fixed a bug where clicking the "Go" button of the "Advanced commands" on a record list page opens a new tab
- Fixed issue where getPage() function failed on HTTP-chunked data when headers had extra whitespace
- Misc Code and other minor improvements
```

## 3.06 - 2016-08-25 (CMS Menu Icons and Thumbnail Cropping)

```text
SERVER REQUIREMENTS:
- This software version requires: PHP 5.5+ and MySQL 5.0+
- Future versions will require:   PHP 5.6+ and MySQL 5.5+
- NOTE: Some plugins may need to be updated when upgrading from v2.xx

NEW FEATURES
- CMS Menus: Added icons for "CMS Setup" and "Admin" menus
- Section Editors: Added "Menu Icon" field for adding menu icon
- Field Editor: Added "crop" feature for upload field's thumbnail images

MINOR CHANGES
- CMS Menus: "Backup & Restore" has been moved from "General Settings" to its own page
- CMS Menus: "Text Link" menus that redirect to an external page now display an "external-link" icon
- Section Editors: Moved "Hidden menu" option from "Advanced" tab to "General" tab
- Field Editor: Added <br> tag support for text field prefix and description
- Code Generator: Changed the RSS feed's isPermalink attribute value to false by default so that it will pass the w3c validation
- Code Generator: Included hidden menus in the "Select Section" list options
- Programmers: Updated getPage() function to send HTTP/1.1 header, added support for HTTP-chunked data
- Programmers: Added new plugin filters: sendMessage_options, upload_removeFilePath

BUG FIXES
- CMS Menus: Fixed display issue where menus sometimes didn't appear correctly
- CMS Menus: Fixed issue where background color turns black when printing a CMS Menu page in Chrome browser
- CMS Menus: Fixed issue where thumbnails on the section list page sometimes disappear when adding a new thumbnail setting
- Field Editor: Fixed issue where save & copying a field doesn't automatically update the fieldname when changing the label
- Upload Field Editor: Fixed issue where recreating new thumbnail, the URL and file paths of that new thumbnail don't get set in its upload record
- Misc Code and other minor improvements
```

## 3.05 - 2016-05-26 (Free "Powered By" Version)

```text
SERVER REQUIREMENTS:
- This software version requires: PHP 5.5+ and MySQL 5.0+
- Future versions will require:   PHP 5.6+ and MySQL 5.5+
- NOTE: Some plugins may need to be updated when upgrading from v2.xx

NEW FEATURES
- Free Version: CMS can now be used and installed without buying a license so long as "Powered By" link is displayed on website pages
- Branding Menu: License owners can now access all customization features under the Admin > Branding menu.
- License Agreement: Added section 4h requiring "Powered By HTML" be displayed unless users have a license

MINOR CHANGES
- CMS Menus: "Admin" menu has been re-organized into "CMS Setup" and "Admin Menu" menus
- Admin > General > Background Tasks: now shows full path to PHP binary for setting up cronjobs
- Admin > General > Background Tasks: Added options to temporarily disable background tasks when needed
- Admin > General > Server Info: Now shows installed PHP security modules (for debugging problems)
- Programmers: Added option to add icons before and after a CMS menu item
- Programmers: Added new plugin hooks: list_preListTable, list_postListTable
- Programmers: Added new plugin filters: list_showListSchema, list_showListRecords, listRow_record, listRow_showView, listRow_showModify, listRow_showErase

BUG FIXES
- CMS Menus: Fixed bugs where CMS menu didn't display correctly on mobile devices
- Reset Password page: Added adminUI header and footer
- Misc Code and other minor improvements
```

## 3.04 - 2016-04-26 (Maintenance Release)

```text
SERVER REQUIREMENTS:
- This software version requires: PHP 5.5+ and MySQL 5.0+
- Future versions will require:   PHP 5.6+ and MySQL 5.5+
- NOTE: Some plugins may need to be updated when upgrading from v2.xx

BUG FIXES
- Fixed issue where CMS menu didn't work correctly on Safari browser
- Fixed issue where Collapsible Separator didn't work properly on IE browser
- Fixed issue where thumbnails didn't get correct file permissions on some servers
- Fixed issue where some errors didn't get logged when there was an out of memory error.
- Misc Code and other minor improvements
```

## 3.03 - 2016-04-20 (Collapsible Separators & PHP 5.5)

```text
SERVER REQUIREMENTS:
- This software version requires: PHP 5.5+ and MySQL 5.0+
- Future versions will require:   PHP 5.6+ and MySQL 5.5+
- NOTE: Some plugins may need to be updated when upgrading from v2.xx

NEW FEATURES
- Collapsible Separators: The separator bars can now be defined as "collapsible", and open or closed by default.
- Field Editor: Bootstrap style "Field Addons" (input-group-addons) can now be added around text fields
- PHP 5.5+ is now required, this is the oldest supported PHP version: http://php.net/supported-versions.php
- New Upload System: Rewrote upload system to support different upload storage methods in future

MINOR CHANGES
- CMS List page: Added "Update" button in advanced search
- CMS View page: Added "Edit" button
- Tab titles: CMS Menu page titles are now menu-specific which can help when working with multiple CMS tabs open
- Editors: List field options specified as text can now contain PHP code
- Programmers: Added new function tag() for programmatically generating HTML tags
- Programmers: getCategories() callback options can now be specified as anonymous functions
- Programmers: Added new plugin hooks: admin_getRequestedAction, viewPage_preShowViewFormRows, viewPage_postShowViewFormRows
- Programmers: Added new plugin filters: post_loadSchema, showWysiwygUploadPreview_html, showField_addRowClass, viewPageFieldRowHtml
- Programmers: Added new global variable $GLOBALS['BACKUP_DIR'] so plugins can override the backup directory path

BUG FIXES
- Upload List dragging: Fixed an issue where rows could not be dragged to the very top or bottom of the list when row heights differ
- CMS List page: Fixed issue that causes an error if there is no "Search Fields" set in: Section Editor > Searching
- CMS Menus: Fixed issue where field widths created in v2.xx weren't the correct size after v3.xx upgrade
- Header Menu Links: Fixed issue wherein My Account menu group doesn't stay on top if the menus have been modified
- Section Field Editor: Fixed bugs with using "Save and Copy" button where fieldname prefix gets duplicated and not all field copies get saved
- Editors: Fixed issue wherein uploading a jpg file using iOS devices causes an error
- Editors: Fixed datepicker issue wherein the calendar popup appeared underneath other fields
- General Settings: Re-added "Disable Autocomplete" option
- General Settings: Fixed Upload directory and URL preview
- Misc Code and other minor improvements
```

## 3.02 - 2016-02-03 (Maintenance Release)

```text
SERVER REQUIREMENTS:
- This software version requires: PHP 5.4.0+ and MySQL 5.0+
- Future versions will require:   PHP 5.5.0+ and MySQL 5.5+
- NOTE: Some plugins may need to be updated when upgrading from v2.xx

MINOR CHANGES
- Section Editors: Updated "Field Width" option to be a pulldown with 5 sizes: tiny, small, medium, large, and full-width
- Section Editors: Updated "Field Width" pulldown to change size to show the user what the selected size will look like

BUG FIXES
- Section Editors: Fixed issue where all numeric fieldnames cause errors (All numeric fieldnames are no longer allowed)
- CMS Menus: Fixed issue where menu items would not appear when listed below a menu group the user didn't have access to
- CMS Upload Field: Fixed issue where black box appeared on top of page in Firefox when uploading
- CMS List page: Fixed issue where Preview button did not redirect to list page defined in section editors
- Misc design improvements including css, layout, colors and spacing
- Misc Code and other minor improvements
```

## 3.01 - 2016-01-20 (Maintenance Release)

```text
SERVER REQUIREMENTS:
- This software version requires: PHP 5.4.0+ and MySQL 5.0+
- Future versions will require:   PHP 5.5.0+ and MySQL 5.5+
- NOTE: Some plugins may need to be updated when upgrading from v2.xx

MINOR CHANGES
- Developers: New plugin hooks: getLastNumberInUrl_removeFields
- Added resize cursor on hover to drag sort icon
- Install screen password field no longer displays entered characters (password field instead of text field)

BUG FIXES
- Upgrade code now defaults to "theme_blue.css" if a non-existent theme is specified
- Fixed default settings file to use "theme_blue.css" instead of invalid "theme_classic.css"
- Fixed "how to install.txt" to list the correct PHP version required: v5.4+
- Fixed double htmlencoding on CMS home dashboard page which caused single quotes to appear as &#039;
- Fixed issue that prevented some errors and menu notices from displaying correctly
- Fixed issue that caused menu items to sometimes display twice
- Fixed issue where clicking search button wouldn't show count of matching records
- Misc Code and other minor improvements
```

## 3.00 - 2016-01-08 (Responsive UI)

```text
SERVER REQUIREMENTS:
- This software version requires: PHP 5.4.0+ and MySQL 5.0+
- Future versions will require:   PHP 5.5.0+ and MySQL 5.5+
- NOTE: Some plugins may need to be updated when upgrading from v2.xx

NEW FEATURES
- Backend: New mobile-friendly responsive design based on Bootstrap

MINOR CHANGES
- CMS Menus: Menus can now be indented from 1-5 levels deep
- Programmers: Error Log renamed to "Developer Log" and now has a stacktrace field
- SwiftMailer from 4.3 to 5.4.1
- HTML Purifier from 4.4.0 to 4.7.0

CODE CHANGES & BUG FIXES
- Programmers: New adminUI() function for generating CMS backend pages.
- Programmers: New functions: htmlencodef, ob_capture, preg_match_get, mysql_isConnected
- Programmers: New plugin hooks: adminUI_args, edit_createdByNumToName
- Deprecated Plugin Hooks: edit_buttonsRight, list_buttonsRight, view_buttonsRight (use the new 'adminUI_args' hook instead)
- Deprecated Plugin Hooks: header_links (use the new 'menulinks_myAccount' hook instead)
- Deprecated PHP Constants: START_TIME (use $_SERVER['REQUEST_TIME_FLOAT'] instead)
- Programmers: Added hooks for: relatedRecords_buttons
- Removed CMSB constant: START_TIME (replaced with PHP 5.3 variable $_SERVER['REQUEST_TIME_FLOAT'])
- Misc Code and other minor improvements
```

Older versions: [CHANGELOG-2.x.md](CHANGELOG-2.x.md)
