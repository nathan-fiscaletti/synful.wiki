> _Note: All configurations are stored in the `config/` folder._

### CommandLine.php
|Setting|Effect|
|---|---|
|commands|A list of classes that should be registered in the System as commands.|

### Files.php
|Setting|Effect|
|---|---|
|log_to_file|If set to `true`, logs will be stored in a file.|
|logfile|The log file to use for storing logs.|
|split_logfiles|If set to `true`, log files will be split to keep file sizes small. Each new log will be appended with a `.x` where `x` is the number of the log file.|
|max_logfile_lines|The maximum number of lines to allow a log file to have before creating a new one|

### RequestHandlers.php
|Setting|Effect|
|---|---|
|registered|A list of classes that should be registered in the System as RequestHandlers.|

### Security.php

|Setting|Effect|
|---|---|
|allow_public_requests|If set to `true`, public requests will be allowed on the server. If not, both public and private requests will require API Keys to be accessed.|

### System.php

|Setting|Effect|
|---|---|
|color|If set to `true`, the system will enable console color codes when runnin in `Standalone` mode.|
|production|If set to true, line numbers and file names will not be output with error messages.|
|display_errors|If set to true, fatal errors will be displayed.|
|pretty_responses|If set to true, JSON responses will be formatted using JSON_PRETTY_PRINT.|
|allow_pretty_responses_on_get|If set to true, JSON responses will be formatted using JSON_PRETTY_PRINT when the `pretty` $_GET parameter is passed.|
|global_middleware|An array of the global middleware to apply to all requests.|
|serializer|The default serializer to apply to all requests|

### SqlServers.php

See [Setting up Synful Databases](https://github.com/nathan-fiscaletti/synful/wiki/2.-Setting-up-Synful-Databases)