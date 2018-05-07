> _Note: All configurations are stored in the `config/` folder._

### CommandLine.json
|Setting|Effect|
|---|---|
|commands|A list of classes that should be registered in the System as commands.|

### RequestHandlers.json
|Setting|Effect|
|---|---|
|registered|A list of classes that should be registered in the System as RequestHandlers.|

### System.json

|Setting|Effect|
|---|---|
|color|If set to `true`, the system will enable console color codes when runnin in `Standalone` mode.|
|production|If set to true, line numbers and file names will not be output with error messages.|
|display_errors|If set to true, fatal errors will be displayed.|
|pretty_responses|If set to true, JSON responses will be formatted using JSON_PRETTY_PRINT.|
|allow_pretty_responses_on_get|If set to true, JSON responses will be formatted using JSON_PRETTY_PRINT when the `pretty` $_GET parameter is passed.|
|global_middleware|An array of the global middleware to apply to all requests.|
|serializer|The default serializer to apply to all requests|

### Databases.json

See [Setting up Synful Databases](https://github.com/nathan-fiscaletti/synful/wiki/2.-Setting-up-Synful-Databases)