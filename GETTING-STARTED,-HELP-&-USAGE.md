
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
Octosuite can also be used with command line arguments, to do so, simply run `octosuite --help` in your terminal, to see all available flags and options.
```
usage:
    Basic Usage
    ===========

        Get User Profile Info
        ---------------------
        octosuite --method user_profile --username <username>

        Get User Repos
        --------------
        octosuite --method user_repos --username <username>

        Get Organi[sz]ation Profile Info
        -----------------------------
        octosuite --method org_profile --organization <organization_name>

        Get Organi[sz]ation Repos
        -----------------------------
        octosuite --method org_repos --organization <organization_name>


        Get Repo Profile Info
        ---------------------
        octosuite --method repo_profile --username <username> --repository <repo_name>

        Get Repo Forks
        --------------
        octosuite --method repo_forks --username <username> --repository <repo_name>



    Searching
    =========

        Search Users
        ------------
        octosuite --method users_search --query <query>


        Search Issues
        -------------
        octosuite --method issues_search --query <query>


        Search Commits
        --------------
        octosuite --method commits_search --query <query>


        Search Topics
        -------------
        octosuite --method topics_search --query <query>


        Search Repositories
        -------------------
        octosuite --method repos_search --query <query>

    Log Management
    ==============

        View logs
        ---------
        octosuite --method view_logs

        Read log
        --------
        octosuite --method read_log --log-file <log_file>

        Delete log
        ----------
        octosuite --method delete_log --log-file <log_file>

        Clear logs
        ----------
        octosuite --method clear_logs

    CSV Management
    ==============

        View CSV
        ---------
        octosuite --method view_csv

        Read CSV
        --------
        octosuite --method read_csv --csv-file <csv_file>

        Delete CSV
        ----------
        octosuite --method delete_csv --csv-file <csv_file>

        Clear CSV's
        -----------
        octosuite --method clear_csv


OCTOSUITE: Advanced GitHub osint framework — by
Richard Mwewa | https://about.me/rly0nheart

options:
  -h, --help            show this help message and
                        exit
  -m {user_email,user_profile,user_repos,user_gists,user_orgs,user_events,user_subscriptions,user_following,user_followers,user_follows,org_profile,org_repos,org_events,org_member,repo_profile,repo_contributors,repo_stargazers,repo_forks,repo_issues,repo_releases,repo_path_contents,users_search,issues_search,commits_search,topics_search,repos_search,view_logs,read_log,delete_log,clear_logs,view_csv,read_csv,delete_csv,clear_csv,about,author}, --method {user_email,user_profile,user_repos,user_gists,user_orgs,user_events,user_subscriptions,user_following,user_followers,user_follows,org_profile,org_repos,org_events,org_member,repo_profile,repo_contributors,repo_stargazers,repo_forks,repo_issues,repo_releases,repo_path_contents,users_search,issues_search,commits_search,topics_search,repos_search,view_logs,read_log,delete_log,clear_logs,view_csv,read_csv,delete_csv,clear_csv,about,author}
                        method
  -u USERNAME, --username USERNAME
                        username
  -uB USERNAME_B, --username_b USERNAME_B
                        username_B (used with
                        user_follows)
  -o ORGANIZATION, --organization ORGANIZATION, --organisation ORGANIZATION
                        organi[sz]ation name
  -r REPOSITORY, --repository REPOSITORY
                        repository name
  -p PATH_NAME, --path_name PATH_NAME
                        path name (used with
                        repo_path_contents)
  -q QUERY, --query QUERY
                        query (used with search
                        methods)
  -l LIMIT, --limit LIMIT
                        output limit (used with
                        methods that return results
                        in bulk) (default: 10)
  -c, --colors, --colours
                        specify to run octosuite cli
                        with colo[u]rs enabled
  --csv_file CSV_FILE   csv file (used with csv
                        management methods)
  --log_file LOG_FILE   log file (used with logs
                        management methods)
  --log-to-csv          log output to a csv file
```