# Installing CMS Builder

View this file online: https://github.com/interactivetools-com/cms-builder/blob/main/INSTALL.md

To upgrade an existing install, see [UPGRADING.md](UPGRADING.md). Full
documentation: https://www.interactivetools.com/docs/

## Requirements

- **PHP** - 8.1 or later
  - **PHP extensions** - curl, gd, mbstring, mysqli, openssl, xmlreader, zip
- **Database** - MySQL 5.7.32 or later, or MariaDB 10.2 or later
- **Database details** - your web host can give you these
  - Hostname (often `localhost`)
  - Database name
  - Username
  - Password

## Folder Names

- **Web root** - the folder that holds your website's homepage. Common names
  are `public_html`, `httpdocs`, `htdocs`, `www` and `html`. Use your own in
  place of `public_html` below.
- **`/cmsb/`** - the CMS folder. You can rename it, and use your own name
  wherever these steps say `cmsb`.
- **`/uploads/`** - where uploaded files are saved. You can rename it too,
  then set Upload Folder Dir and Upload Folder URL under
  `Admin → General Settings` to the new name.

## Steps

1. **Unzip** - unzip the file on your computer.
2. **Upload** - copy the two folders inside the zip's `webroot` folder to
   your web root:
   - *You can choose other folder names. If you rename `uploads`, set its
     new name under `Admin → General Settings`.*
   ```text
   webroot/cmsb/     →  public_html/cmsb/
   webroot/uploads/  →  public_html/uploads/
   ```

3. **Open the admin** - `https://example.com/cmsb/admin.php`, with your own
   domain in place of example.com.
4. **Fill in the install page** - your database details, then a name, email,
   username and password for the first admin account.
5. **Log in** - with the admin account you just created.

## Moving a Site to a New Server

1. **Back up the old site** -
   `Admin → Backup & Restore → Website Backup → Create Backup`, then Download.
   - The zip has your website's files, the CMS and a database backup.
   - Versions before 3.69 have no Website Backup. Create a database backup
     in the CMS, then download your whole web root yourself. The database
     backup is in `/cmsb/data/backups/`, so it's downloaded with the rest.
2. **Upload** - copy the files to the new server's web root. In a Website
   Backup zip, they're in its `webroot` folder.
   - If you moved your data folder (with `data_folder.php`), the zip has it
     in its `cmsdata` folder. Copy that folder to the new server too, and
     change the path in `/cmsb/data_folder.php` if it's different there.
3. **Delete `/cmsb/data/isInstalled.php`** - on the new server. The install
   page shows again. If you moved your data folder, it's in that folder.
4. **Open the admin** - and fill in the install page.
   - Enter the new server's database details.
   - Choose Restore From Backup, pick the backup file and click Restore.
   - If the database already has CMS user accounts in it, use a different
     table prefix.
5. **Update your settings** - click through `Admin → General Settings` and
   change anything that needs to match the new server, such as paths and
   URLs.
6. **Check for errors** - click around the CMS and the website, then fix any
   errors listed in `Admin → Developer Log`.

[Moving Servers](https://www.interactivetools.com/docs/cmsbuilder/getting-started/moving-servers/)
in the online documentation has more detail.

## "Internal Server Error" on the Install Page

Most servers support the optional config files in `/cmsb/`, but some don't.
If you see this error, try these in order until it stops:

1. Rename `/cmsb/php.ini` to `php.ini.disabled`
2. Rename `/cmsb/.htaccess` to `.htaccess.disabled`
3. Rename `/cmsb/.user.ini` to `.user.ini.disabled`
4. Contact support
