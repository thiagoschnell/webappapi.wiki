# Overview

WebApp Api is Android extended Webview Client are flexible, safe and easier request your Api and supports for using Cross-Origin Resource Sharing (CORS).

This sample WebApp app uses App Message integration for send and receive messages through broadcasts.

# Instalation

> ### App Message for receive and send broadcasts messages
add files [AppMessage.java](https://github.com/thiagoschnell/webappapi/blob/main/app/src/main/java/com/after_project/webappapi/AppMessage.java) and [AppMessageReceiver.java](https://github.com/thiagoschnell/webappapi/blob/main/app/src/main/java/com/after_project/webappapi/AppMessageReceiver.java) to your project

> ### Web App Api
 add files [WebApp.java](https://github.com/thiagoschnell/webappapi/blob/main/app/src/main/java/com/after_project/webappapi/WebApp.java) to your project

> ### Assets
 add files [jquery-3.6.1.min.js](https://github.com/thiagoschnell/webappapi/blob/main/app/src/main/assets/jquery-3.6.1.min.js), [c.js](https://github.com/thiagoschnell/webappapi/blob/main/app/src/main/assets/c.js) to your project in the [assets/](https://github.com/thiagoschnell/webappapi/tree/main/app/src/main/assets) directory. 

> ### Server
add files [index.html](https://github.com/after-project/webappapi-php/blob/main/index.html), [config.php](https://github.com/after-project/webappapi-php/blob/main/config.php) to your PHP server. 
**Note: in config.php replace https://webappapi-server.azurewebsites.net with you server**

# Using App Message
The primary class to use is [AppMessage](https://github.com/thiagoschnell/webappapi/blob/main/app/src/main/java/com/after_project/webappapi/AppMessage.java) which you can just create 
	
	AppMessage appmessage = new AppMessage(this);

There is also a class [AppMessageReceiver](https://github.com/thiagoschnell/webappapi/blob/main/app/src/main/java/com/after_project/webappapi/AppMessageReceiver.java) available that can be used to create a new receiver callback, this will be used to get called when you received a message on your broadcast.

	private AppMessageReceiver.ReceiverCallback appMessageReceiverCallback = new AppMessageReceiver.ReceiverCallback() {
        @Override
        public void onReceiveMessage ( int param, String event, String data){
            switch (event) {
                case "my_request_api_url": {     
				//To do
				// here receive is where you go handle your api url response data
                    break;
                }
                case "test": {
                     System.out.println("message test received successful");
                    break;
                }
            }
        }
    };

Create a new App Message Receiver, you can use the AppMessageReceiver.ReceiverCallback parameter being passed to the appMessageReceiverCallback method that you have created above.
 
	AppMessageReceiver appMessageReceiver = new AppMessageReceiver(appMessageReceiverCallback);


Now register the receiver in the appMessage, to identify the registered receiver add a receiver name, you can use the class name of activity

	appMessage.registerReceiver(MainActivity.className,appMessageReceiver.receiver);

> **NOTE**: you are free to reuse the same object appMessage for register multiple AppMessageReceiver.ReceiverCallback on appMessage.registerReceiver.

You can do a test, calling sendTo()

	appMessage.sendTo(MainActivity.className,0,"test","Hello");
Can also send message to another activity you just need do this replace **MainActivity.className** to receiverName you want. 
Example appMessage.sendTo(**MainActivity2.className**

# Using WebApp and api

The primary class to use is [WebApp](https://github.com/thiagoschnell/webappapi/blob/main/app/src/main/java/com/after_project/webappapi/WebApp.java).

1.  ## Creating a new WebApp
The following is an example shows how to create a new WebApp and configure WebViewAssetLoader in CORS compilance policy, please check if you have [assets/](https://github.com/thiagoschnell/webappapi/tree/main/app/src/main/assets) directory on your project. Set domain as same you go use in the url of your server that will be used to Load the WebApp.
	
	WebView webview = new WebView(this);

	WebApp webapp = new WebApp(webview,  new WebViewAssetLoader.Builder()
                    .setDomain("webappapi-server.azurewebsites.net")
                    .addPathHandler("/assets/", new WebViewAssetLoader.AssetsPathHandler(this))
                    .build());

2. ##  WebApp Receiver
> 1. ### Creating Broadcast Message Receiver for WebApp to handle requests and responses
 Create AppMessageReceiver.ReceiverCallback it will be exclusive for WebApp.

	private AppMessageReceiver.ReceiverCallback webappMessageReceiverCallback = new AppMessageReceiver.ReceiverCallback() {
        @Override
        public void onReceiveMessage ( int param, String event, String data){
	...

> 2. ### Creating a Handle Request in the WebApp Receiver

**onReceiveMessage** create a new event to handle "request_url" 

	switch (event) {
		case "request_url": {             
                  

                    try {
                        JsonObject json = JsonParser.parseString(data).getAsJsonObject();
                        String js = "request_url('" + json.get("url").getAsString() + "',$.parseJSON( '" + json.getAsJsonObject("options").toString() + "' ) ,$.parseJSON( '" + json.getAsJsonObject("callback") + "' ))";
                        webapp.runJavaScript(js);
                    } catch (Exception e) {
                        e.printStackTrace();
                    }
                    break;
                }


> 3. ### Creating a Handle Response in the WebApp Receiver

**onReceiveMessage** create a new event to handle "response_url" 

	case "response_url" : {
                    {

                        try {
                            JsonObject json = JsonParser.parseString(data).getAsJsonObject();
                            if(json.getAsJsonObject("error").has("xhr")){
                                // To do 
                                // on connection error
                            }
                            else if (json.getAsJsonObject("error").has("message")){
                                // To do
                                // on script error
                            }
                            else {
                                JsonObject cb = JsonParser.parseString(json.get("cb").getAsString()).getAsJsonObject();
                                webapp.sendTo(
                                        cb.get("receiverName").getAsString(),
                                        cb.get("param").getAsInt(),
                                        cb.get("event").getAsString(),
                                        json.get("data").getAsString());
                            }
                        } catch (Exception e) {
                            e.printStackTrace();
                        }
                    }

> 4. ### Set Receiver to WebApp 

	webapp.setWebAppMessageReceiverCallback(webappMessageReceiverCallback);

3. # Load the WebApp

Add the [index.html](https://github.com/after-project/webappapi-php/blob/main/index.html) on your server, call webapp to load it by passing the server url. At the method onLoadFinish will called if your server url is successfull loaded. Else if got any problem to load server url the method onLoadError will been called.

    webapp.load("https://webappapi-server.azurewebsites.net/index.html",new WebApp.WebViewClientCallback() {
                    @Override
                    public void onLoadFinish(WebView view, String url) {
                        //load server_url finished
                        webapp.detachWebAppCallback();
                        try {
                           // To do
                           // here
                        } catch (Exception e) {
                            throw new RuntimeException(e);
                        }
                    }
                    @Override
                    public Boolean onshouldOverrideUrlLoading(WebView view, String url) {
                        // return false|true or null default
                        return null;
                    }
                    @Override
                    public void onLoadError(WebView view, WebResourceRequest request, WebResourceErrorCompat error) {
                        //load server_url error
                        webapp.detachWebAppCallback();
                    }
                });
            

4. ## Requesting Api url

In this example after onLoadFinish success we call webapp to get Api url you want, in this case your api url is "config.php".

**Note**:If the Api url is out of your server url that you have used to load in webapp, you need do extra configuration at your server.

> Details of third parameter 
> 1. **receiverName** as identify name of the receiver. Example: appMessage.registerReceiver(**your_receiver_Name_here**
> 2. **param** id of message default is 0
> 3. **event** the name of event you want to handle in your Receiver **onReceiveMessage**

		webapp.corsApi.request(
                                    "config.php", //  your api_url , can be config.php or full url https://webappapi-server.azurewebsites.net/config.php
                                    WebApp.DEFAULT_REQUEST_CONFIG_OPTIONS,
                                    new JSONObject() {{ //details above
                                        put("receiverName",MainActivity.className);
                                        put("param",0);
                                        put("event","my_request_api_url");
                                    }} );


5. ## License

Free for hobbies, Dev/Test and small projects.


### Become a sponsor

[<img alt="alt_text" width="90px" src="https://user-images.githubusercontent.com/78884351/277841243-c93af54b-1d8f-401d-b361-c493654a8316.png" />](https://github.com/sponsors/thiagoschnell)