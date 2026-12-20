---
layout: page
title: Security Notes and Known Limitations
---

**Applies to**: v5.0.0 and later. Changes coming in v5.1 are marked (v5.1).

This page lists the security settings worth checking after you install web2project, and the known limitations that haven't been fixed yet, with ways to reduce the risk until they are. Report new problems in the [issue tracker](https://github.com/web2project/web2project/issues).

## After installing

* **Change the admin password.** The installer sets it; change it before anyone else can reach the site. See [Getting Started](/docs/getting-started.html).
* **Use HTTPS.** Passwords and session cookies are sent with every login and request.
* **Block direct access to `files/`.** See below.
* **Decide whether to allow public sign-up.** It is on by default in v5.0; from v5.1 new installs start with it off. See below.
* **Decide whether to keep the update check.** See [The update check](#the-update-check) below.
* **Run updates.** After every upgrade, go to System Admin → *Apply System Updates*. Several v5.0 fixes (permissions, LDAP users, login tracking, Resources) only take effect once their database migrations have run.

## Known limitations

### Uploaded files are stored inside the web root

Uploaded files are saved in `files/` under the web2project folder. Only the web server stops a browser from downloading them directly, without logging in or any permission check. From v5.0.1, `files/.htaccess` and `files/temp/.htaccess` do this on Apache 2.2 and 2.4, as long as Apache reads `.htaccess` files. In v5.0.0 they used Apache 2.2 syntax: on Apache 2.4, `files/` answered with a 500 error instead of a deny, and `files/temp/` could be downloaded. nginx ignores `.htaccess` entirely.

From v5.1, the installer's checks and the System Admin page test this from your browser: if `files/` or `files/temp/` can be downloaded, they show a warning that links to the server configuration instructions.

**What to do:** upgrade to v5.0.1. On nginx, or on Apache with `AllowOverride None`, add the rule to the server configuration. Then check that `http://{web2project-install}/files/` and `http://{web2project-install}/files/temp/` return 403 Forbidden. Logged-in users still get their files through `fileviewer.php`, which checks permissions. Details are in [Server and Database Configuration](/docs/server-configuration.html#files-and-folders).

A configurable storage location outside the web root is planned ([#394](https://github.com/web2project/web2project/issues/394), [#395](https://github.com/web2project/web2project/issues/395)).

### Public sign-up is on by default

When *Activate External User Creation* is on (System Admin → System Configuration), which is the default in v5.0, anyone can create an account from the login page. The form has its own bot protection: the browser has to solve a small proof-of-work puzzle, a hidden field catches form-filling bots, and a form sent less than 3 seconds or more than an hour after it was shown is refused. It is not a captcha, so a determined script can still get through.

New accounts have no role, so they can't log in until an administrator assigns one, but each one appears in the Inactive Users list and sends the administrator an e-mail. Sign-up login names may only contain letters and digits. The confirmation e-mail doesn't include the password.

**What to do:** turn *Activate External User Creation* off unless you need self-service sign-up, and create accounts from User Admin instead.

From v5.1, new installs and dotProject conversions start with sign-up off, and existing installs keep their setting. LDAP and PostNuke sign-in no longer depend on it: a user the directory has verified gets an account on their first login whether sign-up is on or off.

## Other settings worth knowing

### Lost passwords (v5.1)

In v5.0, the lost password form set a new password at once and e-mailed it, so anyone who knew a user's login name and e-mail address could keep resetting that user's password. From v5.1 it e-mails a link instead, and nothing changes until the user opens it and chooses a new password:

* The link works once and expires after an hour. Asking again replaces the earlier link.
* The form gives the same answer whether or not the account exists, and sends at most one e-mail per account every 5 minutes. Users who can't log in (no role) get no link.
* The new password is typed twice and must meet *Minimum Password Length*. Saving it ends the user's other sessions.

### The update check

When *Check for updates and send version information* is on (System Admin → System Configuration; called *Check for Official Updates?* in v5.0), web2project asks `stats.web2project.net` whether a newer release is out and shows the answer on the System Admin page.

From v5.1:

* It runs once a week, when `queuescanner.php` runs from cron (see [Server and Database Configuration](/docs/server-configuration.html#scheduled-tasks-cron)); without the cron job it never runs. A check that gets no answer is tried again a day later.
* It sends one event over HTTPS with a random install id, which isn't tied to a person, a user account or the site's address. The event holds the versions of web2project and PHP, the database type and its server and client versions, the name and version of each active module, the versions of the gd, curl, libxml, ICU and tidy libraries, the operating system family, the PHP server API and the site's default language. No user data, project data or site address is sent.
* `stats.web2project.net` is PostHog's managed reverse proxy for the web2project project's PostHog analytics. The proxy runs on Cloudflare, which PostHog lists as a subprocessor in its Data Processing Agreement (see [Deploy a reverse proxy](https://posthog.com/docs/advanced/proxy) and [PostHog's subprocessors](https://posthog.com/subprocessors)).
* The web2project PostHog project discards client IP addresses and has GeoIP enrichment turned off, so no address or location is stored with the event.
* The latest release comes back from the same host, as the payload of a PostHog feature flag; nothing else is read.
* System Admin shows when the last check completed, that checks are off, or that a newer version is out, with a warning when that release fixes security problems.

**What to do:** untick the setting to stop every request. Nothing else changes.

### What the error log holds (v5.1)

When a database statement fails, web2project writes only the table, the record's id and the kind of error to the PHP error log, for example `companies, id 12: invalid value (1366)`. In v5.0, the log and sometimes the page showed the database's own message or the SQL, which can contain the values being saved. To see the failing statement itself, use the database server's own logs.

### Trusted proxies (v5.1)

`W2P_TRUSTED_PROXIES` tells web2project whose `X-Forwarded-*` headers to believe; see [Behind a reverse proxy](/docs/server-configuration.html#behind-a-reverse-proxy-v51). List only your own proxies: a request from a listed address sets the scheme, host and client address web2project sees, so a wide range such as `0.0.0.0/0` lets any client choose them.

## Fixed in v5.0

For the record, v5.0 fixed these security problems. See the [release notes](/release-notes/5.0.0.html) for the full list.

* Script injection (XSS) through the selector pop-up and drop-down labels.
* SQL injection through the e-mail address on the public sign-up form.
* Translation files run as PHP code with `eval()` ([#313](https://github.com/web2project/web2project/issues/313)); the translation editor could also write outside `locales/`.
* Password checks that never matched and passwords re-hashed on save ([#386](https://github.com/web2project/web2project/issues/386)).
* A refused delete that still removed related data (for example a user's login and preferences).
* The Active Sessions tab passing the session id into SQL unchecked.
* Names (companies, projects, tasks, contacts, users and others) printed without HTML escaping in lists, view pages, calendars and tooltips ([#546](https://github.com/web2project/web2project/issues/546)), and forum messages printed without escaping ([#533](https://github.com/web2project/web2project/issues/533)).
* SQL injection through search boxes ([GHSA-98hj-h8rw-w56m](https://github.com/web2project/web2project/security/advisories/GHSA-98hj-h8rw-w56m), [GHSA-mj5m-6227-52vv](https://github.com/web2project/web2project/security/advisories/GHSA-mj5m-6227-52vv)), preferences, the Users list and sort parameters.
* Role changes that didn't check the account or the role, so a user could make themselves an Administrator ([GHSA-qqx6-f7cc-3wf2](https://github.com/web2project/web2project/security/advisories/GHSA-qqx6-f7cc-3wf2)), and profile saves that accepted fields the form doesn't show ([GHSA-65x8-6jcq-fc5r](https://github.com/web2project/web2project/security/advisories/GHSA-65x8-6jcq-fc5r)).
* Task log edits and deletes checked against the posted creator instead of the stored log ([GHSA-xcpx-p68j-gm7w](https://github.com/web2project/web2project/security/advisories/GHSA-xcpx-p68j-gm7w)).
* Bulk task actions that didn't check each task and its project ([GHSA-48ww-5h48-vwx9](https://github.com/web2project/web2project/security/advisories/GHSA-48ww-5h48-vwx9)).
* Forum watches, topic links and replies that reached forums the user can't see ([GHSA-qp43-fcwc-p3j3](https://github.com/web2project/web2project/security/advisories/GHSA-qp43-fcwc-p3j3)), and forum messages that anyone with Forums edit or delete rights could change or delete. Only the author or an administrator can now.
* Pages of inactive modules, or of modules the user can't access, opening by URL ([#547](https://github.com/web2project/web2project/issues/547)).
* Logout and ending another user's session as plain links without the session's security token.
* Public sign-up without bot protection, and a confirmation e-mail that contained the password.
