Request handlers are a tool that Synful uses to parse data received from the user and send a response back. 

#### RequestHandler Interface
Each request handler implements the `RequestHandler` interface. This interface has only one function, and that is `handleRequest`. This function will be automatically called by Synful when the API Request has this Request Handler assigned to it. (See [Sending Requests](https://github.com/nathan-fiscaletti/synful/wiki/Sending-Requests)).


#### Example Request Handlers
Synful comes packaged with two example Request Handlers. `GetIPExample` and `SqlExample`. It's recommended that you go over these to better learn how Request Handlers operate. 

---

#### Writing your own Request Handler
After you've created your own Request Handler as documented on the Wiki at [Configuring Your API](https://github.com/nathan-fiscaletti/synful/wiki/Configuring-your-API) you can open it in editor to begin modifying it's logic. 

You will immediately notice two things

*The Constructor* 

```php
public function __construct(){
    $this->is_public = false;
    $this->white_list_keys = [
        'john@acme.com',
        'person@place.com',
    ];
}
```

... and ...

*The `handleRequest` function*

```php
public function handleRequest(Response &$data, $is_master_request = false){
    $request_data =& $data->request;
        
    // Insert your code here

}
```

Let's go over these.

#### The Constructor
The constructor is used to set the `$is_public` property of the Request Handler and to managed whitelisted keys. Each Request Handler can be set as one of three types. A Public Request Handler, a Private Request Handler, or a Standard Request Handler. By default they are all set to Standard. 

#### Request Handler Types
* `public` - When a Request Handler is set to public, it means that anyone can access that Request Handler without an API Key. This is generally not something you should do, unless you are specifically aiming for a public API. To set a Request Handler to public, simply set the `is_public` property to true in the class constructor. 

* `private` - When a Request Handler is set to private, it means that only keys defined in the `white_list_keys` property of the request handler are granted access to it. These are defined based on email addresses associated with the API Key, or you can use Database ID's. To set a Request Handler to private, simply add emails to the `white_list_keys` property of the class in the class constructor.

* `standard` - When a Request Handler is set to standard, it means that it can only be accessed with an API Key, but that ANY API Key can access it. You do not need to do anything special to make a Standard Request handler. Just make sure that neither `is_public` or `white_list_keys` are defined. 

 
_Note: Public request handlers can be disabled by changing the `allow_public_requests` setting in `config.ini`. This will still allow them to be used, but they will be changed to Standard Request Handlers and require an API key to be accessed._

#### The `handleRequest` Function
The `handleRequest` function is used to handle requests sent to the Request Handler. It has two parameters, `$data` and `$is_master_request`. There is also a reference variable already defined for you called `$request_data`.

* `$data` - This is a reference to the Response object that will be sent back to the client. Since it is a reference, you can modify it without returning it's modified form and the system will still send the proper Response to the client.
* `$is_master_request` - If this variable is set to true, it means that it is a master key that is being used with the request.
* `$request_data` - This stores all of the data sent by the user to you.


**Request Data**

You can access any data sent from the client via the `$request_data` Request object. 
To access keys sent by the user, simply treat the object as an array. For example, say this request was sent to the public Request Handler called 'GetUserData': 

```json
    {
        "handler":"GetUserData",
        "request":{
            "id":5
        }
    }
```

We could then access this data with the following line of code

```php
    $requested_id = $request_data['id'];
```

_Note: (Read more on sending requests here: [Sending Requests](https://github.com/nathan-fiscaletti/synful/wiki/Sending-Requests))._


**Response Object**

You can modify the `$data` response that will be sent back to the client in a few different ways. 

Firstly, you can set the HTTP Response Code by using `$data->code = CODE;`. (See [HTTP Response Codes](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes) for a list of these codes.)

Secondly, you can add response parameters to this Response object. There are three functions specifically for doing this. `$data->setResponse('key', $value);`, `$data->overloadResponse($key_value_array);` and `$data->setResponses($key_value_array);`. 

Let's go over how these three can be used. 

* `$data->setRespone('key', $value)` - This function will assign a value to a key in the response. You can assign as many key/value pairs as you'd like to the Response object. 

Example:

```php
    $data->setRespone('name', 'nathan');
```

* `$data->setResponses($key_value_array)` - This function will append an array of key/value pairs to the response object.

Example:

```php
    $data->setResponses(['name' => 'nathan', 'age' => 21]);
```

* `$data->overloadResponse($key_value_array)` - This function will overwrite all key/value pairs in the response object with the key/values stored in the Response object.

Example:

```php
    $data->setResponse('name', 'nathan');
    $data->overloadResponse(['age' => 20, 'hair_color' => 'brown']);
    // The response object no longer has a key/value pair for name
```

You can familiarize yourself further with the Response object by viewing the [`src/Synful/Response.php`](https://github.com/nathan-fiscaletti/synful/blob/master/src/Synful/Response.php) class.

---

Next: [Running Synful](https://github.com/nathan-fiscaletti/synful/wiki/Running-Synful)
