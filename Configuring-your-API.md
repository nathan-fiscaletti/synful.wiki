`(This section is currently deprecated. While most of these setting still exist and have the same effect, the file structure has been drastically changed. An update to this documentation will be coming soon)`

Configuring your Synful API consists of two basic steps. 
* Setting up `config.ini`
* Creating your `Request Handlers`

---

#### Setting up `config.ini`
To start, let's open up the file labeled `config.ini`. For now we are just going to focus one section `[sql_databases]`. If you want a more in depth explanation of everything in `config.ini` please see [Config Run-through ](https://github.com/nathan-fiscaletti/synful/wiki/Config-Run-Through).

#### Configure the `[sql_databases]` section with your MySQL information. 
Each database is defined in the following format.

```ini
    Database-Name="['Database-Host-Name-Or-IP', 'Database-Username', 'Database-Password', 'Database-Name', Database-Port]"
```

_This string will later be parsed as JSON. (Please ensure you encapsulate fields with single quotes `'`, and encapsulate the entire database definition in double quotes `"`. This is important for Synful to parse the database definition properly._

You can define as many databases as you'd like, Synful will handle connections with each of them seamlessly. This way you can use a single API Instance to manage multiple databases. 

Make sure there is at least one database defined, this will be what Synful uses to store API Keys and other information. You can change which database is used for this with the `main_database` setting under the `[system]` section. This database should be bare on first run. 

Once your databases are configured, save the file and close out of it.

---

#### Creating your Request Handler
To create your request handler open a CLI interface and change directory to your Synful directory. 

Synful has a few handy built in command line parameters that you can use. You can read more about those on the [CLI Usage Run Through](https://github.com/nathan-fiscaletti/synful/wiki/CLI-Usage-Run-Through) Wiki page.

Once you're in that directory, run the following command.

```
    php synful.php createhandler=YourHandlerName
```

Where `YourHandlerName` is the name of your new request handler. 

_Note: All request handler names are case sensitive. It is recommended that you use `TitleCase` when naming them._

Once run, there should be a new file created in `src/Synful/RequestHandlers/`. Open this file to start designing your request handler. 

---

Next: [Understanding Request Handlers](https://github.com/nathan-fiscaletti/synful/wiki/Understanding-Request-Handlers)



