
Octosuite has been installed succesfully!
To launch it, just run ``octosuite`` in your terminal, that should open a session.
> Or if you prefer to run it with command-line arguments, you can simply run `octosuite --help` this will return a help message and some basic examples for using OctoSuite with arguments

>> Upon launch, Octosuite will attempt to create 3 directories (.logs, output, downloads) if they don't already exist.
* .logs: is where the logs of each session will be kept.
* output: is where csv files will be kept.
* downloads: is where the source code from the ``source`` command will be stored.

Now it's time to start investigating.
Octosuite features work with subcommands.
The following are basic commands that will get you started.

## Basic commands
| Command | Description |
|---------|:-----------:|
| ls      | List contents of the current working directory   |
| cd      | Change current working directory   |
| help    | Help menu   |
| exit    | Close session|
| clear   | Clear screen |
| about   | Program info |
| author  | Author info |
***
The following are subcommands for the ``help`` command.
This means that you can use other commands together with ``help``.
>> The syntax for subcommands is 
``[core command]:[subcommand]``

### Example

To list all user investigation commands, you use the following command:
```
help:user
```

## Help subcommands
| Command | Description |
|---------|:-----------:|
| csv | List all csv management commands |
| org | List all organization investigation commands |
| logs    | List all logs management commands |
| repo    | List all repository investigation commands |
| user    | List all user investigation commands
| search  | List all target discovery commands
| source | (beta) List all source code downloaing commands (for developers)

# CLI
Octosuite can also be used with command line arguments, to do so, simply run `octosuite --help` in your terminal, to see all available flags and options