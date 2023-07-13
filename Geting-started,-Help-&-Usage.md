
Octosuite has been installed succesfully!
To launch it, just run ``octosuite`` in your terminal, that should open a session.

> Upon launch, Octosuite will attempt to check for updates and create 2 directories (.octosuite-logs, octosuite-output) if they don't already exist.
* .octosuite-logs: is where the logs of each session will be kept.
* octosuite-output: is where csv files will be kept.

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

# CLI
Octosuite can also be used with command line arguments, to do so, simply run `octosuite-cli --help` in your terminal, to see all available flags and options.
```
usage: 
    Basic Usage
    ===========

        Get User Profile Info
        ---------------------
        octosuite-cli --method user_profile --username <username>

        Get User Repos
        --------------
        octosuite-cli --method user_repos --username <username>

        Get Organisation Profile Info
        -----------------------------
        octosuite-cli --method org_profile --organisation <organisation_name>

        Get Organisation Repos
        -----------------------------
        octosuite-cli --method org_repos --organisation <organisation_name>

        
        Get Repository Profile Info
        ---------------------------
        octosuite-cli --method repo_profile --username <username> --repository <repo_name>

        Get Repository Forks
        --------------------
        octosuite-cli --method repo_forks --username <username> --repository <repo_name>
        
    
    
    Searching
    =========

        Search Users
        ------------
        octosuite-cli --method users_search --query <query>

        
        Search Issues
        -------------
        octosuite-cli --method issues_search --query <query>

        
        Search Commits
        --------------
        octosuite-cli --method commits_search --query <query>
        

        Search Topics
        -------------
        octosuite-cli --method topics_search --query <query>
        

        Search Repositories
        -------------------
        octosuite-cli --method repos_search --query <query>

    Log Management
    ==============

        View logs
        ---------
        octosuite-cli --method view_logs

        Read log
        --------
        octosuite-cli --method read_log --log-file <log_file>

        Delete log
        ----------
        octosuite-cli --method delete_log --log-file <log_file>

        Clear logs
        ----------
        octosuite-cli --method clear_logs

    CSV Management
    ==============

        View CSV
        ---------
        octosuite-cli --method view_csv

        Read A Specified CSV File
        -------------------------
        octosuite-cli --method read_csv --file <csv_file>

        Delete CSV
        ----------
        octosuite-cli --method delete_csv --file <csv_file>

        Clear All CSV Files
        -------------------
        octosuite-cli --method clear_csv
        

octosuite/octosuite-cli: An all-in-one GitHub open-source intelligence framework. — by Richard Mwewa (https://about.me/rly0nheart)

options:
  -h, --help            show this help message and exit
  -m {user_email,user_profile,user_repos,user_gists,user_orgs,user_events,user_subscriptions,user_following,user_followers,user_follows,org_profile,org_repos,org_events,is_org_member,repo_profile,repo_contributors,repo_stargazers,repo_forks,repo_issues,repo_releases,repo_path_contents,users_search,issues_search,commits_search,topics_search,repos_search,view_logs,read_log,delete_log,clear_logs,view_csv,read_csv,delete_csv,clear_csv,about}, --method {user_email,user_profile,user_repos,user_gists,user_orgs,user_events,user_subscriptions,user_following,user_followers,user_follows,org_profile,org_repos,org_events,is_org_member,repo_profile,repo_contributors,repo_stargazers,repo_forks,repo_issues,repo_releases,repo_path_contents,users_search,issues_search,commits_search,topics_search,repos_search,view_logs,read_log,delete_log,clear_logs,view_csv,read_csv,delete_csv,clear_csv,about}
                        method
  -a, --about           show program's about information
  -c, --colours, --colors
                        pass to run octosuite-cli with colours enabled
  -csv, --log-to-csv    log output to a csv file
  -f CSV_FILE, --file CSV_FILE
                        filename (used with logs/csv management arguments)
  -l LIMIT, --limit LIMIT
                        output limit (used with methods that return results in bulk) (default: 10)
  -o ORGANISATION, --organisation ORGANISATION, --organization ORGANISATION
                        organisation name
  -pn PATH_NAME, --path-name PATH_NAME
                        path name (used with repo_path_contents)
  -q QUERY, --query QUERY
                        query (used with search arguments)
  -r REPOSITORY, --repository REPOSITORY
                        repository name
  -u USERNAME, --username USERNAME
                        username
  -ub USERNAME_B, --username_b USERNAME_B
                        username_b (used with user_follows)
  -v, --version         show program's version number and exit
```