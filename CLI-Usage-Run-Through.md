> Note: You can add more commands in `\Synful\Util\CLIParser\Commands`.
      Once you add a new command, you need to register it in 
      `./config/CommandLine.php`.
> ```php
> return [
>     'commands' => [
>         . . .
>         \Synful\Util\CLIParser\Commands\MyCommand::class,
>     ];
> ];
> ```


**Usage: ./synful [options]**

Options:

#### External 

> _Note: These commands are run outside of the primary Synful process._

|Command|Alias|Parameters|Description|
|---|---|---|---|
|install|||Installs all dependencies for Synful and executes `./synful -ct` to create the default tables. For this to work properly, the default Synful database must already be configured. (See [Setting up Synful Databases](https://github.com/nathan-fiscaletti/synful/wiki/2.-Setting-up-Synful-Databases)|
|update|||Updates the dependencies for Synful|
|vagrant|||If a vagrant environment is already up, this will destroy it. If one is not up, this will bring up a new Vagrant environment|

#### API Key Management

|Command|Alias|Parameters|Description|
|---|---|---|---|
|-ck|-create-key|[auth] [name] [security_level] [whitelist_only]|Creates a new API key with the specified information.|
|-dk|-disable-key|[auth_or_id]|Disables a key (making it unable to be used) based on authentication handle or ID.|
|-ek|-enable-key|[auth_or_id]|Enables a key that has been disabled based on authentication handle or ID.|
|-lk|-list-keys||Outputs a list of all API Keys.|
|-rk|-remove-key|[auth_or_id]|Removes a key from the System based on authentication handle or ID.|
|-ta|-test-auth|[auth] [key]|Test authentication for an API key.|
|-uk|-update-key|[auth_or_id]|Generates a new private key for an API Key.|
|-w|-white-list-only|[auth_or_id] [value]|Enables or disables the 'White-List Only' Option for the specified key.|


#### Firewall Management

|Command|Alias|Parameters|Description|
|---|---|---|---|
|-f|-firewall-ip|[auth_or_id] [ip] [block_value]|Firewalls an IP Address on the specified key with the specified block value.|
|-sf|-show-firewall|[auth_or_id]|Lists firewall entries for a specific key.|
|-uf|-unfirewall-ip|[auth_or_id] [ip]|Removes the firewall entry for the specified ip on the specified key.|


#### Other Commands
|Command|Alias|Parameters|Description|
|---|---|---|---|
|-cl|-color|[bool]|Use to enable/disable console color at run time.|
|-ch|-create-handler|[name]|Creates a request handler with the specified name in src/Synful/RequestHandlers.|
|-cmw|-create-middleware|[name]|Creates a new Middleware implementation with the specified name in src/Synful/Util/MiddleWare.|
|-cs|-create-serializer|[name]|Creates a new Serializer implementation with the specified name in src/Synful/Util/Serializers.|
|-ct|-create-tables||Create the default MySql tables for Synful.|
|-h|-help||Displays usage and descriptions for all comamnd line parameters.|
|-hc|-hide-config|[bool]|Used to hide config change messages on initialization.|
|-lsql|-list-sql||Lists the Sql Servers and child databases stored in SqlServers.php|
|-lrh|-list-request-handlers||List all RequestHandlers currently registered in the System.|
|-o|-output|[level]|Minimizes output when creating or updating api keys. Must be set first.|