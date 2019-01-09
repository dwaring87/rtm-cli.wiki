
## Options


### Plain Output: `--plain`, `-p`

Display output text without any styling and/or colors.  This option overrides
the default in the configuration files.

**Note:** This option overrides `--color`, if provided, and will disable the
status/spinner text.

**Default:** Display styled/colored output.


### Styled Output: `--color`, `-c`

Force the display of output text using special styling and/or colors.  This
option overrides the default in the configuration files.

**Default:** Display styled/colored output.


### Status Text: `--status`, `-s`

Toggle the display of the status/spinner text messages.  This option will
toggle the default value in the configuration files.

**Note:** When status messages are disabled, error messages will not be displayed
and any errors encountered will be silently ignored.

**Default:** Display status/spinner messages.


### Completed Tasks: `--completed [value]`, `-x [value]`

Specify how completed tasks should be displayed.  This option overrides the
default in the configuration files.  Valid values include:

| Value | Description |
| :---: | ----------- |
| true | Display all completed tasks |
| false | Don't display any completed tasks |
| n > 0 | Display tasks completed within `n` days |

**Default:** 7


### Hide Tasks Due in Future: `--hideDue [value]`, `-d [value]`

Hide tasks with due dates more than `value` days in the future.  This option
overrides the default in the configuration files.  Valid values include:

| Value | Description |
| :---: | ----------- |
| false | Do not hide any tasks based on due date |
| n > 0 | Hide tasks with due dates more than `n` days from today |

**Default:** false


### Configuration File: `--config [file]`, `-f [file]`

Specify a configuration file to use.  Properties in this file will override the
default configuration properties (including the default `rtm-cli` configuration 
properties as well as those found in the default user configuration files:  
`$HOME/.rtm.json` and `$HOME/.rtm.config.json`).  RTM User information will be 
stored in this file.

**Default:** `$HOME/.rtm.json` and `$HOME/.rtm.config.json`


### Verbose Logging: `--verbose`, `-v`

With this flag set, a full stack trace will be printed when an uncaught exception 
occurs.

**Default:** false


### Version Information: `--version`, `-V`

Display RTM CLI version


### Help: `--help`, `-h`

Display Usage Information



## Commands


### Add a Task: `add`, `a`

`add` `[Task Name]`

The `Task Name` can use RTM's [Smart Add Syntax](https://www.rememberthemilk.com/help/answer/basics-smartadd-howdoiuse).
Additionally, to minimize the need to escape special characters at the command line,
the following properties can be specified:

  - priority as `p:{priority}`
  - list as `l:{list}`
  - tags as `t:{tag1} t:{tag2}`
  - due date as `due:{due date}`

If `Task Name` is not provided, a prompt allowing multiple new task entries
will be displayed.  Enter a blank line to finish adding new tasks.

Examples:
```
> add Buy Milk ^tomorrow !2 #Shopping
> add Feed The Cat today p:1 l:Chores t:pets *daily
```


### Add a List: `addList`, `al`

`addList` `[List Name]` `[Smart List Filter]`

This command will add a new empty List to the User's account or if a
`Smart List Filer` is provided, a Smart List using the provided
[advanced search criteria](https://www.rememberthemilk.com/help/?ctx=basics.search.advanced)
will be created.

If no arguments are provided, a prompt allowing multiple new list names
will be displayed.  Enter a blank line to finish add new lists.

Examples:
```
> addList Bills
> addList Important priority:1 OR priority:2
```


### Add Tags to a Task: `addTags`, `at`

`addTags` `[index]` `[tags...]`

This command will add one or more tags to a Task.  Tasks are referenced by index
number, which are displayed when listing tasks.  Multiple tags can be provided
as arguments to this command.

If no arguments are provided, a prompt allowing multiple task indices and tags
to be entered will be displayed.  Enter a blank line to finish adding tasks and
tags.

Examples:
```
> addTags 1 rent
> addTags 5 rent bills
```



### Archive a List: `archiveList`, `arl`

`archiveList` `[name]`

This command will archive the List matching the provided `name` from the User's
account.  Any tasks remaining in the List will be archived with the List.

**Note:** This command will fail if there is more than one List matching the
provided list name.

If no list name is provided, a prompt allowing for multiple list names to be
entered will be displayed.  Enter a blank line to finish adding list names.

Example:
```
> arhiveList Bills
```


### Complete a Task: `comp`, `x`

`comp` `[indices...]`

This command will mark the Tasks as complete.  Tasks are referenced by index
number, which are displayed when listing tasks.  Multiple task indices can be
provided as arguments to this command.

If no arguments are provided, a prompt allowing multiple task indices to be
entered will be displayed.  Enter a blank line to finish adding task indices.

Examples:
```
> comp 15
> comp 1 9 8
```


### Decrease Task Priority: `decPri`, `-`

`decPri` `[indices...]`

This command will decrease the priority of the Tasks by 1.  Tasks are referenced
by index number, which are displayed when listing tasks.  Multiple task indices
can be provided as arguments to this command.

If no arguments are provided, a prompt allowing multiple task indices to be
entered will be displayed.  Enter a blank line to finish adding task indices.

Examples:
```
> decPri 15
> decPri 1 9 8
```


### Set Task Due Date: `due`

`due` `[index]` `[due date]`

This command will set the Due Date of a Task.  Tasks are referenced by index
number, which are displayed when listing tasks.  Due Dates can be entered in any
format that [RTM can parse](https://www.rememberthemilk.com/help/answer/basics-basics-dateformat).

If no arguments are provided, a prompt allowing multiple task and due dates to be
entered will be displayed.  Enter a blank line to finish adding tasks and due dates.

Examples:
```
> due 1 tomorrow
> due 15 May 12
> due 3 days
```


### Edit Task Name: `edit`

`edit` `[new task name]`

This command will change the name of a Task.  Tasks are referenced by index
number, which are displayed when listing tasks.

If no arguments are provided, a prompt allowing multiple task indices and names
to be entered will be displayed.  Enter a blank line to finish adding indices
and names.

Example:
```
> edit 1 Buy More Milk
```


### Increase Task Priority: `incPri`, `+`

`incPri` `[indices...]`

This command will increase the priority of the Tasks by 1.  Tasks are referenced
by index number, which are displayed when listing tasks.  Multiple task indices
can be provided as arguments to this command.

If no arguments are provided, a prompt allowing multiple task indices to be
entered will be displayed.  Enter a blank line to finish adding task indices.

Examples:
```
> incPri 15
> incPri 1 9 8
```


### Display all Lists: `lists`, `l`

This command will display the names of all Lists.  If the List is a 'Smart List',
the search criteria will be displayed alongside the list name.


### Login: `login`

This command will remove any saved RTM user information and start the
login procedure.  An Auth URL will be displayed and opened in the User's
browser.  This URL will ask the User to grant **RTM CLI** access to their
account.  Once authorized, the user's information (id, username, full name
and an Auth Token provided by RTM) will be saved locally (`$HOME/.rtm.json`
by default).


### Logout: `logout`

This command will remove any saved RTM user information.  Any future requests
to the RTM API Server will require the User to login again.


### List Tasks By List, Priority: `ls`

`ls` `[filter]`

This command will display the User's tasks sorted first by List then by
priority.  A filter, using RTM's [Advanced Search Syntax](https://www.rememberthemilk.com/help/?ctx=basics.search.advanced)
can be used to filter the tasks displayed.

Examples:
```
> ls
> ls priority:1 AND list:Work
```

![](https://raw.githubusercontent.com/dwaring87/rtm-cli/master/screens/ls.png)


### List Tasks By Due Date, Priority: `lsd`

`lsd` `[filter]`

This command will display the User's tasks sorted first by Due Date (with
tasks without a due date shown first) then by priority.  A filter, using RTM's
[Advanced Search Syntax](https://www.rememberthemilk.com/help/?ctx=basics.search.advanced)
can be used to filter the tasks displayed.

Examples:
```
> lsd
> lsd priority:1 AND list:Work
```

![](https://raw.githubusercontent.com/dwaring87/rtm-cli/master/screens/lsd.png)


### List Tasks By Priority, Due Date: `lsp`

`lsp` `[filter]`

This command will display the User's tasks sorted first by priority then by
due date.  A filter, using RTM's [Advanced Search Syntax](https://www.rememberthemilk.com/help/?ctx=basics.search.advanced)
can be used to filter the tasks displayed.

Examples:
```
> lsp
> lsp priority:1 AND list:Work
```

![](https://raw.githubusercontent.com/dwaring87/rtm-cli/master/screens/lsp.png)


### Move Task to List: `move`, `mv`

`move` `[index]` `[list name]`

This command will move a Task to a different List.  Tasks are referenced by index
number, which are displayed when listing tasks.  The `list name` must be the
name of an existing List.

**Note:** This command will fail if there is more than 1 List matching the
new List name.

Example:
```
> move 1 Work
```


### Weekly Planner: `planner`

`planner` `[--start <sun, mon, today>]` `[--width <cols>]` `[filter]`

This command will display this week's Tasks in a weekly planner table.  

The `--start` option can be one of: `sun`, `mon`, or `today` and will set the 
first day of the planner.  

The `--width` option can be used to set the maximum width of the displayed 
planner.  This can be used when a TTY device is not being used and the 
display width cannot be calculated (ie when running the command via `cron`).

An optional `filter` can be used to filter the displayed tasks.

Any incomplete tasks with a due date before the start of the planner and tasks
without a set due date will be displayed below the planner.

Examples:
```
> planner
> planner --start mon NOT due:never   # Hide tasks with no due date set
```

![](https://raw.githubusercontent.com/dwaring87/rtm-cli/master/screens/planner.png)


### Postpone a Task: `postpone`, `pp`

`postpone` `[indices...]`

This command will postpone the due date of a Task by one day.  Tasks are referenced
by index number, which are displayed when listing tasks.  Multiple task indices
can be provided as arguments to this command.

Examples:
```
> postpone 1
> postpone 1 15 8
```


### Set Task Priority: `pri`, `p`

`pri` `[index]` `[priority]`

This command will set the priority of the tasks.  Tasks are referenced by index
number, which are displayed when listing tasks.  Acceptable priority values
include `1`, `2`, and `3` - any other value removes the priority from the task.

If no arguments are provided, a prompt allowing for multiple task and priority
inputs is displayed.  Enter a blank line to finish adding tasks/priorities.

Examples:
```
> pri 15 1
> pri 14 0
```


### Remove a Task: `remove`, `rm`

`remove` `[indices...]`

This command will remove the Tasks from the User's account.  Tasks are referenced
by index number, which are displayed when listing tasks.  Multiple task indices
can be provided as arguments to this command.

Examples:
```
> remove 1
> remove 1 15 8
```


### Remove a List: `removeList`, `rml`

`removeList` `[name]`

This command will remove the List matching the provided `name` from the User's
account.  Any tasks remaining in the List will be moved to the User's Inbox.

**Note:** This command will fail if there is more than one List matching the
provided list name.

If no list name is provided, a prompt allowing for multiple list names to be
entered will be displayed.  Enter a blank line to finish adding list names.

Example:
```
> removeList Bills
```


### Remove Tags From a Task: `removeTags`, `rmt`

`removeTags` `[index]` `[tags...]`

This command will remove one or more tags from the Task.  Tasks are referenced
by index number, which are displayed when listing tasks.  Multiple tags can be
provided as arguments to this command.

Examples:
```
> removeTags 1 bills
> removeTags 15 bills rent
```


### Rename a List: `renameList`, `mvl`

`renameList` `[old name]` `[new name]`

This command will change the name of the List from `old name` to `new name`.

**Note:** This command will fail if there is more than one List matching the
provided `old name`.

**Note:** This command is unable to rename a 'Smart List' (the RTM API
considers a 'Smart List' to be read-only).

Example:
```
> renameList Food Groceries
```


### Reset Task Index Cache: `reset`

This command will regenerate the cached lookup table used to reference a
specific task to an index number.  This is helpful when many tasks have
been deleted and the task indices are getting large.


### Set Task URL: `setUrl, su`

`setUrl` `[index]` `[url]`

This command will set the URL of the specified task.  Tasks are referenced by index
number, which are displayed when listing tasks.  When a task has a URL set, a `+` will 
be displayed after the task name in the output of the various listing functions (`ls`, etc).

If no arguments are provided, a prompt allowing for multiple task and URLs is displayed.  
Enter a blank line to finish adding tasks/URLs.

Examples:
```
> setUrl 15 www.google.com
> setUrl 14 https://www.yahoo.com
```


### Display all Tags: `tags`, `t`

This command will display all tag names associated with the User's tasks.  Next
to each tag will be the number of incomplete and complete Tasks for that tag.


### Un-Complete a Task: `uncomp`, `unc`

`uncomp` `[indices...]`

This command will mark the Task as incomplete.  Tasks are referenced by index
number, which are displayed when listing tasks.  Multiple task indices can be
provided as arguments to this command.

Examples:
```
> uncomp 1
> uncomp 15 8
```


### Display Task URL: `url`

`url` `[--open]` `[indices...]`

This command will display the URLs of the specified tasks.  Tasks are referenced by 
index numbers, which are displayed when listing tasks.  Multiple task indices can be 
provided as arguments to this command.

If the `--open` flag is provided, the URLs will be opened in your default browser.

Examples:
```
> url 14
> url --open 14 15
```


### Display RTM User Information: `whoami`

This command will display the cached RTM User information that is present in the 
current configuration file.