> Note: If you want a more in depth explanation of everything in Synful's configuration, please see [Config Run-through](https://github.com/nathan-fiscaletti/synful/wiki/Config-Run-Through).

#### Accessing the SqlServer configuration

To start, let's open up the database configuration file located in `config/SqlServers.php`.

> Synful has the ability to connect to as many SQL Servers and associated databases as you want. Each database will remain dormant until a request is made to it, at which time a connection will be established with the database. 
>
> This means that if you have a RequestHandler that does not require any Database connection and is marked as `public` (does not require an API key), no database connections will be made at all during the request.

---

#### SqlServer Definitions

Each SqlServer is defined with a `host`, `port` and `databases` property. The `host` and `port` properties will be used to connect to all databases that are stored within the SqlServer entry.

|Property|Description|
|---|---|
|`host`|The host address of the SqlServer|
|`port`|The port to use when connecting to the SqlServer|
|`databases`|An array of the databases stored on the SqlServer|

---

#### Database Property

The database property of each SqlServer entry contains an array of the databases associated with the SqlServer.

Each Database entry contains the `username`, `password` and `database` properties that will be used to access the database. 

#### Importing Database Properties

If you have two databases on a server that share similar properties, you can `import` the properties from one to another using the `use` keyword. 

Here is an example of this process:

```php
'databases' => [
    'users' => [
        'username' => 'user1',
        'password' => 'mysecretpassword',
        'database' => 'db1'
    ],

    'other' => [
        'use' => 'users',
        'database' => 'db2'
    ]
]
```

Now, the database definition `other` will import the `username` and `password` properties from `users`, and override the `database` property with the value `db2`.

> Note: You can only import settings from database definitions that are under the same SqlServer definition.

---

#### Configure the Default database
The default database will be stored under the SqlServer definition with the key `main` and the database definition `synful`. 

By default, this is set to use the following values:

|Property|Value|
|---|---|
|Host|127.0.0.1|
|Port|3306|
|Username|root|
|Password|password|

---

Next: [Understanding Request Handlers](https://github.com/nathan-fiscaletti/synful/wiki/Understanding-Request-Handlers)


