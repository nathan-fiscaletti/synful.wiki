#### Server Type Dependent Request Methods 

* `Web Server` - When sending a request to an instance of Synful running in `Web Mode`, simply put the JSON formatted request data as a string into the `$_POST['request']` variable. 
* `Standalone Server` - When sending requests to an instance of Synful running in `Standalone` mode, send the JSON formatted request data using TCP Sockets to the open port on the server.

---

#### Formatting Requests

Requests should all be formatted in JSON. There are four major parts to each request. 

* `user` - The email associated with your API Key
* `key` - The Private API Key for accessing the Request Handler
* `handler` - The Request Handler to use for handling the Request
* `request` - The Request Data

**Example Request**

```json
{
    "user":"user@domain.com",
    "key":"aec433ae...df312",
    "handler":"MyHandlerName",
    "request":{
       
    }
}
```

Inside of the `request` field of the JSON Request Data,  you can put any information you want. This is the object that get's deserialized and sent to the Request Handler defined to be processed. 

_Note: When using a public request handler, the `key` and `user` fields are not required._
