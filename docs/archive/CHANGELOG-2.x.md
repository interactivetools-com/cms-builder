# CMS Builder Changelog: 2.x

Newer versions: [CHANGELOG-3.x.md](CHANGELOG-3.x.md)

## 2.65 - 2015-04-08 (Maintenance Release)

```text
NEW SERVER REQUIREMENTS:
- This software version requires: PHP 5.2.4+ and MySQL 5.0+
- Future versions will require:   PHP 5.4.0+ and MySQL 5.5+

NEW FEATURES
- Security: Added notice to top of "Admin > General" for servers running outdated and unsupported versions of PHP or MySQL
- Security: Autocomplete on login form is now enabled by default and can be disabled under Admin Menu
- Security: Added checkbox to toggle "Disable Autocomplete" browser function that saves usernames and passwords

MINOR CHANGES
- User Accounts: Added error checking to prevent admin users from accidentally disabling their own accounts
- Code: added "IN" operator support to mysql_where() (automatically applied when value is an array)

CODE CHANGES & BUG FIXES
- CMS List Search fields: Custom Name|createdBy.fullname fields now only list users who have records in the section instead of all users
- Code: Added new function: utf8_force()
- Code: Fixed encoding issue that caused false HTTP 418 security error on some hosting servers.
- Fixed Invalid UTF-8 Error "MySQL Error: Incorrect string value: '\x... caused when logging errors when a variable had binary data
- Fixed PHP 5.6 issue that prevented loading content from https:// secure websites with getPage() function
- Fixed _error_log schema so "Error Log" menu isn't listed twice on menu and is hidden under Section Editors
- Fixed config file .user.ini replacing # comments with ; comments, old-style # comments not supported by newer PHP versions
- Fixed logged error "E_WARNING: session_start(): Cannot send session cache limiter - headers already sent"
- Fixed PHP 5.5 warnings: E_DEPRECATED: preg_replace(): The /e modifier is deprecated, use preg_replace_callback instead
- Related Records: Fixed issue that prevented erasing related records from a view menu (no _CSRFToken error)
- sendMessage: Improved catching and logging of errors related to sending messages
- Misc Code and other minor improvements
```

## 2.64 - 2015-02-17 (Universal Error Logging)

```text
SERVER REQUIREMENTS: Since v2.50 the requirements are: PHP 5.2.4+ and MySQL 5.0+

NEW FEATURES
- Universal Error Logging: PHP errors on any CMS viewer page will be logged in backend CMS

MINOR CHANGES
- Flash Uploader: Rewrote how Flash Uploader system works for better compatibility with different browsers and servers

CODE CHANGES & BUG FIXES
- BugFix: Fixed issue where AutoBackup plugin caused login error: No _CSRFToken exists
- Admin Menu > PhpInfo: Added Multibyte Language settings from mb_get_info() to bottom of output page for debugging
- CMS UI: Fixed issue on view pages where existing date fields with NULL value in MySQL would show current date instead of blank
- CMS UI: Fixed issue that prevented date picker from displaying in any language other than the default
- CMS UI: Fixed issue where date selector icon link was broken when used on "Advanced Search" on list pages
- CMS UI: Fixed an issue where "Create" button in related records list would fail from record view.
- Code Generator: Updated generated code to prevent issue where uploads with ampersands ("&") didn't always display correctly.
- Code: Fixed a bug in emailTemplate_loadFromDB()'s error reporting
- Code: Fixed encoding issue that caused false HTTP 418 security error on some hosting servers.
- Code: getPage() now connects to IPs directly to avoid bug where fsockopen can't connect to resolved ipv6 addresses
- Compatibility: Fixed filemtime(): stat failed errors in backend admin when current working directory was different from script dir
- Compatibility: We now call opcache_invalidate() on saved /data/ files to prevent loading of old cached versions in PHP 5.5+ with Zend OPcache enabled
- Config: PHP date.timezone set to UTC by default to prevent errors in .htaccess and php.ini
- Email Templates: Added the following fields to list view: Reply-to, CC and BCC
- Flash Uploader: Fixed issue where flash uploader didn't work correctly with some browsers
- PHP Errors: Fixed filemtime(): stat failed errors in backend admin when current working directory was different from script dir
- PHP Sessions: Fixed issue where backup process or autobackup plugin would cause PHP sessions to be closed sometimes preventing logins
- PhoneGap Apps: Added workaround for issue where Android Apps don't send filenames when uploading so common image file extensions get automatically added if needed
- Security: Added blank index.html files to /uploads/ folders to prevent directory browsing for servers that would otherwise allow that
- Security: Disabled the ability for users to login with plaintext value of encrypted password hash
- Security: Added rule to .htaccess files to disable directory indexes (file lists) for folders without index files.
- Uploads: Fixed issue where uploads with ampersands ("&") didn't always display correctly in the CMS interface.
- Viewers: Fixed issues where certain single record section viewers would show updated content when "Preview" was clicked.
- WYSIWYG: Fixed issue that had spellcheck results with UTF8 characters get double encoded (TinyMCE Bug #4700)
- Misc Code and other minor improvements
```

## 2.63 - 2014-09-03 (Maintenance Release)

```text
MINOR CHANGES
- Upload Settings: Upload dir and url now shows live path preview for relative paths
- Upload Settings: New admin section "Server Upload Settings" shows PHP settings to assist in identifying server issues

CODE CHANGES & BUG FIXES
- Images: Fixed issue where transparent backgrounds weren't being saved when creating thumbnails of larger images
- Uploads: 100x faster renaming when larger number of duplicate filenames.  Eg: photo.jpg yields: photo.jpg, photo_001.jpg, photo_002.jpg, etc
- Uploads: Added link to check if flash is installed beside flash uploader option under admin menu
- Install: Improved internet connectivity checking for web hosting servers (detects when server firewalls would prevent access to 3rd party APIs)
- Install: Improved PHP version detection check code so it works on PHP 4.4 (displays message to upgrade to PHP v5.2.4+)
- Codebase: getAbsolutePath() now renamed as absPath() and can calculate filepaths even if they don't exist (unlike PHP's realpath function)
- Misc Code and other minor improvements
```

## 2.62 - 2014-07-15 (Security Enhancements)

```text
NEW FEATURES
- Code Generator: Added new code generator for Category Menus
- Email Templates: Added new fields for: CC, BCC, and Reply-to
- Security: Added new "Security Settings" section under: Admin, General Settings
- Security: Custom generated "Security Tips" for the current server and connection are now displayed in red under "Security Settings"
- Security: Numerous security enhancements and new features (see below):

SECURITY ENHANCEMENTS
- Security: Password encryption is now required (ALL previous passwords are automatically encrypted on cms upgrade, a failed login, or first login with a plaintext password)
- Security: To prevent identification, program version, build, and license info are now hidden from HTML footer code
- Security: expose_php is now disabled in /cmsb/php.ini to prevent broadcasting PHP version (custom php.ini not supported on all servers)
- Security: Enabled secure cookies by default - all cookies set on HTTPS:// connections can't be read from HTTP:// connections
- Security: PHP Sessions now force and require secure cookies when created on HTTPS:// connections
- Security: All PHP errors and warnings are now logged in a common file for easy review.
- Security: PHP errors are now all logged in the same secure log file which is here: data/php_error.log.php
- Security: Disabled browser autocomplete on all CMS forms with HTML5 attribute autocomplete="off" (previously done with javascript)
- Security: Disabled browser autocomplete on all password input fields with HTML5 attribute autocomplete="off"
- Security: Disabled browser autocomplete for browsers that ignore autocomplete with hidden field workaround: http://crbug.com/352347#c11
- Security: Added 1-3 second delay after failed login attempt to delay brute-force dictionary password attacks
- Security: Post-login redirects are now limited to application urls only
- Security: CMS uploads and assets (js libraries, etc) are now stored separately to prevent revealing admin folder name
- Security: CMS now displays a warning and automatically rejects form submissions from outside the CMS to prevent CSRF attacks
- Security: CMS now displays a warning and automatically rejects links from outside the CMS to prevent CSRF attacks
- Security: CMS now displays a warning for direct/manual links with no referer to prevent CSRF attacks
- Security: CMS menus now only accept POST form submissions to prevent CSRF (Cross-Site Request Forgery) attacks
- Security: CMS menus now check HTTP_REFERER and only accept form submissions from the CMS url to prevent CSRF attacks
- Security: CMS menus now warn when no HTTP_REFERER is sent to prevent CSRF and malicious URL attacks
- Security: CMS menus now check for unique session token on each form submission to prevent CSRF attacks

CODE CHANGES & BUG FIXES
- WYSIWYG: Fixed issue where wysiwyg wouldn't work on some servers that had output compression enabled
- WYSIWYG: Added workaround for servers with broken gzencode() function that always returned 'stream error'
- Bugfix: Added workaround for white-screen segfault/crash bug in PHP versions before 5.2.14 or 5.3.3 - https://bugs.php.net/bug.php?id=51552
- Bugfix: prevent realUrl() and redirectBrowserToUrl() from returning multiple slashes in some situations
- Bugfix: Fixed issue where cms list search fields showed as selected if they had a value of zero
- Bugfix: Fixed case of useDatePicker (uppercase P) in settings file, corrects issue that caused datepicker option to be unselectable in settings
- Bugfix: My Account menu wouldn't let you save settings unless you entered password again (should only be required when changing password)
- Bugfix: Default Account "Expiry Date" field year range now defaults to 5 years before/ahead of current date, not 2008-2016
- Bugfix: Background Tasks cron.php script will not dispatch any tasks unless software is installed.
- Bugfix: saveSettings() won't allow settings to be saved from command-line scripts until software has been installed from web
- Compatibility: Rewrote code that could not be uploaded to some GoDaddy FTP servers due to false-positive from server-side virus scanner.
- Compatibility: Fixed a problem with getPrevAndNextRecords() which caused it not to function correctly on some MySQL servers.
- Compatibility: Added improved detection for "Suhosin PHP patch" to Admin > General to help debugging of issues caused by Suhosin
- Compatibility: Improved outbound network connectivity test that is run on install to detect common network misconfigurations and provide tips.
- Plugins: Added new filters: showUploadPreview_html
- Misc Code and other minor improvements
```

## 2.61 - 2014-02-19 (Security Update)

```text
SECURITY UPDATE
- Update MySQL library to address security vulnerability introduced in v2.60
```

## 2.60 - 2014-02-13 (Field Editor enhancements)

```text
NEW FEATURES
- Field Editor: MySQL indexes can be added with a checkbox setting to speed up searches and sorting
- Field Editor: All MySQL Indexes for a table are now shown under: Field Editor > Advanced (tab)
- Field Editor: Select from five different column types (or enter a custom type) to optimize data storage in MySQL
- Field Editor: MySQL column type and index status is now shown on field list page (for advanced users)
- CMS & Viewer Search: Added support for multi-value OR searches by adding [] after fieldname (see docs & section editor search tab)

MINOR CHANGES
- Updated TinyMCE spellchecker plugin to use Google's new JSON API
- Editors: "Created By" users pulldown field is now sorted by username
- Languages: Updated Hebrew language translation file

CODE CHANGES & BUG FIXES
- Code: Upgraded to jQuery 1.11.0 loading from jQuery CDN servers for speed (with local fallback)
- Code: Upgraded to jQuery UI 1.10.4 loading from jQuery CDN servers for speed (with local fallback)
- Code: Upgraded to TinyMCE 3.5.10 (Released: 2013-10-24) - fixes some IE11 issues
- Admin Settings: Fixed error with default values "Upload Folder Url must start with a slash! (eg: /uploads/)"
- Admin Settings: Program Url is now automatically set if it is blank
- Admin Backup: These log tables are now skipped during backup: _outgoing_mail, _cron_log (can be overridden with plugin filter backupDatabase_skippedTables)
- Category Menus: Added CSS classes to rows: category_row, category_num_#, category_parent_#, category_depth_#, category_lineage#
- CMS Menus: Image preview thumbnails are now limited in height so extremely tall images don't make page too long
- CMS Menus: Dates on list pages now display in whatever format is specified under: Admin > General > Regional Settings
- CMS Preview: Fixed issue where preview button would appear if "Website Prefix URL" was set but preview url was not.
- Code Generator: Removed HTML comment tags that were confusing some users in default code generated for uploads
- Compatibility: Updated workaround to jquery.ajax for hosts that incorrectly send "0" when no output should be returned
- Compatibility: Fixed PHP 5.5 warning: Deprecated: preg_replace(): The /e modifier is deprecated
- Editor Fields: tip for uploading multiple files no longer appears for upload fields which only allow one upload
- Email Templates: Wysiwyg now displays and saves full links including hostname
- Install: Admin accounts created during install now have their passwords encrypted properly (fixes a problem with Website Membership login)
- Images: Using new faster image resizing code by default
- Outgoing Mail: Wysiwyg now displays and saves full links including hostname
- Plugins: "System Plugins" are no longer loaded if CMS version is lower than required version
- Plugins: Added new filters: upload_uploadDir, upload_uploadUrl, listRow_trClass
- Plugins: Added new actions: upload_dirAndUrl
- Section Editors: Fixed error when saving single record sections: "Notice: Undefined index:  _listPage ..."
- Security: Disabled autocomplete on login username and password fields so sensitive data won't be remembered in browser
- Usability: Admin script now attempts to automatically detect when whitespace added during uploading might cause errors.
- Viewers: whereRecordNumberInUrl() now ignores Google AdWords auto-tagging values (gclid) when determining record numbers
- WYSIWYG: Updated Google Spellcheck to use new JSON API so it works again (XML API was discontinued)
- Misc Code and other minor improvements
```

## 2.53 - 2013-04-04 (Development Server Enhancements)

```text
NEW FEATURES
- Development Servers: Added install option to create separate settings files for development domains for easier migrations
- Development Servers: Added install option to support "prefix urls" such as /~username or /development/client-name for easier migrations
- Development Servers: Added new "Prefix Url" field under: Admin > General Settings > Directories & URLs
- Programmers: New /plugins/cron-example.php script shows how to run tasks at intervals such as once a day or once a minute.

CODE CHANGES & BUG FIXES
- Section Editors: Viewer Urls must now all start with a /
- Languages: New "Developer Mode" under Admin > General now works when "Default" is selected as a language.
- Custom Upload Folders: Fixed "directory doesn't exist" error on CMS edit pages
- Misc Code and other minor improvements
```

## 2.52 - 2013-03-18

```text
NEW FEATURES
- Sending Mail: Added support for SMTP authentication, unsecured, SSL secured, and TLS secured mail servers.
- Security: Added blacklist of top 10,000 common passwords.  Found in /lib/login_password_blacklist.txt

MINOR CHANGES
- Programmers: Added "Export showMessage() PHP" option to Email Templates menu under Advanced Commands
- Programmers: sendMessage() now logs message headers
- Programmers: Added new function nullIfFalse()
- Viewers: getLastNumberInUrl() now automatically ignores facebook added url data, eg: fb_source, fb_action_ids, etc
- Usability: Whitespace is removed from beginning and end of username and password on login (to prevent copy and paste errors)
- Usability: Passwords that start or end with whitespace are no longer allowed.
- Security: Added plugin filter login_newPasswordErrors to allow custom validation rules for new passwords
- Plugins: Section Editors > Advanced (tab) > Required Plugins, now only requires plugin filenames match (in case users rename plugin folders)
- Editors: Checkbox field descriptions can now contain PHP code

CODE CHANGES & BUG FIXES
- Sending Mail: Added Swift Mailer v4.30 - Mailing library
- PHP Sessions: Added workaround to prevent PHP from creating 0-byte files in session folder
- CMS Preview: Fixed error "You don't have permissions to access this menu."
- Fixed loading problem when there were more than two chained selects on a section edit page.
- Fixed date field year range bug with modifying blank dates
- View Menus: Fixed bug where list values showed instead of labels when loading from another table
- Previously saved search keywords and sort orders are cleared on CMS logout
- Misc Code and other minor improvements
```

## 2.51 - 2013-02-07 (Security & Maintenance Updates)

```text
NEW FEATURES
- Login Sessions: Login Timeout can be set to any duration under: Admin > General > Advanced
- Login Sessions: Switched Logins to use cookies instead of PHP sessions to prevent early expiry
- Security: Added option to restrict CMS access by IP address to: Admin > General > Advanced
- Security: Updated TinyMCE WYSIWYG Spellchecker to v2.0.6.1 (Released 2012-11-20 - Security Update)

MINOR CHANGES
- WYSIWYG: Updated TinyMCE to v3.5.8 (Released 2012-11-20)
- Background Tasks: Added log search field "Completed: Any/Yes/No" for finding failed tasks
- Background Tasks: Failed tasks now send alert email to admin (max one email per hour)
- Email Templates: Reformatted list view to show all message details
- Email Messages: Automatically set 'Reply-To' to 'From' address (required by some email clients)
- Programmers: Added htmlPurify() function and HTML Purify library for filtering HTML
- Programmers: Added new function emailTemplate_addToDB() for adding email templates
- Programmers: Added "Export templates as PHP" option to Email Templates menu under Advanced Commands

CODE CHANGES & BUG FIXES
- Fixed file permissions error which reported "rename return value not boolean true or false"
- Misc Code and other minor improvements
```

## 2.50 - 2012-12-05 (Language & Translation Features)

```text
SERVER REQUIREMENTS
- The requirements for version 2.50 and later are: PHP 5.2.4+ and MySQL 5.0+
- For older servers use version 2.17 which requires: PHP 4.3.2+ and MySQL 4.1.7+

NEW FEATURES
- Languages: Updated translation system and added more translatable text
- Languages: Plugin system now supports translation files stored in /languages/ under each plugin's folder
- Languages: CMS Admin menus now support translation files stored in /lib/languages/adminMenu/
- Languages: Updated "/lib/how_to_add_languages.txt" file includes instructions for programmers on adding new language strings
- Languages: New "Developer Mode" under Admin > General automatically adds language strings to files as programmers code.
- Languages: New debug language "d|e|b|u|g" to help translators identify text that hasn't been added to translation system yet.
- Email Templates: Added new admin editor menu for CMS Password Reset email, and "email templates" that may be used by plugins.
- Background Tasks: Added new generic system for running scheduled tasks/cronjobs with cron.php script for plugins
- favicon.ico: Add a favicon.ico file to the cms admin folder and it will be displayed by the browser when using the cms

MINOR CHANGES
- Wysiwyg: <style> tags are now supported within body content (required to style HTML emails).
- CMS Editor lists: Alternate account fields can be displayed with either: createdBy.username or otherAccountTable.username

CODE CHANGES & BUG FIXES
- Increased version to 2.50 to help identify versions with increased requirements (v2.5+ requires PHP/MySQL 5)
- Performance: Increased minimum PHP required to 5.2.4 (over 5 years old)
- Performance: Increased minimum MySQL required to 5.0.0 (over 8 years old)
- CMS List Search: Fixed issue where custom search fields sometimes wouldn't work (removed extra return chars from listPageSearchFields)
- Fixed Windows PHP "File exists" error that sometimes occurred when renaming files
- Fixed issue where .swf files were being rejected as invalid when PHP returned a .swc file type
- Programmers: Added new functions: array_keys_prefix, contains, getValidationErrors, rename_winsafe, file_put_contents_atomic
- Login Code: Failed logins no longer erase PHP $_SESSION, now only the login data is removed.
- Editors: Updated dates are now shown on add and edit pages even if updatedByUserNum field isn't defined
- Settings: Custom settings files such as: /data/settings.example.com.php no longer require www. prefix
- Code: prettyDate() function now accepts "0000-00-00 00:00:00" and returns "never"
- Code: emailTemplate_loadFromDB & emailTemplate_replacePlaceholders() no longer double encodes HTML placeholders
- Code: login functions now automatically encrypt unencrypted passwords on failed front-end logins
- Misc Code and other minor improvements
```

## 2.17 - 2012-09-01 (Maintenance Release)

```text
NEW FEATURES
- Section Editors: You can now set the default records to show "Per Page" under the Advanced Tab

MINOR CHANGES
- Added utility function getCurrentUserFromCMS() to allow command-line scripts to easily check which user is logged in

CODE CHANGES & BUG FIXES
- Fixed issue where message encoding caused some email readers to display HTML sourcecode instead of proper message
- Fixed error when using viewers from command-line or cronjobs "Notice: Undefined index: SCRIPT_NAME"
- Fixed error when using viewers from command-line or cronjobs "Notice: Undefined index: HTTP_HOST"
- Misc Code and other minor improvements
```

## 2.16 - 2012-08-28 (Speed, Mail, and Usability Improvements)

```text
NEW FEATURES
- Speed: Improved program speed by up to 60%
- Mail: Logging of outgoing mail now supported under: Admin > General Settings > Email Settings
- Sorting: Category menus can now be re-ordered with click and drag sorting

MINOR CHANGES
- Plugin filters: Added filters for: userSectionAccess and userHasFieldAccess for overriding access levels
- Plugin Actions: Added actions for: list_postAdvancedSearch for outputting code directly after the advanced search fields
- Compatibility: Fixed PHP 5.4.0+ warning "Function get_magic_quotes_gpc() is deprecated"
- Compatibility: Added upload error for images saved with CMYK palette since not all browsers can display them
- Compatibility: Set PHP arg_separator.output value to & so PHP http_build_query() function always works as expected
- Compatibility: Added workaround for Chrome browser bug when uploading "User Agent must be Flash, not..."
- Performance: Program data files (under /data/ folder) now use a new faster loading data format
- Performance: Plugins loading code is now faster and more efficient
- Programmers: isValidEmail() function now returns an array of matched emails instead of just true
- Programmers: Added functions: mysql_get_query, mysql_select_query, emailTemplate_loadFromDB, emailTemplate_replacePlaceholders, sendBackground
- Field Editor: Date fields with blank start or end year range values now default to 5 years before and after current year

CODE CHANGES & BUG FIXES
- Code: Added alias function mysql_escapeCSV()
- Code: sendMessage() encodes message HTML as quoted-printable so they're easier to read when debugging (for programmers)
- Code: Updated sendMessage so iphone mail app could view messages with combined text/html parts correctly
- Fixed preview error "Preview isn't supported when website membership uses separate login or alternate table name."
- Fixed bug where Related Records field could cause fields below it on edit page to error or not to display correctly
- Changed internal template tags used by code generator to avoid conflicts when PHP asp_tags setting is enabled
- Fixed problems sending to emails which contained underscores
- Misc Code and other minor improvements
```

## 2.15 - 2012-05-07 (New Code Generator)

```text
NEW FEATURES
- Code Generator: Completely re-written code generator
- Code Generator: New code generator menus for: Combo Page, and RSS feeds
- Code Generator: New addGenerator() function for adding custom generators through plugins
- WYSIWYG: Updated TinyMCE to v3.5b3 (Released 2012-03-29) (Fixes Firefox 11 issues)

MINOR CHANGES
- Uploads: Upload file names are now saved in lower case for better cross platform compatibility
- Uploads: When an upload filename already exists and ends in a number the number is now incremented to find a unique filename
- Editors: When admins change the "Created By" user, now only users with access to the section are shown in the pulldown
- Editors: Datepicker icon is now supported for edit search fields that use dates
- Compatibility: Added whitespace to uploadForm_functions.php to avoid a Network Solutions FTP uploading issue
- Compatibility: Spellchecking is now properly disabled on appropriate fields for Firefox 11 (jQuery Bug #6548)
- Docs: Improved install and upgrade docs and added a page on moving servers (online docs)
- Docs: Improved the configuration help messages shown on the install menu.
- Fields: Related Records now support drag-sorting with the custom flag in settings.dat.php under [advanced]: allowRelatedRecordsDragSorting = 1
- Fields: Related Records now support adding a "Create" button through the field editor
- Admin: Removed version number from dashboard/home page
- Code Generator: Image tags generated with double-quotes for consistency
- Code Generator: Added table name to comment above call to getRecords()

CODE CHANGES & BUG FIXES
- Code: Upgraded to jQuery UI 1.8.18
- Code: pluginAction_addHandlerAndLink() and pluginAction_addHandler() now support specifying access levels with a string
- Code: Plugin filter list_buttonsRight() now passed 3rd argument $isRelatedTable and allows adding buttons to related tables
- Code: user_createLoginSession() no longer requires password as a second argument
- Code: Added alias function jsEncode()
- Code: Added plugin filter login_isValidLogin to allow custom authentication
- Code: Added plugin filter edit_show_upload_link to allow overriding of the "Add or Upload File(s)" link
- Fixed loading problem when there were more than two chained selects on a section edit page.
- Fixed tiny_mce compression issue when a server uses ob_gzhandler as their output handler
- Fixed loaded records' _tableName key to be without prefix
- Fixed getRecords' firstPageUrl to respect extra path or query info
- Fixed default search functionality for fields ending in _year, _month, and _day
```

## 2.14 - 2011-12-27 (Maintenance Release)

```text
NEW FEATURES
- Datepicker: You can enable a datepicker icon and popup calendar under: Admin > General Settings > Advanced Settings

MINOR CHANGES
- WYSIWYG: "Paste as Text" button now defaults to on (and can be clicked to turn off)
- WYSIWYG: Added buttons for superscript, subscript, charmap, and "visual aid" (to hide/show hidden table borders)
- WYSIWYG: Old tinymce cache files are automatically removed on upgrade to prevent errors
- Usability: Command line scripts now always return text (not HTML) for MySQL errors
- Programmers: getSelectOptionsFromTable() now returns values in schema sort order
- Programmers: Moved all mysql_* utility functions into /lib/mysql_functions.lib
- Languages: Added more text to language translation files.

BUG FIXES
- Compatibility: Added workaround to jquery.ajax for hosts that incorrectly send "0" when no output should be returned
- Fixed error with some PHP versions "Notice: Only variable references should be returned by reference"
- Fixed Advanced menu commands on edit page, commands now direct to the correct page.
- Code: getRecordsCustom() now returns the last pageNum with content if pageNum is higher than totalPages.
- My Account: Fixed issue where users couldn't drag-sort images if they didn't have access to the accounts table
- Misc Code and other minor improvements
```

## 2.13 - 2011-10-27 (Maintenance Release)

```text
NEW FEATURES
- WYSIWYG: Updated TinyMCE to v3.4.6 (Released 2011-09-29)
- WYSIWYG: Latest TinyMCE includes support for iOS 5 devices (iPad, iPhone, etc)

MINOR CHANGES
- Editors: Date field year menu range now expands if needed for the record data.
- Plugins: Added new filter: edit_advancedCommands
- Code: Plugins can now override accounts tablename by calling accountsTable()
- Code: Plugins can now override session cookie name by setting $GLOBALS['SESSION_NAME_SUFFIX']
- Code: isValidEmail() now supports emails with display names and validation of multiple emails
- Programmers: Added new MySQL helper function mysql_fetch()
- Programmers: Loaded records now contain a _tableName key
- Programmers: Added row numbering to Plugin Hook List

BUG FIXES
- sendMessage: $php_errormsg now cleared before mail() to prevent "undefined index: disabled" errors
- users can no longer accidentally delete their own account with the "Erase Selected" feature
- Fixed Plugin Hook List bug where actions and filters would be confused.
- Updated getListRows() to support relative upload paths
- Misc Code and other minor improvements
```

## 2.12 - 2011-08-24 (External Menus)

```text
NEW FEATURES
- Text Link Sections: Added new option to open links in "inline iframe" to integrate content from external sources
- Text Link Sections: Added new option to display a message when opening or displaying links

MINOR CHANGES & BUG FIXES
- Admin General: Added "Program Url" field so plugins can easily find URL of admin script
- Code Generator: Single Record Sections now automatically ignore search queries (caused errors when using includes)
- Plugins: Added new filters: listHeader_checkAll and listPage_footer
- Admin General: Suppressed error message that sometimes appeared on windows servers "not recognized as an internal or external command"
- Compatibility: Fixed document root check to deal with restrictive open_basedir settings
- Accounts: Changing your password no longer logs you out when password encryption is on
- Uploads: Updated upload display code that caused error when using parent path references: failed to get realpath of: ../
- Plugins: "Developer's Plugin Hook List" list no longer excludes hooks called in double-quoted strings
- Editors: "Max Length" option no longer counts <br/> tag length towards character limit for textboxes
- Editors: Fixed bug in related records that showed incorrect output when viewing user is not an administrator.
- Programmers: Added new viewer function getRecordsCustom() for getting records with custom SQL queries
- Programmers: Added new functions: getAbsolutePath(), fixSlashes()
- Programmers: Updated getPluginPathAndUrl() to automatically return the last plugin called from the call stack
- Programmers: Updated pluginAction_addHandler() to support multiple access levels and allow calls from viewer pages
- Programmers: Updated prettyDate() to respect timezone offsets set in Admin menu
- Programmers: Updated sendMessage() to support 'disabled' option for selectively not sending messages
- Programmers: Updated realUrl() to url-encode spaces
- Programmers: Updated pluginAction_addHandler() to be case-insensitive when comparing function names (so we can use __FUNCTION__)
- Uploads: Uploads will stay with a table after a table is renamed
- Misc Code and other minor improvements
```

## 2.11 - 2011-07-07 (Maintenance Release)

```text
BUG FIXES & MINOR CHANGES
- Updated upload display code that caused error: failed to get realpath of: ./
- Updated .htaccess to remove debug code that caused error 500 message on some servers
- Added index.php redirect to /cmsb/ for web servers that don't recognize index.html
- When selecting backup files, more recent files will sort to the top of the list
- Misc Code and other minor improvements
```

## 2.10 - 2011-06-30 (Faster Server Moves)

```text
NEW FEATURES
- Server Moves: You can now re-install the software by erasing /data/isInstalled.php
- Server Moves: You can now restore from a backup file on the install screen

MINOR CHANGES
- Viewers: Added _isSiblingSelected, _isParentSelected, and _isChildSelected to getCategories() viewer function output
- Plugins: Added new filter: login_content for login page content
- Plugins: Added new filter: backupDatabase_skippedTables (to prevent certain tables from being backed up)
- Plugins: Added new filter: edit_fieldSchema
- Plugins: Added plugin helper functions: plugin_header, plugin_footer, plugin_createSchemas
- Plugins: Added plugin helper functions: pluginAction_getLink, pluginAction_addHandler, pluginAction_addHandlerAndLink
- Programmers: Added function 'prettyDate' to output human readable style relative dates such as: 29 minutes ago
- Programmers: mysql_count() now accepts WHERE queries as arrays
- Programmers: Added helper PHP functions: startsWith, endsWith
- Programmers: Added helper Javascript function: sprintf

BUG FIXES
- Passwords: Fixed issue where users could login with their encrypted password string (actual text password now required)
- Field Editor: Fixed issue where recreating thumbnails would keep repeating errors if height or width was blank
- Editor Fields: Fixed issue where the default value of a date field would not be set if the user did not have edit access to it.
- Upload Urls: Upload fields with custom paths/urls no longer add the current hostname to generated urls in viewers
- Misc Code and other minor improvements
```

## 2.09 - 2011-05-31 (Relative Upload Paths)

```text
NEW FEATURES
- Uploads: Upload paths are now stored as relative to make server moves easier
- Uploads: Existing upload paths will automatically be made relative where possible.
- Section Editor: The "Add New Editor..." button now lets you copy an existing section (without the data)

MINOR CHANGES
- Code Changes: Removed unused function from /lib/common.php - array_change_value_case()
- Plugin Developers: All plugin hooks can now be listed with "show plugin hooks" link on plugins page
- Programmers: Added plugin hooks for: ui_header, ui_footer, list_orderBy
- Programmers: Added custom functions: isAbsoluteUrl, realUrl, array_value, array_where, dieWith404
- Developers: Added help file on setting up development settings files: /data/how_to_use_settings_files.txt
- WYSIWYG: Added support for /lib/wysiwyg_custom.css file that won't get overwritten during upgrades
- WYSIWYG: Once clicked, "Paste as Text" now stays active until clicked again (instead of deselecting after paste)

BUG FIXES
- Fixed bug from 2.07 where renaming a section displayed an error.
- Fixed demo mode bug where demo couldn't be created if tablenames exceeded 64 characters
- whereRecordNumberInUrl() and getLastNumberInUrl() now ignore page numbers such as viewer.php?title-123&page=2
- Admin Option "Store encrypted passwords in database (can not be disabled)" can no longer be disabled.
- Misc Code and other minor improvements
```

## 2.08 - 2011-04-20 (Security Enhancements)

```text
NEW FEATURES
- Admin General: Added "Encrypt Password" option to encrypt database user passwords
- Admin General: Added "Require HTTPS" option to only allow logins through secure connections
- User Accounts: Added new field "Last Login Date" that shows last date user accessed system
- User Accounts: Password reminders have been replaced with a password reset form
- Editors: Fields can now be set to "Editor only" or "Admin only"

MINOR CHANGES
- Uploads: Added a "Modify All Uploads" link to the Modify Upload popup
- Viewer Functions: getCategories() now supports 'ignoreHidden' option
- WYSIWYG: Updated TinyMCE to v3.4.1 (Released 2011-03-24)
- WYSIWYG: Updated TinyMCE Compressor to v2.04 (Released 2011-03-23)
- License: updated to allow sourcecode modifications, register install path, and allow staging installs (sections 3.4 (removed), 4.4, 7)
- Programmers: Added database functions: mysql_datetime, mysql_getValuesAsCSV, mysql_get, mysql_select, mysql_delete, mysql_update, mysql_insert
- Programmers: Added custom functions: array_groupBy, isHTTPS, coalesce
- Programmers: Added new plugin hooks: plugin_activate, plugin_deactivate, list_postselect, menulinks_array
- Section Editor: New sections' upload and wysiwyg fields' allowedExtensions are now consistent and include PDF
- Languages: The Datepicker is now automatically translated

BUG FIXES
- Related Records: More link now automatically ignores previous searches when linked to related sections
- Admin Menu: Fixed bug where view only menus wouldn't show up if selected menu had "Disable View" selected
- Editor List: fixed MySQL Error on 'Accounts' search form: Unknown column 'accessList' in 'where clause'
- Editor List: textbox content now displays enters correctly
- Preview: Fixed preview error: Notice: Undefined index: hasEditorAccess
- Misc Code and other minor improvements
```

## 2.07 - 2011-02-03 (Preview Button)

```text
NEW FEATURES
- Preview button on modify page can show you what your detail page will look like before saving
- Added custom "Preview Page Url" in case a detail page has logic on it which prevents previewing from working (Admin > Section Editors > Viewer Urls)
- Access Levels: Added 'Author & Viewer' which can view all records but only modify their own
- Editor List: You can now reset previous search options with a direct link including ?_resetSavedSearch=1
- Editor List: You can now ignore previous search options with a direct link including ?_ignoreSavedSearch=1
- Editors: Added new date picker popup, enable in data/settings.dat.php under [advanced] with: useDatepicker = 1
- Viewers: Added automatic search suffix "_empty" for matching empty fields.  Example: email_empty=1
- Plugins: Added new plugin header option to always load a plugin: "Required System Plugin: Yes"

MINOR CHANGES
- Admin: Backup Database now lets you backup and restore individual tables
- Admin: PHP session settings can now be set under Advanced Settings: session.save_path, session.cookie_domain
- Editor List: Upload columns now use same code as edit page upload lists (with smaller previews and download links for non-images)
- Editor Uploads: Uploaded files with invalid content are now rejected for: gif, jpg, jpeg, png, swf
- Install: Missing upload directories are now automatically created if possible
- Languages: Added more text to language translation files.
- Plugins: Added new filter: list_buttonsRight (to add or modify buttons on list page)
- Plugins: Added new filter: record_access_where (for modifying how record access rules work)
- Plugins: Added new filter: menulinks_rowHtml
- Plugins: Plugins are now detected up to two dirs below plugins dir: /plugins/like/this/plugin.php
- Plugins: Plugins that require more recent versions of the CMS are automatically de-activated
- Section Editors: Added "Editor >>" link to section edit menu
- Section Editors: Menu Text Links can now be set to open in the same tab
- WYSIWYG: Upgraded tinyMCE to version 3.3.9.2 (Released 2010-09-29)
- Code: added PHP_INT_MAX to 3rdParty/PHP_Compat/CONSTANTS.php
- Code: sendMessage() encodes message text as quoted-printable so they're easier to read when debugging (for programmers)
- Code: Added mysql_get_lock() and mysql_release_lock() functions (for programmers)

BUG FIXES
- Code Generator: Fixed "Email this page" link code in Code Generator to properly URL encode complex queries
- Compatibility: Added workaround for servers with suhosin.memory_limit causing errors
- Demo Mode: Fixed bug where flash uploader didn't display 'disabled' error in demo mode
- Editors: Fixed bug where a new search would not always display the first page of results
- Categories: Setting selectedCategoryNum to '' now defaults back to getLastNumberInUrl()
- Editor: Field descriptions are now displayed below textboxes.
- Section Editors: Recreating thumbnails no longer stops on errors
- Viewers: getPrevAndNextRecords() now ignores search terms in url and supports 'debugSql'
- Misc Code and other minor improvements
```

## 2.06 - 2010-09-09 (Maintenance Release)

```text
MINOR CHANGES
- Languages: Added more text to language translation files.
- Code: thisPageUrl() now lets you pass an array to insert/override query string values
- Wysiwyg: Added blockquote button (between link and horizontal rule buttons)
- Viewers: getPrevAndNextRecords() now supports 'where' option
- Categories: Added advanced getCategories() option: ulAttributesCallback
- Categories: Added advanced getCategories() option: liAttributesCallback
- Plugin System: Added new filter "viewerOnly_allowed_actions" for adding to the "Advanced Commands" menu
- Plugin System: Added utility functions: getPluginPathAndUrl() and createSchemaFromFile()

BUG FIXES
- View Menus: Textboxes with autoformatting disabled now display line breaks correctly
- View Menus: Fixed error "Couldn't find field class file"
- View Menus: Users with only "viewer" menu access no longer see menu links that don't have "view" enabled
- View Menus: Advanced Command "Erase Selected" is no longer displayed for users with only "viewer" access
- Accounts Menu: Users with author access can no longer see the accounts menu list page
- Viewers: Fixed MySQL error caused when using field_min or field_max searches with non-numeric values
- Editors: Fixed error "Strict Standards: var: Deprecated" disabled by PHP 5.0.0 to 5.1.3
- Editors: Fixed bug where blank dates on list page sometimes showed up as 1969-12-31
- Admin > General: Fixed JSON errors when changing timezones on servers with PHP versions older than 5.2.0
- Misc Code and other minor improvements
```

## 2.05 - 2010-07-06 (View Menus)

```text
NEW FEATURES
- Added new "View" menu option to record lists (enabled under Admin > Section Editors)
- Added new "View" menu option to Related Records lists (enabled in Field Editor)
- Field Editor: List fields may now have a Default Value
- Category Sections: Added new setting: Section Editor > Advanced > Max level of depth for categories

MINOR CHANGES
- Plugin System: Added new filter edit_buttonsRight to add or modify buttons on edit page
- Plugin System: Added new filter view_buttonsRight to add or modify buttons on view page
- Plugin System: Added new filters: home_title, home_content for post-login homepage
- Plugin System: Added new filters: listHeader_thAttributes, viewer_output_rows
- Plugins: Added Norwegian characters to "Remove Viewer Link Accents" plugin
- Viewers: Added _hasSiblings to getCategories() viewer function output
- Code: Upgraded tinyMCE to version 3.3.7 (Released 2010-06-10)
- Code: Added internal function saveUploadFromFilepath() for importing local files
- Code: Improved DOCUMENT_ROOT auto-detection code
- Code: Wysiwyg now automatically generates new cache file when tiny_mce.js changes

BUG FIXES
- Compatibility: Added workaround for hosts with safe-mode set incorrectly (PHP Bug #23663)
- Wysiwyg Spellchecker: Fixed error "Please specify: spellchecker_rpc_url"
- Editors: Pressing Save after a login session has timed out now redirects to the login page
- Misc Code and other minor improvements
```

## 2.04 - 2010-04-27 (Viewer Pseudo-fields)

```text
NEW FEATURES
- Editor Search: You can now add custom search fields based on record owner with: Owner|createdBy.fullname
- Viewers: Added new option 'loadPseudoFields' for adding fields below (defaults to on).
- Viewers: Added pseudo-field *:unixtime for date fields with unix time of date (for passing to date()).  Example: $record['startdate:unixtime']
- Viewers: Added pseudo-field *:text for checkboxes that displays checked or unchecked text.  Example: $record['hidden:text']
- Viewers: Added pseudo-field *:label for single-value list fields that displays the label of the selected option.  Example: $record['category:label']
- Viewers: Added pseudo-field *:values for multi-value list fields with an array of values for the selected options.  Example: $record['categories:values']
- Viewers: Added pseudo-field *:labels for multi-value list fields with an array of labels for the selected options.  Example: $record['categories:labels']
- Wysiwyg: You can now insert any of the thumbnail sizes, not just the first one.

MINOR CHANGES
- Code Generator: Viewers now automatically locate CMS libraries, even if you've moved servers or filepaths have changed
- Code Generator: New "Expert mode" under: Admin > General for hiding instructions and extra html in output
- Viewers: Added _isFirstChild and _isLastChild to getCategories() viewer function output (named after similar CSS2 selectors)
- Viewers: _match searches on multi-value list fields now match single values as well (if field was converted from single to multi-value)
- Admin > General: Timezones are now sorted by GMT offset and no longer include legacy timezone names from:
- Admin > Regional: Language settings can be hidden with hideLanguageSettings in settings file (for regional distributors)
- Plugin System: All record save plugin hooks are now passed $oldRecord when updating an existing record
- Plugin System: 'section_init' is now passed the current $action
- Plugin System: 'record_postsave' is now passed record_num
- Plugin System: Added new hook for: upload_saved, upload_adopted
- Plugin System: Added new filter uploadModify_infoFieldHTML to modify how the upload info fields look
- Code: Added helper functions for external upload forms: removeUpload(), getUploadInfoArrays()
- Code: Added /3rdParty/ to the PHP include path so Zend library will work (for possible future use)
- Code: Upgraded tinyMCE to version 3.3.2 (Released 2010-03-25) and removed safari plugin (now built-in)
- Code: Upgraded to jQuery 1.4.1
- Code: Included JSON Javascript library

BUG FIXES
- Editor List: List field labels are now displayed for list values of zero
- Password Reminder Emails: Added extra line breaks where PHP was removing them and causing text to run together
- Categories: Made it impossible to select invalid parent categories (by setting option to be disabled)
- Categories: When creating new category menus 'name' is now a system field since it's required for categories
- Categories: Made it possible to explicitly set selectedCategoryNum to 0 (avoiding issues with getLastNumberInUrl())
- Validation: Fixed some XHTML validation issues
- sendMessage() no longer UTF-8 encodes 'Content-Type' headers (valid, but triggered some anti-spam systems)
- Compatibility: Added work-around for htscanner php extension bug #10623 that caused extra backslashes to be added to content
- Compatibility: We now blank out session.cookie_domain on load to work-around servers that have it set incorrectly in php.ini
- Editors: "Create" button now uses url to link to add form so you can easily reload while developing without "repost form data?" message
- Editors: Created and updated dates are now shown on add and edit pages even if createdByUserNum or updatedByUserNum fields aren't defined
- Editors: Field values are now html encoded when displayed on list page (So <b> appears as <b> and isn't interpreted as HTML)
- Code: emailValidate() function now allows usernames with + chars such as example+example@gmail.com
- Code: inCLI() improved PHP command-line detection code
- Misc Code and other minor improvements
```

## 2.03 - 2010-03-01 (Related Records)

```text
NEW FEATURES
- New field "Related Records" lists records from related tables on edit page
- Custom JS: You can now define your own upgrade-safe Javascript by creating a file named: cmsb/custom.js

MINOR CHANGES
- Plugin System: Added filters for: upload_saveAsFilename
- Plugin System: Added filters for: listRow_trStyle, listRow_tdAttributes, listRow_displayValue, listRow_actionLinks
- Plugin System: Plugins are now sorted alphabetically under: Admin > Plugins
- Field Editor: Added "Field Prefix" option that is displayed before or above most field types.
- Field Editor: Added "Description" option that is displayed after or below most field types.
- Docs: Added readme documents to program root folder: custom.css.readme and custom.js.readme
- Viewers: whereRecordNumberInUrl() now ignores campaign tracking utm_* values when determining record number
- Categories: Added _hasParent and _hasChild to getCategories() viewer function output
- Languages: Added French language file for wysiwyg
- Install: Added php.ini to correct common server misconfigurations

BUG FIXES
- Fixed code that auto-detects DOCUMENT_ROOT on install or upgrade for Microsoft-IIS Servers
- Fixed error on Microsoft-IIS Servers: "Undefined index: SCRIPT_FILENAME"
- Fixed error on Windows Servers: "PHP Warning: shell_exec(): Unable to execute"
- Fixed error on some PHP installs: "PHP Warning: shell_exec() has been disabled"
- Fixed error on Windows Servers where "Please set 'Website Root Directory'" always showed if root dir wasn't readable
- Fixed error when using viewers from command-line or cronjobs "Notice: Undefined index: SCRIPT_NAME"
- Fixed error on PHP 5.0.0 to 5.1.2 "Warning: http_build_query() expects at most 2 parameters, 3 given"
- Fixed error on PHP 5.3.0 where trailing $ in schema ini files caused errors: http://bugs.php.net/bug.php?id=48660
- Compatibility: Added work-around in .htaccess for htscanner php extension bugs: #16891, #16130
- Fixed wysiwyg error where spellcheck suggestions would get double utf8 encoded and not display correctly
- Errors: Added error message for when mbstring extension isn't installed
- Misc Code and other minor improvements
```

## 2.02 - 2010-01-26 (Multi-File Uploads & Viewer Enhancements)

```text
NEW FEATURES
- Uploads: You can now upload multiple files at once with uploadify flash upload component
- Viewers: Sort ordering can now be defined in viewer urls with orderBy=fieldname or fieldname DESC
- Viewers: min/max date searches now support date without time formatted as: YYYY-MM-DD
- Custom CSS: You can now define your own upgrade-safe CSS by creating a file named: cmsb/custom.css

MINOR CHANGES
- Settings: Custom settings files can be created for dev domains, such as: /data/settings.localhost.php
- Viewers: Added the following options to getRecords() for advanced MySQL users: 'groupBy' and 'having'
- Viewers: Added utility function mysql_escapef(), example: mysql_escapef("num = ? AND name = ?", $num, $name);
- Viewers: getPrevAndNextRecords() rewritten and optimized for large record sets (10k+)
- Viewers: getPrevAndNextRecords() now supports 'orderBy' option
- Editors: Record lists can now display up to 1000 records per page
- Plugin System: Added filters for: list_where (for record list page in cms)
- Languages: Updated Hebrew language translation file
- Admin > General: "Server Resource Limits" is now displayed on the bottom of the page (Unavailable on Windows servers)
- Admin > General: Added option "Disable Flash Uploader" under: Admin > General Settings > Advanced Settings
- Interface: Add meta tag so Chrome Frame will be used if installed in browser (Fixes IE rendering issues)

BUG FIXES
- Viewers: Fixed an issue with searching for a keyword containing multi-byte characters
- Viewers: Prev/Next page links now support multi-value fields, like this: ?colors[]=red&colors[]=blue
- Demo Mode: Fixed "invalid characters" in tablename error in Admin > Section Editors > Modify
- Demo Mode: Added build info (version, execute time, etc) to html source of "Creating demo (please wait a moment)" page
- Demo Mode: Added "Creating demo" text to language files so it can be translated
- Compatibility: Fixed disabled sockets error "getPage: Error opening socket: Operation timed out (60)"
- Compatibility: Fixed some problems with running the program on https:// urls
- WYSIWYG: Wysiwyg compressor no longer compresses output if server compression is already enabled - caused wysiwyg to not work
- Misc Code and other minor improvements
```

## 2.01 - 2009-12-14 (Date Field Enhancements)

```text
NEW FEATURES
- Date Fields: Default date field values can now be: blank, current date, specified date, or values such as "+2 weeks" or "next Thursday"
- Date Fields: Short month names used in date pulldowns can now be updated in the language files in /lib/languages/
- Viewer Functions: Added advanced option 'addSelectExpr' for generating pseudo-fields or calculated values

MINOR CHANGES
- Install: Admin Email is automatically saved as the program "Admin Email" under general settings so you don't have to enter it twice
- Compatibility: Updated code to prevent conflicts with WordPress and to allow side by side installations (for advanced users)
- Admin Field: Added new required field for "Website Root Directory"
- Standards: All pages now validate as standard xhtml.


BUG FIXES
- Compatibility: Added workaround for issue where a trailing separator in php.ini's include_path caused header/footer includes not to load
- Error Checking: Tablenames starting with a number can no longer be created (caused errors in the code generator)
- WYSIWYG: Fixed javascript errors caused when using advimage tinymce plugin
- Misc Code and other minor improvements
```

## 2.00 - 2009-12-04 (New User Interface)

```text
NEW FEATURES
- User Interface: we've completely redesigned and updated the user interface

MINOR CHANGES
- User Interface: interface color can now be changed under: Admin > General > Color / Theme (Blue, Green or Red)
- Editors: Users with "Editor" access can now change owners of a record (also called "Created By" user)
- Editors: Text field descriptions can now contain PHP code
- Editor: Added Advanced Command: "Admin: Code Generator" to jump to Code Generator
- Password Reminder: Added support for non-English characters in the subject line
- Plugin System: Plugins can now be organized in subdirectories under the /plugins/ directory
- Field Editor: Header separators now show the header message instead of "--- separator ---" in the field list
- Errors: The database down error page now sends a 503 "Service Temporarily Unavailable" so search engines will retry later
- Menu bar: Menu links under active menu group can be styled with: #sidebar #main-nav li.current ul li { background-color: #333 !important;  }

BUG FIXES
- Field Editor: Made 'page' a reserved fieldname (rename existing 'page' fields if needed)
- Field Editor: Fixed Input Validation: Allow/Disallow characters
- Admin: Disk Space now displays "Unavailable" instead of "Value too large for defined data type" error on unsupported servers
- Database Settings: Increased MySQL connect timeout from 3 to 6 seconds to support sometimes slow database servers
```

Older versions: [CHANGELOG-1.x.md](CHANGELOG-1.x.md)
