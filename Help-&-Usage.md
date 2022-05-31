Octosuite features support subcommands. The following are basic commands that will get you started with other commands.

## Basic commands
| Command | Description |
|---------|:-----------:|
| help    | Help menu   |
| exit    |Close session |
| clear   | Clear screen |
| about   | Program info |
| author  | Author info |
| version | Version info


> **Note**:
The following are subcommands for the 'help' command.
>> The syntax for subcommands is 
*[core command]:[subcommand]*.

**Example**:

To list all user investigation commands, you use the following command:
```
help:user
```

## Help subcommands
| Command | Description |
|---------|:-----------:|
| logs    | List all logs management commands |
| repo    | List all repository investigation commands |
| user    | List all user investigation commands
| search  | List all target discovery commands
| update  | List all program update management commands |

> **Note**:
If an invalid command is entered, Octosuite will not print out anything, it will instead return the command prompt, this will go on as long as invalid commands are being entered.