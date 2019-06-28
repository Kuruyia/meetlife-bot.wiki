This wiki serves to describe the different commands of this bot.  
Commands described here does **NOT** include the prefix that needs to be put before the command.

## Stuff to know
* Printing "upcoming meetings" means that those commands will only show meeting that are not over. However, terminated meetings are still available via the `info` command.
* Each argument in a command is separated by a space. However, putting double-quotes between a text with spaces will make it count as one argument. Ex: `Argument "Second argument"` - There are two arguments: **Argument** and **Second argument**.
* Commands that allows one to manage a meeting are limited to its owner, but also to members with the **Manage Messages** permission, referred in this wiki as "Moderation team". A message will be shown when the Moderator mode is active.

## Arguments format
* `<arg>` means the argument is mandatory.
* `[arg]` means the argument is optional.
* `[a/b/c]` means you have to choose between "a", "b" or "c".
* `[a: string/b: number]` means you can either enter a string or a number and that it will behave differently.