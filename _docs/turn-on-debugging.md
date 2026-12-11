---
layout: page
title: Turn on Debugging

category: "module building guide"
---

Debugging in web2project always seems more complicated than it is. That's because by default, we hide most of the error messages from regular users. After all, they don't know what the messages mean and phrases like "FATAL ERROR!! YOU'RE GOING TO DIE! RAR!" tend to make them nervous. That said, it's trivially easy to turn on debugging.

Within your web2project installation, open base.php and find this line (it should be in the first 10 lines):

```
ini_set('display_errors', 0);
```

and change it to this:

```
ini_set('display_errors', 1);
```

After that, navigate back to where you've had the problem. You should get an error message. It's not usually descriptive to non-developers but if you attach it to your bug report or forum post, it usually means something to us.

To turn off debugging, set display_errors back to zero:

```
ini_set('display_errors', 0);
```
## Database errors

From v5.1, a failed database statement is written to PHP's error log as its table, the record's id and the kind of error, for example `query failed: companies, id 12: invalid value (1366)`. The number is MySQL's error code. The log no longer holds the SQL or the database's own message, because both can contain the values being saved, such as an e-mail address.

To see the statement itself, ask whoever runs the database server to turn on its general or error log for a moment, for example `SET GLOBAL general_log = 'ON';` on MySQL or MariaDB, and turn it off again afterwards.
