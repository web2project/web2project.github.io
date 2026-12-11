---
layout: page
title: Server and Database Configuration
---

**Applies to**: v5.0.0 and later

This page collects the server-side settings web2project depends on. For the step-by-step install, see the [Installation Guide](/docs/installation.html).

## PHP

* **Version:** PHP 8.3 or later. The installer won't continue on an older version.
* **Required extensions:** `ctype`, `filter`, `gd` (Gantt charts), `json`, `mysqli` and `session`.
* **Optional extensions:** `mbstring` (multi-byte text; without it web2project falls back to the slower `iconv`, so have at least one of the two), `zlib` (output compression; some Add On modules need it), `curl` (outgoing HTTP requests; there is a slower fallback) and `ldap` (only if you use LDAP logins).
* **File uploads:** `file_uploads` must be on in `php.ini` to upload files. `upload_max_filesize` and `post_max_size` set the largest file you can upload.
* **Composer:** run `composer install --no-dev` in the web2project folder after unpacking or updating it. It installs the libraries in `vendor/`.
* **Errors:** web2project hides PHP errors from the browser by default. See [Turn on Debugging](/docs/turn-on-debugging.html) to show them.

The installer's first step checks the PHP version, `file_uploads`, each of these extensions and MySQL support before it creates anything, and shows what each extension is used for. A missing required extension stops the install. A missing optional extension, or `file_uploads` turned off, only shows a warning. To see what your server has, run `php -m`.

## Database

* **Server:** MySQL 8.x or MariaDB 10.x. v5.0 is tested on MariaDB 10.11 and MySQL 8's default settings.
* **Database and user:** create an empty database and a user with full rights on it. The installer creates the tables and writes the credentials to `includes/config.php`.
* **Character set:** the connection uses the `dbchar` setting in `config.php` (`utf8` by default).
* **sql_mode:** strict mode is fine. MySQL 8 turns on `ONLY_FULL_GROUP_BY` by default, which broke several pages in older releases; web2project now removes it for its own connection, so you don't need to change the server's setting.
* **Upgrades:** System Admin → *Apply System Updates* runs any new migrations and lists every SQL error it hits. A clean upgrade or fresh install reports none. If you see errors, keep the message: it names the migration file.

## Files and folders

Folder | Needs to be writable by the web server | Why
----- | ----- | -----
`includes/` | during installation only | the installer writes `includes/config.php`
`files/` | always | uploaded files, one folder per project
`files/temp/` | always | temporary files
`locales/` | only while translating | the Translation Management editor saves here

After installing, you can make `includes/` read-only again.

{% include icon-warn.html %} Uploaded files are stored in `files/` inside the web root. Logged-in users download them through `fileviewer.php`, which checks permissions, so the web server must refuse every direct request to `files/`:

* **Apache:** from v5.0.1, `files/.htaccess` and `files/temp/.htaccess` do this on Apache 2.4 and 2.2. In v5.0.0 they used Apache 2.2 syntax: on Apache 2.4, `files/` answered with a 500 error instead of a deny, and `files/temp/` could be downloaded. The `.htaccess` files only work when Apache reads them. If your site has `AllowOverride None`, add this to the site configuration instead:

        <Directory /path/to/web2project/files>
            Require all denied
        </Directory>

* **nginx** ignores `.htaccess`; add these rules to your server block:

        location ^~ /files/ { deny all; }
        location ~ /\.ht { deny all; }

Then check that `http://{web2project-install}/files/` and `http://{web2project-install}/files/temp/` return 403 Forbidden. See [Security Notes](/docs/security-notes.html).

## Scheduled tasks (cron)

Task reminders, queued email notifications, the update check and the modules' maintenance hooks run from `queuescanner.php`. Run it every few minutes, either through the web server:

```
*/10 * * * * wget -O - -q http://{web2project-install}/queuescanner.php
```

or from the command line, which works even if the web server blocks the URL:

```
*/10 * * * * cd /path/to/web2project && php queuescanner.php
```

## Sessions

Sessions are stored in the database by default (System Admin → System Configuration → *Session Handler*: "web2project Extended Sessions"). Two settings control how long they last:

* **Session Idle Time** (default `2d`): logs a user out after this long without a request.
* **Session Maximum Lifetime** (default `1m`): logs a user out this long after logging in, active or not.

Values are in seconds unless followed by one letter: `h` (hours), `d` (days), `m` (months) or `y` (years). `28h` is valid; `2d4h` is not.

Each login is recorded in the access log, which feeds the user list's Online/Offline status and the Active Sessions tab in User Admin. A login stays open until the user logs out or the session expires.

## Time zones

* The **server time zone** is set during installation (System Admin → System Configuration → *Server Timezone*).
* Each user sets their own time zone under *Preferences* in the user menu at the top right.
* Dates and times are stored in UTC and shown in the user's time zone. Make sure the PHP and database servers keep the correct time.
* From v5.1, web2project's database connection runs in UTC (`SET SESSION time_zone = '+00:00'`), whatever the database server's own time zone is. In v5.0 a server not set to UTC made session time-outs, "updated in the last N days" filters and task due dates off by its offset from UTC. There is nothing to configure.
