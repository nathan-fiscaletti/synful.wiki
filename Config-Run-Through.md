`(This section is currently deprecated. While most of these setting still exist and have the same effect, the file structure has been drastically changed. An update to this documentation will be coming soon)`
## `[system]`

|Setting|Effect|
|---|---|
|standalone|Will force the system to run in `Standalone` mode. (Read more at: [Running Synful](https://github.com/nathan-fiscaletti/synful/wiki/Running-Synful))|
|ip|The IP Address to run the system on when running in `Standalone` mode.|
|port|The port to run the system on when running in `Standalone` mode.|
|multithread|If set to `true`, when running in `Standalone` mode, the system will run with multithread support.|
|color|If set to `true`, the system will enable console color codes when runnin in `Standalone` mode.|
|main_database|The main database to use from the `[sql_databases]` section for storing API Keys and other framework related data.|
|production|If set to false, line numbers and file names will be displayed with errors.|

## `[sql_databases]`

|Setting|Effect|
|---|---|
|Database|This section is used for storing database definitions. See [Configuring Your API](https://github.com/nathan-fiscaletti/synful/wiki/Configuring-your-API) for more info.|


## `[files]`
|Setting|Effect|
|---|---|
|log_to_file|If set to `true`, logs will be stored in a file.|
|logfile|The log file to use for storing logs.|
|split_logfiles|If set to `true`, log files will be split to keep file sizes small. Each new log will be appended with a `.x` where `x` is the number of the log file.|
|max_logfile_lines|The maximum number of lines to allow a log file to have before creating a new one|

## `[security]`

|Setting|Effect|
|---|---|
|allow_public_requests|If set to `true`, public requests will be allowed on the server. If not, both public and private requests will require API Keys to be accessed.|
|name|The name to use when generating the initial Master Key|
|email|The email to use when generating the initial Master Key|

## `[default_permissions]`
|Setting|Effect|
|---|---|
|put_data|If set to `1`, users will have `put` access on the API by default. Permissions can be changed later per user.|
|get_data|If set to `1`, users will have `get` access on the API by default. Permissions can be changed later per user.|
|mod_data|If set to `1`, users will have `mod` access on the API by default. Permissions can be changed later per user.|

