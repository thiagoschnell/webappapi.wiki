# Overview

WebApp Api is Android extended Webview Client are flexible, safe and easier request your Api and supports for using Cross-Origin Resource Sharing (CORS).

This sample WebApp app uses App Message integration for send and receive messages through broadcasts.

# Instalation

> ### App Message for receive and send broadcasts messages
add files [AppMessage.java](https://github.com/thiagoschnell/webappapi/blob/main/app/src/main/java/com/after_project/webappapi/AppMessage.java) and [AppMessageReceiver.java](https://github.com/thiagoschnell/webappapi/blob/main/app/src/main/java/com/after_project/webappapi/AppMessageReceiver.java) to your project

> ### Web App Api
 add files [WebApp.java](https://github.com/thiagoschnell/webappapi/blob/main/app/src/main/java/com/after_project/webappapi/WebApp.java), 
[IWebAppApi.java](https://github.com/thiagoschnell/webappapi/blob/main/app/src/main/java/com/after_project/webappapi/IWebAppApi.java), [WebAppClient.java](https://github.com/thiagoschnell/webappapi/blob/main/app/src/main/java/com/after_project/webappapi/WebAppClient.java), to your project

> ### Assets
 add files [jquery-3.6.1.min.js](https://github.com/thiagoschnell/webappapi/blob/main/app/src/main/assets/jquery-3.6.1.min.js), [c.js](https://github.com/thiagoschnell/webappapi/blob/main/app/src/main/assets/c.js) to your project in the [assets/](https://github.com/thiagoschnell/webappapi/tree/main/app/src/main/assets) directory. 

> ### Server
add files [index.html](https://github.com/after-project/webappapi-php/blob/main/index.html), [api.php](https://github.com/after-project/webappapi-php/blob/main/api.php) to your PHP server. 
**Note: in api.php replace https://webappapi-server.azurewebsites.net with you server**

# Using App Message
The primary class to use is [AppMessage](https://github.com/thiagoschnell/webappapi/blob/main/app/src/main/java/com/after_project/webappapi/AppMessage.java) which you can just create 
	
	AppMessage appmessage = new AppMessage(this);

There is also a class [AppMessageReceiver](https://github.com/thiagoschnell/webappapi/blob/main/app/src/main/java/com/after_project/webappapi/AppMessageReceiver.java) available that can be used to create a new receiver callback, this will be used to get called when you received a message on your broadcast.

	private AppMessageReceiver.ReceiverCallback appMessageReceiverCallback = new AppMessageReceiver.ReceiverCallback() {
        @Override
        public void onReceiveMessage ( int param, String event, String data){
            switch (event) {
                case "my_request_event_name": {     
				//To do
				// here is where you go receive your api url response data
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

2. ## Load the WebApp

Add the [index.html](https://github.com/after-project/webappapi-php/blob/main/index.html) on your server, call webapp to load it by passing the server url. At the method onLoadFinish will called if your server url is successfull loaded. Else if got any problem to load server url the method onLoadError will been called.

    webapp.load("https://webappapi-server.azurewebsites.net/index.html",new WebAppClient() {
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
                    public void onReceivedSslError(WebView view, SslErrorHandler handler, SslError error) {
                        handleSslError(error);
                        if (Build.VERSION.SDK_INT <= Build.VERSION_CODES.KITKAT) {
                            handler.proceed();
                        }
                    }
                    @Override
                    public void onLoadError(WebView view, WebResourceRequest request, WebResourceErrorCompat error) {
                        //load server_url error
                        webapp.detachWebAppCallback();
                    }
                });
            

3. ## WebAppApi Callback Interface

Here is an example of how to create a WebAppApi Callback to handle request Api events. 

	private IWebAppApi webAppApiCallback = new IWebAppApi(){
        @Override
        public void onRequestCanceled() {
            Add_Loading_Text("request canceled");
            Toast.makeText(MainActivity2.this,"Request Api has canceled.",Toast.LENGTH_LONG).show();
        }
        @Override
        public void onResponseApiSuccess(String receiverName, int param, String event, String data) {
            appMessage.sendTo(receiverName,param,event,data);
        }
        @Override
        public void onResponseApiErrorConnection() {
            Add_Loading_Text("connection error");
        }
        @Override
        public void onResponseApiErrorScript() {
            Add_Loading_Text("script error");
        }
	};


4. ## Requesting your Api url

In this example after onLoadFinish success we call webapp to get Api url you want, in this case your api url is "api.php".

**Note**:If the Api url is out of your server url that you have used to load in webapp, you need do extra configuration at your server.

> Details of third parameter 
> 1. **receiverName** as identify name of the receiver. Example: appMessage.registerReceiver(**your_receiver_Name_here**
> 2. **param** id of message default is 0
> 3. **event** the name of event you want to handle in your Receiver **onReceiveMessage**

		webapp.corsApi.request(
                                    "api.php", //  your api_url , can be "api.php" or full url "https://webappapi-server.azurewebsites.net/api.php"
                                    WebApp.DEFAULT_REQUEST_CONFIG_OPTIONS,
                                    new JSONObject() {{ //details above
                                        put("receiverName",MainActivity.className);
                                        put("param",0);
                                        put("event","my_request_event_name");
                                    }},
                                    webAppApiCallback);


5. ## License

Free for hobbies, Dev/Test and small projects.


### Become a sponsor

[<img alt="alt_text" width="90px" src="https://user-images.githubusercontent.com/78884351/277841243-c93af54b-1d8f-401d-b361-c493654a8316.png" />](https://github.com/sponsors/thiagoschnell)