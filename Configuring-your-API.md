## Configuring your API

Configuring your Synful API consists of two basic steps. 
* Setting up `config.ini`
* Creating your `Request Handlers`

### Setting up `config.ini`
To start, let's open up the file labeled `config.ini`. For now we are just going to focus one section `[sql_databases]`. If you want a more in depth explanation of everything in `config.ini` please see [Config Run-through ](http://github.com/nathan-fiscaletti/synful).

#### Configure the `[sql_databases]` section with your MySQL information. 
Each database is defined in the following format.

    Database-Name="['Database-Host-Name-Or-IP', 'Database-Username', 'Database-Password', 'Database-Name', Database-Port]"

   _This string will later be parsed as JSON. (Please ensure you encapsulate fields with single quotes `'`, and encapsulate the entire database definition in double quotes `"`. This is important for Synful to parse the database definition properly._

