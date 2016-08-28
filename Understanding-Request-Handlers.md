Request handlers are a tool that Synful uses to parse data received from the user and send a response back. 

#### RequestHandler Interface
Each request handler implements the `RequestHandler` interface. This interface has only one function, and that is `handleRequest`. This function will be automatically called by Synful when the API Request has this Request Handler assigned to it. (See [Request Format](http://github.com/nathan-fiscaletti/synful)).

#### Example Request Handlers
Synful comes packaged with two example Request Handlers. `GetIPExample` and `SqlExample`. It's recommended that you go over these to better learn how Request Handlers operate. 

#### Writing your own Request Handler
After you've created your own Request Handler as documented on the Wiki at [Configuring Your API](https://github.com/nathan-fiscaletti/synful/wiki/Configuring-your-API) you can open it in editor to begin modifying it's logic. 

You will immediately notice two things

* The Constructor

    public function __construct(){
    	$this->is_public = true;
    }

- and -

* The `handleRequest` function

    public function handleRequest(Response &$data, $is_master_request = false){
        $request_data =& $data->request;
        
        // Insert your code here

    }

