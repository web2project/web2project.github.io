---
layout: page
title: Updating Add On Modules for v5.0

category: "module building guide"
---

**Applies to**: v5.0.0 and later

Web2project v5.0 removes code that has been deprecated since the v2.x and v3.x releases. Most of it has logged "has been deprecated" notices for years. An Add On module that still uses any of it will stop with an error such as `Call to undefined function db_exec()` or `Class "CAppUI" not found`.

This page lists what was removed and what to use instead, plus the other v5.0 changes that affect modules. The changes in v5.0.1 and v5.1 are at the end, under [Changes in v5.0.1 and v5.1](#changes-in-v51).

## Requirements

- PHP 8.3 is the minimum. Test your module on PHP 8.3 with error reporting on, since notices that were silent on PHP 7 are warnings or errors now.
- After upgrading web2project, run `composer install --no-dev`. Carbon moves to 3.x and `ircmaxell/password-compat` is removed, so use PHP's own `password_hash()` and `password_verify()`.

## Find what your module uses

From your module's folder, these searches find the most common problems:

```
grep -rnE "\b(db_[a-z_]+|w2Psession[A-Za-z]+|showtask(_pd|_pr)?|findchild(_pd|_pr)?|w2PgetUsername(FromID)?|getProjects|canTaskAccess)\s*\(" .
grep -rnE "\b(CAppUI|CDate|DBQuery|CTitleBlock|CTabBox_core|CInfoTabBox|CConfig|CPreferences|CustomFields|CW2pObject|Mail|w2Pacl|CTaskLog|CForumMessage|CFileFolder|CRole|CSysKey|CSysVal|CCalendar|CAdmin_User)\b" .
grep -rn "w2p_Core_\(Config\|Dispatcher\|Event\|EventQueue\|HookHandler\|Module\|Preferences\|Setup\|UpgradeManager\)\|w2p_API_iCalendar" .
grep -rn '\$.ajax\|\$.post\|fetch(' .
```

Then replace each match using the tables below.

## Removed class names

The file `classes/deprecated.class.php` held 37 aliases that extended the current classes. Use the class on the right.

Removed | Use instead
----- | -----
CAppUI | w2p_Core_CAppUI
CDate | w2p_Utilities_Date
DBQuery | w2p_Database_Query
CTitleBlock, CTitleBlock_core | w2p_Theme_TitleBlock
CTabBox_core | w2p_Theme_TabBox
CInfoTabBox | w2p_Theme_InfoTabBox
CMonthCalendar | w2p_Output_MonthCalendar
CConfig, w2p_Core_Config | w2p_System_Config
CPreferences, w2p_Core_Preferences | w2p_System_Preferences
CustomFields | w2p_Core_CustomFields
CW2pObject | w2p_Core_BaseObject
Mail | w2p_Utilities_Mail
w2Pacl | w2p_Extensions_Permissions
w2PajaxResponse | w2p_Extensions_AjaxResponse
w2p_Core_Dispatcher | w2p_System_Dispatcher
w2p_Core_Event | w2p_System_Event
w2p_Core_EventQueue | w2p_System_EventQueue
w2p_Core_HookHandler | w2p_System_HookHandler
w2p_Core_Module | w2p_System_Module
w2p_Core_Setup | w2p_System_Setup
w2p_Core_UpgradeManager | w2p_System_UpgradeManager
w2p_API_iCalendar | w2p_Output_iCalendar
CAdmin_User | CUser
CCalendar | CEvent
CFileFolder | CFile_Folder
CForumMessage | CForum_Message
CTaskLog | CTask_Log
CProjectDesignerOptions | CProjectDesigner
CRole | CSystem_Role
CSysKey | CSystem_SysKey
CSysVal | CSystem_SysVal
bcode | CSystem_Bcode
budgets | CSystem_Budget
smartsearch | CSmartSearch

If your `setup.php` names a removed class in `$config['mod_main_class']` or `$config['mod_setup_class']`, update it there too.

## Removed functions

The file `includes/deprecated_functions.php` held 66 functions. Use the replacement on the right; where there is none, the feature is gone from the core system.

### Database

`w2p_Database_Connection` replaces the `db_*` helpers. Create one from the global ADODB connection:

```
$connection = new w2p_Database_Connection($GLOBALS['db']);
$connection->exec($sql);
$id = $connection->insert_id();
```

Removed | Use instead
----- | -----
db_connect() | `$connection->connect()`
db_error(), db_errno() | `$connection->error()`, `$connection->errno()`
db_exec() | `$connection->exec()`
db_insert_id() | `$connection->insert_id()`
db_free_result(), db_num_rows() | `$connection->free_result()`, `$connection->num_rows()`
db_fetch_row(), db_fetch_assoc(), db_fetch_array(), db_fetch_object() | `$connection->fetch_row()`, `->fetch_assoc()`, `->fetch_array()`, `->fetch_object()`
db_escape() | `$connection->escape()`
db_version() | `$connection->version()`
db_unix2dateTime(), db_dateTime2unix() | `$connection->unix2dateTime()`, `->dateTime2unix()`

Better still, build queries with `w2p_Database_Query` inside your module's class, as the [Module Building Guide](/docs/module-building-guide.html) recommends.

### Sessions

Removed | Use instead
----- | -----
w2PsessionStart(), w2PsessionRead(), w2PsessionWrite(), w2PsessionDestroy(), w2PsessionGC(), w2PsessionConvertTime() | the matching method on `w2p_System_Session` (`start()`, `read()`, `write()`, `destroy()`, `gc()`, `convertTime()`)
w2PsessionOpen(), w2PsessionClose() | none needed

### Projects, tasks and users

Removed | Use instead
----- | -----
showtask(), showtask_pd(), showtask_pr() | showtask_new()
findchild(), findchild_pd(), findchild_pr() | findchild_new()
constructTaskTree(), constructTaskTree_pd() | buildTaskTree()
getStructuredProjects() | `CProject->getStructuredProjects()`
getProjects() | `CProject->getProjects()`
canTaskAccess() | `CTask->canAccess()`
get_dependencies_pd() | `CTask->getDependencyList()`
taskstyle_pd() | w2pFindTaskComplete()
w2PgetUsername() | `CContact::getContactByUsername()`
w2PgetUsernameFromID() | `CContact::getContactByUserid()`
makePass() | `w2p_Authenticators_SQL->createNewPassword()`

### Display and helpers

Removed | Use instead
----- | -----
buildHeaderNavigation() | `$AppUI->getTheme()->buildHeaderNavigation()`
styleRenderBoxTop(), styleRenderBoxBottom() | `$AppUI->getTheme()->styleRenderBoxTop()`, `->styleRenderBoxBottom()`
w2PgetCleanParam() | w2PgetParam()
smart_slice() | dumb_slice()
getSpaces() | str_repeat()
remove_invalid() | array_filter()
atoi() | an `(int)` cast
w2PcheckCharset() | none; the system is always UTF-8
strJpGraph() | none

### Removed with no replacement

w2p_check_url(), findchilddept_comp(), showchilddept_comp(), show_st_project(), find_proj_child(), contextHelp(), w2PcontextHelp(), cleanText(), showFVar(), resource_presave(), resource_postsave(), the clash_* functions (clash_process(), clash_mail(), clash_accept(), clear_clash(), clash_cancel()) and __extract_from_tasks6().

The contact self-update request is gone: `updatecontact.php`, `do_updatecontact.php`, `CContact::getUpdateKey()`, `clearUpdateKey()`, `notify()`, `updateNotify()`, `getContactByUpdatekey()` and `clearOldUpdatekeys()`, `w2p_Output_EmailManager::getContactUpdateNotify()` and `__extract_from_contact_controller()`. Migration 074 drops `contacts.contact_updatekey` and `contacts.contact_updateasked`; `contacts.contact_lastupdate` stays.

## Other changes that affect modules

### Form tokens (CSRF)

Every `dosql` POST and every `a=do_*` / `a=domodsql` request must carry the session's form token as `__nonce`. Without it, the request is redirected with "Your form has expired or did not come from this site". The failure is silent for scripts: an AJAX call gets the whole redirect page back.

* **POST forms:** nothing to do. `w2p_add_form_tokens()` adds the token to every `<form method="post">`.
* **AJAX posts** (`$.ajax`, `$.post`, `fetch`) to a `dosql` handler, and forms built in JavaScript: send the token yourself, for example `__nonce: '<?php echo $AppUI->getFormToken(); ?>'`, as `modules/system/customfields/addedit.php` does.
* **GET links that change data:** append `&__nonce=` plus the token, or better, make them POST forms.
* **Handlers that change data outside `dosql`/`do_*`**, for example a configure page that saves on POST, must call `$AppUI->checkFormToken()` themselves.

### Module access is checked before your handler runs

`index.php` now refuses a request unless the module is active and the user can access it (`$AppUI->isActiveModule($m) && canAccess($m)`). This applies to `dosql` POSTs, `a=do_*` requests and ordinary page loads, and a refused request is redirected to the access-denied page. A user who can't open your module can no longer reach its handlers or its pages, and an add-on that never called `canAccess()` itself is no longer open to everyone. Only the public pages, the `m=admin` and `m=calendar` stubs and a few self-service handlers (a user changing their own details or preferences) are exempt.

This is a gate and not a replacement for your own checks. Keep calling `canEdit()`, `canCreate()` and `canDelete()` on the object in every handler, and check that your module's permissions are set up in `setup.php`, because a role without access to the module now stops at the door.

### One theme: Bootstrap 5.3

The w2p-snowball and wps-redmond themes, the per-user "User Interface Style" preference and the system `host_style` setting are gone. The interface style is always `bootstrap` (the `W2P_UISTYLE` constant in `base.php`).

- Put your module's HTML in templates and include them with `$AppUI->getTheme()->resolveTemplate('yourmodule/view')`. In v5.0 that looks in `style/bootstrap/` and then `style/_common/`; from v5.1 it also finds templates in your module's own `templates/` folder (see [Templates in your module](#module-templates-v51)).
- The core pages no longer use tables for layout. `w2p_Theme_TitleBlock` and `w2p_Theme_TabBox` render Bootstrap markup, and the theme maps the existing class names (`std`, `tbl`, `list`, `button`, `addedit` and others) onto Bootstrap styles. Use Bootstrap's own classes (`d-flex`, `btn btn-primary btn-sm`, `form-control`) for new markup.
- jQuery 1.7 is still loaded on every page. tipTip was too, until v5.1 replaced it with Bootstrap tooltips (see [Tooltips](#tooltips-v51)).

### PDF output is gone

The reports, Gantt charts and forums no longer produce PDFs; their old entry points show a message and redirect. Don't build on `w2p_Output_PDFRenderer` or the ezpdf library: both are scheduled for removal. Users can print to PDF from the browser.

### Translation files must be plain arrays

`locales/*/*.inc` and `modules/<module>/locales/*.inc` files are no longer run with `eval()`. A small parser reads them, and it accepts only quoted strings, `=>`, commas, whitespace and comments. An entry that contains anything else (a variable, a function call, concatenation) is skipped, not run, so that string falls back to English.

```
"Todo List"=>"Todo List",
"Add a Todo"=>"Add a Todo",
```

### Delete hooks only run when the delete is allowed

`w2p_Core_BaseObject::delete()` now calls `canDelete()` before it publishes `preDeleteEvent`. Your `hook_preDelete()` no longer runs, and can no longer remove related rows, when the delete is refused. Always call `parent::hook_preDelete()` and `parent::hook_postDelete()` from your overrides: the first records the id of the object being deleted, and the second uses it to remove the object's custom field values and write the history entry.

### Copies run their own hooks

`w2p_Core_BaseObject::duplicate()` returns a clone with its own query object and event dispatcher. Storing the copy now runs the copy's `hook_preCreate()`, `hook_postStore()` and the other hooks. Before, they ran on the original object.

### Database

- web2project removes `ONLY_FULL_GROUP_BY` from the session `sql_mode` when it connects, so queries written for MySQL 5 keep working on MySQL 8. New queries should still group correctly.
- The upgrader now reports SQL errors from the core migrations instead of hiding them. Test your module's `setup.php` install and upgrade on a strict-mode server.

### Custom fields

The Custom Field Editor offers Companies, Projects, Tasks, Calendar (events), Contacts and Users. Custom fields are looked up by module directory (`events`, not `Calendar`). Add On modules can't add their own custom fields through the editor yet.

`store()` only saves custom fields that were given a value. The add/edit form passes its posted values as before, but a `store()` from anywhere else (a bulk update, cron job, import or API call) now leaves the existing values alone, where it used to reset them to 0. If you store an object outside its form and want to set custom fields, call `setCustomFields(array('field_name' => $value))` before `store()`. Fields you leave out keep their values.

### Task trees

`CTask::getTaskTree($project_id, $task_id = 0, $task_status = 0)` takes a status. Pass `null` for tasks of every status.

### Escape what you print

`bind()` still runs `htmlentities()` on posted values, but the value is decoded again before it is saved, so the database holds the text as typed. Since v5.0 `bind()` and `w2PHTMLDecode()` use the same flags, so apostrophes are no longer saved as `&#039;`; migration 075 cleans up rows saved that way. Escape every name, title or other user text when you print it:

```
echo htmlspecialchars($todo->todo_title, ENT_QUOTES, 'UTF-8');
```

The core list and view helpers (`w2p_Output_HTMLHelper`, `w2p_Output_ListTable` and the view helper) now escape object names, owner names and project colours themselves. If your module put markup into a value that one of them prints, it now shows as text.

`w2PtoolTip($header, $tip)` builds a `title=""` tooltip, shown as plain text (from v5.1, as a Bootstrap tooltip set as text). Markup in the tip is turned into lines of text (a line per `<br>`, `<div>`, `<p>` or `<li>`, and "Label: value" for `<dt>`/`<dd>`), and the header is used as plain text.

### Search terms and sort orders

Don't put a request value into SQL by joining strings:

- For a search, use `w2p_Database_Query::quoteLike()`. It quotes the term and escapes `%` and `_`, so they match themselves: `$q->addWhere('todo_title LIKE ' . $q->quoteLike($search));`. Pass `'starts'` as the second argument for a starts-with match.
- For a sort column taken from the request, use `w2PsafeOrderBy($value, $default)`. It returns the value only when it is a column name (optionally `table.column`) with an optional `ASC` or `DESC`, and `$default` otherwise: `$q->addOrder(w2PsafeOrderBy(w2PgetParam($_GET, 'orderby', ''), 'todo_title'));`.
- Use `$q->quote()` for any other string, and cast ids with `(int)`.

### Restoring a failed save

When a save fails, the controller keeps the object in the session and the next edit page shows it again. Pass your page's own object to `$AppUI->restoreObject()`. It returns the held object only when it is the same class and id, so a failed save of one record is never shown, or saved again, on another record's form:

```
$obj = $AppUI->restoreObject($object);
if ($obj) {
    $object = $obj;
    $object_id = $object->getId();
} else {
    $object->load($object_id);
}
```

Called with no argument, it returns whatever is held, as before.

### Signature and behaviour changes

- `w2p_Core_BaseObject::loadFull($notUsed, $object_id)`: both parameters are required, which ends the PHP 8 deprecation logged on every request. An override must accept two parameters; it may give them defaults, as `CUser::loadFull($userId, $notUsed = null)` does. An older override with one parameter, such as `loadFull($riskId)`, is a fatal error on PHP 8, and because SmartSearch loads every active module's main class it breaks the header search for everyone. Rename such a method (for example to `loadWithDetails()`) and update its callers.
- `arraySelect()` and `arraySelectTree()` take the list by value, so you can pass an expression such as `arrayMerge(array(-1 => 'All'), $list)`. The selected option is matched as a string.
- `w2p_Database_Query::insertObject()` and `insertArray()` now write `0`, `false` (as 0) and `''` (for text columns). Only `null` is left out so the column default applies. Before, all of them were dropped, so an insert could differ from an update of the same object.
- `w2p_Core_BaseObject::$_event` is protected rather than private.
- `w2p_Exception_FileSystem` is now `w2p_Exceptions_FileSystem`, matching its folder. Catch the new name; the old one no longer exists.
- `w2p_Output_ListTable::addDividers('<prefix>_project')` prints a project heading for any key ending in `_project`, using the row's `project_name` and `project_color_identifier`, and "Not attached to a project" for 0. Before, only `file_project` worked.
- A `contacts_tab.view.<name>.php` file in your module now adds a tab to the contact page, as the other `*_tab.view.*` files do for their pages. Before, the contact page never showed them.
- Login names are unique (migration 077). `CUser::store()` reports a duplicate as "this user already exists" instead of a database error.
- `CForum_Message::canEdit()` and `canDelete()` allow only the message's author or a user with edit rights on System. On save, a new message always gets the current user as its author, and an edited one keeps its stored author.

## Changes in v5.0.1 and v5.1 {#changes-in-v51}

These don't stop a v5.0 module from loading, but they change what the core system does for you, and a few need a small update.

### Permission checks use the stored record (v5.0.1)

- `load()` reads the row, binds it, then calls `canView()`, so a `canView()` override can rely on every field of the row (an owner, a private flag, a project). When the check fails, `load()` returns `false` and leaves the object as it was, so always check its result. `getFailure()` says why: `w2p_Core_BaseObject::FAILURE_NOT_FOUND` or `FAILURE_FORBIDDEN`.
- `canViewStored()` (protected) says whether the user may view the record as it is stored. `bind()` fills the object from the request, so a `canEdit()` or `canDelete()` that only looks at `$this` checks what the request says, not the record it changes. Add the stored check to your overrides, as `CEvent` does:

```
public function canEdit()
{
    if (!parent::canEdit() || !$this->canViewStored()) {
        return false;
    }
    // your own checks
}
```

- `deleteWithProject($id, $project_id)` deletes one of a project's records when the project itself is deleted. It accepts the record by its `<prefix>_project` column even when the user couldn't view it on its own (another user's private record, for example); the delete right is still checked. `CProject::hook_postDelete()` uses it for the project's files, events and links.

### load() with an invalid id fails (v5.1)

`load(0)`, `load('')` and any id that isn't a positive integer now fail as not found. Before, `load(0)` on a loaded object reloaded that object's own row and returned `true`. Calling `load()` with no argument still reloads the object's own id.

### The Delete button sits at the bottom right (v5.1)

The core view and edit pages no longer list "delete ..." with the title block's links. `addDeleteButton()` stores the button, `show()` leaves it out, and `showDeleteButton()` prints it after the record's details, at their bottom right, away from the other buttons. `addCrumbDelete()` still works and keeps the button under the title. To match the core pages and still run on v5.0:

```
if (method_exists($titleBlock, 'addDeleteButton')) {
    $titleBlock->addDeleteButton('delete todo', $canDelete, $msg);
} else {
    $titleBlock->addCrumbDelete('delete todo', $canDelete, $msg);
}
$titleBlock->show();

// ...the record's details...

if (method_exists($titleBlock, 'showDeleteButton')) {
    $titleBlock->showDeleteButton();
}
```

Either way the button calls your page's `delIt()`.

### Gantt chart images (v5.1)

`w2p_Output_GanttImage::render($params, $widthFraction, $alt)` returns the chart's `<img>` and the script that sets its width. `$params` is the chart script's query (`m`, `a`, `suppressHeaders` and your own values); it is encoded for you. `$widthFraction` is the chart's share of the space it has on the page (its container, not the window), for example `0.95`. In the script that draws the chart, read the width with `w2p_Output_GanttImage::requestWidth(w2PgetParam($_GET, 'width', 600))`, which returns a whole number from 300 to 1400. This replaces building the image URL in JavaScript with `document.write()`.

```
echo w2p_Output_GanttImage::render(array(
    'm' => 'todos', 'a' => 'gantt', 'suppressHeaders' => 1,
    'project_id' => (int) $project_id,
), 0.95, $AppUI->_('Gantt Chart', UI_OUTPUT_RAW));
```

### Installing over existing tables (v5.1)

A site converted from dotProject, or one where a module was removed without dropping its tables, may already have your tables when `install()` runs. `w2p_Database_Query::createTableIfNotExists($table)` builds `CREATE TABLE IF NOT EXISTS`, so the install carries on instead of failing. Use it in place of `createTable()`, as the core History, Links and Resources modules do.

### Upgrades that touch a removable module's tables (v5.1)

History, Links and Resources can be removed, and removing them drops their tables. A migration or `upgrade()` that changes one of those tables must check that it exists first, or the upgrade stops there. In SQL, the core migrations (060, 072, 075 and 077) run each such statement only when `information_schema` finds the table:

```
SET @w2p_sql = IF((SELECT COUNT(*) FROM information_schema.tables
        WHERE table_schema = DATABASE() AND table_name = 'history') > 0,
    'UPDATE `history` SET ...', 'DO 0');
PREPARE w2p_stmt FROM @w2p_sql;
EXECUTE w2p_stmt;
DEALLOCATE PREPARE w2p_stmt;
```

### The old web2project theme is gone (v5.1)

`style/web2project` now holds only its `images/` folder, which the core system and Add On modules still load images from: `w2PfindImage()` looks in the active theme first, then there. The theme's header, footer, sign-in pages, `main.css` and `overrides.php` are removed. Templates resolve from `style/bootstrap`, then a module's own `templates/` folder, then `style/_common`, so don't link to anything else under `style/web2project`.

### Templates in your module (v5.1) {#module-templates-v51}

An Add On module can ship its templates in its own folder. `$AppUI->getTheme()->resolveTemplate('yourmodule/view')` looks in three places and uses the first file it finds:

1. `style/bootstrap/yourmodule/view.php`, a theme override
2. `modules/yourmodule/templates/view.php`, shipped with your module
3. `style/_common/yourmodule/view.php`

The part of the name before the first `/` is the module's folder, and the rest can include subfolders: `yourmodule/tabs/notes` is `modules/yourmodule/templates/tabs/notes.php`. A name with no `/`, such as `list`, skips the module step. A name can hold only letters, digits, `_` and `-` between single slashes; anything else, such as `..` or a `.php` extension, throws an `InvalidArgumentException`.

The template runs inside the page that includes it and sees that page's variables. Start every template with the same check as your other pages, so that a request straight to the file stops. The core templates in `style/_common/` have it from v5.1.

```
<?php
if (!defined('W2P_BASE_DIR')) {
    die('You should not access this file directly.');
}
```

v5.0 doesn't look in `modules/`. To keep supporting it, fall back to your own copy:

```
$template = $AppUI->getTheme()->resolveTemplate('yourmodule/view');
if (!file_exists($template)) {
    $template = W2P_BASE_DIR . '/modules/yourmodule/templates/view.php';
}
include $template;
```

### PHP 8.2: declare every property (v5.1)

The core system now runs without deprecation notices. `base.php` hides them (`E_DEPRECATED`), so test your module with `error_reporting(E_ALL)` to see your own. PHP 8.2 deprecates setting a property the class doesn't declare.

- Declare every property your class sets. A value your class works out itself and that isn't a column of its table (a total, a related list) also goes in `$_derivedProperties`: `bind()` then never fills it from a posted form, so `store()` can't be made to write it as a column. Give it an array default where you can, since `store()` never writes arrays. It doesn't write `null` either, unless it is asked to update nulls.

```
class CTodo extends w2p_Core_BaseObject
{
    public $todo_id = null;
    // ...the table's other columns...

    /** Hours per user, worked out by load(); not a column. */
    public $todo_hours = array();
    protected $_derivedProperties = array('todo_hours');
}
```

- `CUser::loadFull()` keeps the contact, company and department columns it reads in a protected array and returns them through `__get()`. `$user->contact_email` and `isset($user->contact_email)` work as before, but `get_object_vars()` and `property_exists()` don't see them.
- `w2p_Output_Email_Template::render($message, $fields)` takes an array of fields as well as an object. To add a value for a template, put it in the array (`$fields = get_object_vars($obj); $fields['forum_name'] = $name;`) instead of setting a new property on the object. Array and object values are skipped, and `null` becomes an empty string.
- A listener subscribed to an event on every resource (`subscribe($listener, '*', 'postStoreEvent')`) now gets the `w2p_System_Event`, as other listeners do. Before, it got the event's name.

### Custom fields (v5.1)

- Custom field values are escaped wherever the core system prints them, and a web link field only links http, https, ftp and mailto addresses. Markup stored in a value shows as text.
- Deleting a custom field also deletes the values saved for it and its select options.

### w2p_Database_Query (v5.1)

The query class is a new, Clear BSD class in v5.1. It has the same methods and gives the same results for everything the core system does with it. A module may notice these differences:

- `updateArray()` and `updateObject()` run nothing, and return `false`, when the key isn't among the fields written (it's missing, starts with `_`, or is an array or an object) or when there is nothing else to change. Before, the first case updated every row the other conditions allowed, and the second ended in a `count()` TypeError. As before, `updateObject()` writes the key as an integer and `updateArray()` escapes it.
- `updateArray()` writes `null`, `''` and `false` as SQL `NULL`. Before, it wrote the text `'NULL'`. An empty value for a column that can't be `NULL` now makes the update fail.
- When the query fails, `loadHashList()`, `loadHash()`, `loadColumn()` and `loadObject()` now do what `loadList()` and `loadResult()` already did: log the failure, tell the user "Some information could not be loaded", clear the query and return their empty value. `loadObject()` also sets the object to `null`. A failed statement no longer stays on the query object for its next use.
- `loadObject()` given an object runs its query once, not twice.
- `clear()` also empties the HAVING criteria. `includeCount()` still stays set after `clear()`.
- `createDatabase()`, `DDcreateTable()` and `DDcreateIndex()` are deprecated. They raise a notice and return `false`; on v5 they always failed, because ADOdb has no data dictionary for mysqli. Use `createTable()` or `createTableIfNotExists()`. They will be removed in v6.0.
- The SQL is MySQL's whatever the `dbtype` setting says; the Oracle variants are gone.
- A failed statement's log line names only its table, the id its WHERE clause names, and the kind of error, such as `query failed: todos, id 12: invalid value (1366)`. It no longer contains the SQL.

### Saving with an id that isn't a single value (v5.1)

`store()` refuses an id that is an array or an object, as `bind()` produces from a form posted with `todo_id[]=12`. The save fails as invalid, with a message on the id field, and nothing is written. Before, the update had no condition on the id and changed every row of the table.

### Reporting database errors (v5.1)

Don't show or log `$connection->error()` or `$db->ErrorMsg()`: the database's message can quote the values being saved, such as "Duplicate entry 'alice@example.com'". Use `failureDescription($table, $id)`, which gives the table, the id when you pass a whole number, and the kind of error with its number:

```
if (!$q->exec()) {
    $connection = new w2p_Database_Connection($GLOBALS['db']);
    $AppUI->setMsg($connection->failureDescription('todos', (int) $todo_id), UI_MSG_ERROR);
}
```

That shows, for example, "todos, id 12: duplicate value (1062)". It returns an empty string when the last statement didn't fail. `w2p_Database_Connection::errorKind($errno)` gives the kind for an error number. `store()` and `delete()` already log failures this way.

### The database connection runs in UTC (v5.1)

web2project stores dates and times in UTC (`dbfnNowWithTZ()`). The connection now runs in UTC too (`SET SESSION time_zone = '+00:00'`), so `NOW()`, `UNIX_TIMESTAMP()` and `CURRENT_TIMESTAMP` defaults agree with the stored values whatever the server's own time zone is. If your module compared stored times with `NOW()` and corrected for the server's offset, remove the correction. A module that opens its own connection should set the same time zone.

### addField() and alterField() are no longer deprecated (v5.1)

`w2p_Database_Query::addField($name, $definition)` and `alterField($name, $definition)` add an `ADD` or `CHANGE` clause to the `ALTER TABLE` that `alterTable()` starts. They raised "deprecated in v3.0" notices with no replacement; from v5.1 they don't, so use them in `upgrade()`:

```
$q = new w2p_Database_Query();
$q->alterTable('todos');
$q->addField('todo_reference', 'varchar(64) NOT NULL DEFAULT ""');
$q->exec();
```

`dropField()`, `addIndex()`, `addPrimary()`, `dropIndex()` and `dropPrimary()` are still deprecated.

### Labels, required fields and autocomplete (v5.1)

- `addLabel($label, $fieldName)` and `showLabel($label, $fieldName)` on the form and view helpers take the field's name as a second argument and write `for="..."`, so the label names the field for screen readers and clicking it moves to the field. `FormHelper::addField()` gives text fields, text areas and the URL, birthday and private fields their name as their id, unless you pass one. Pass the name for every label that sits next to a control, and give hand-written controls a matching id.
- `$form->setRequired(array('todo_title', 'todo_project'))` marks fields the form won't save without: their labels get an asterisk and their controls `aria-required="true"`. Call `$form->showRequiredLegend()` at the top of the form to print "* Required field". It doesn't validate anything; your checks and `isValid()` still do.
- `$form->setAutocomplete(array('contact_email' => 'email'))` adds `autocomplete` tokens, for forms about the user's own details.
- A class you pass to `addField()` is added to the field's own class instead of producing a second `class` attribute, and select fields keep the options you pass.

### Validation messages (v5.1)

`isValid()` errors in the core classes now read like "Name is required." instead of "CTodo::store-check failed - todo name is not set", and are keyed by the column, so a form can find the field. Use the protected `fieldError($field, $message, $label)` in your own `isValid()`:

```
if ('' == trim($this->todo_title)) {
    $this->fieldError('todo_title', 'fieldRequired', 'Title');
}
```

`$message` is a locale key with `%s` for the label: `fieldRequired`, `fieldInvalid`, `fieldInUse`, `fieldTooLong`, `fieldUrlScheme`, `fieldHexColour`, `fieldPositive` and others in `locales/en/common.inc`. `getFailure()` returns, besides `FAILURE_NOT_FOUND` and `FAILURE_FORBIDDEN`, `FAILURE_INVALID` (isValid() failed), `FAILURE_CONFLICT` (dependent records, or a duplicate value) and `FAILURE_DATABASE` (the query failed). `store()` checks `canEdit()` or `canCreate()` before any pre-save event or hook runs, so a refused save changes nothing; to say why you refused, record it in your override with `$this->fail(self::FAILURE_FORBIDDEN, 'todo_owner', $message)`.

### Filters and selects (v5.1)

A select, radio button or checkbox that submits its form when it changes acts at the first arrow key or Space press for keyboard users. The core lists no longer do that:

- Add `data-w2p-autosubmit` to a filter select. The theme submits its form at once for a mouse or touch choice, and on Enter or when focus leaves for a keyboard change. `addFilterCell()` does this for you.
- Give checkbox and radio groups an *Apply* button, and anything that changes data a button of its own.
- `addFilterCell()` and `addSearchCell()` add one cell with the field inside its `<label>`. If you build filter cells yourself, wrap the field in its label the same way. `show()` now writes the title block's cells left to right as they appear; the first cell you add is still the rightmost one.

### Tooltips (v5.1)

The theme turns every `span[title]` into a Bootstrap tooltip, set as text, never as markup. It opens on hover and when the link or control around it gets focus; a span with neither becomes focusable itself; Escape closes it. `lib/jquery/jquery.tipTip.js` is no longer loaded. If your page adds rows after it loads, call `w2pTooltips()` afterwards; the old name, `w2pTipTip()`, still works.

### Names for images, links and columns (v5.1)

- `w2PshowImage()` uses the title as the image's alt text when you give no alt. An icon-only link needs a name: an alt on its image, or an `aria-label` on the link.
- `w2PpriorityIcon($priority, $sysval)` returns the priority arrow with its level as text, such as "Priority: high".
- `w2p_column_title($name)` prints a column title, and gives P, U and Ref their full word. `ListTable` uses it, names icon columns and gives an untitled column a visually hidden name from its field.
- `w2p_Theme_TitleBlock::setObjectName($name)` names the record in the page's `<title>`, for example "View Todo: Order cabinets - web2Project".

### Links that open a new window (v5.1)

Put `w2p_new_window_note()` inside a link with `target="_blank"`, after its text: it adds a visually hidden "(opens in a new window)". For a button, start its `aria-label` with its visible text and add `w2p_new_window_text()`. Links from `w2p_url()` and `w2p_textarea()` already have it, and `rel="noopener"`.

### Text width and status colours (v5.1)

- `.w2p-prose`, `.w2p-description` and `.w2p-details > dd` wrap at about 77 characters a line. Put long text such as descriptions in one of them.
- For status text, use the classes instead of inline colours, which fail the contrast minimum: `w2p-late`, `w2p-on-time`, `w2p-text-danger`, `w2p-text-success` and `w2p-text-muted`.
- `bestColor()` picks the text colour with the higher WCAG contrast against a project colour; `w2PrelativeLuminance($colour)` is new.

### Removed scripts and pages (v5.1)

- The hidden `thread` and `thread2` frames, and `modules/public/date_format.php` behind them, are gone. A module that loaded pages into `thread` needs a frame of its own.
- `testURL()` is gone from the company, department and link forms (with `modules/companies/addedit.js` and `modules/links/addedit.js`). The `[test]` link after a URL field from `FormHelper` is handled by the theme for every form.
- `popCalendar()` and `setCalendar()` (tasks' `viewgantt.php`) and `popEmailContacts()`, `setEmailContacts()` and `emailNumericCompare()` (tasks' `view.js`) are gone; nothing called them.
- Pages no longer put the cursor in the first text field on load, except add/edit pages (`a=addedit...`).

### Module requirements (v5.1)

System Admin checks the `requirements` in your `setup.php` `$config` before it installs or upgrades the module, through the new public `meetsRequirements()`, so `install()` and `upgrade()` don't have to. Override `_meetsRequirements()` rather than the deprecated `_checkRequirements()`. When `install()`, `upgrade()` or `remove()` returns false without an error, the page says "Module install failed" (or upgrade, remove).

### Addresses (v5.1)

`w2p_Output_HTML_ViewHelper::showAddress($prefix, $object)` prints the address with a small *Map* link to Google Maps, and nothing at all when the address is empty. `addAddress()` returns the same markup.

### Other changes (v5.1)

- `w2p_Output_EmailManager::notifyPasswordReset()` is deprecated in favour of `notifyPasswordResetLink()`; the lost password form now sends a link.
- These methods lost the default values on parameters that come before required ones, which PHP 8 ignored anyway: `w2p_Database_Connection::connect()`, `CDepartment::loadOtherDepts()`, `getContactList()` and `getDepartmentList()`, `CProject::getContacts()`, `getForums()` and `getTaskLogs()`, `CTask_Log::updateTaskSummary()`, `CTask::getTaskDepartments()`, `getContacts()`, `getTaskContacts()` and `remind()`, and `CFile_Folder::getFileCountByFolder()`. Pass every argument.
- `CUser::storeFromDirectory()` and `CContact::storeFromDirectory()` create a user or contact that a directory (LDAP, PostNuke) has verified, whatever the public sign-up setting.
