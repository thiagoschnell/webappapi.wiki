# Overview

WebApp Api is Android extended Webview Client are flexible, safe and easier request your Api and supports for using Cross-Origin Resource Sharing (CORS).

This sample WebApp app uses App Message integration for send and receive messages through broadcasts.

# Instalation

> ### App Message for receive and send broadcasts messages
add files [AppMessage.java](https://github.com/thiagoschnell/webappapi/blob/main/app/src/main/java/com/after_project/webappapi/AppMessage.java) and [AppMessageReceiver.java](https://github.com/thiagoschnell/webappapi/blob/main/app/src/main/java/com/after_project/webappapi/AppMessageReceiver.java) to your project


> ### Web App Api
 add files [WebApp.java](https://github.com/thiagoschnell/webappapi/blob/main/app/src/main/java/com/after_project/webappapi/WebApp.java) and 
[WebAppApi.java](https://github.com/thiagoschnell/webappapi/blob/main/app/src/main/java/com/after_project/webappapi/WebAppApi.java) to your project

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

# Using WebApp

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

    webapp.load("https://webappapi-server.azurewebsites.net/index.html",new WebAppCallback() {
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
                    public void onLoadError(WebView view, WebResourceRequest request, WebResourceErrorCompat error) {
                        //load server_url error
                        webapp.detachWebAppCallback();
                    }
                });
            


# Using WebAppApi Asynchronous 



1. ## Create WebAppApi Request Asynchronous
_When you execute something asynchronously, you can move on to another task before it finishes._

By default javascript async is set to true. In this example **onRequestApi** call webapp.runJavascript() and then they will go run as Asynchronous mode.

		private WebAppApiRequest webAppApiRequest = new WebAppApiRequest(){
        @Override
        public void onRequestCanceled() {
            Add_Loading_Text("request canceled");
            Toast.makeText(MainActivity2.this,"Request Api has canceled.",Toast.LENGTH_LONG).show();
        }
        @Override
        public void onRequestApi(String api_url, JSONObject options, JSONObject callback) {
            String js = "request_url('" + api_url + "',$.parseJSON( '" + options + "' ) ,$.parseJSON( '" + callback + "' ))";
            webapp.runJavaScript(js);
        }
    	};


2. ## Create WebAppApi Response

		private WebAppApiResponse webAppApiResponse = new WebAppApiResponse(){
        @Override
        public void onResponseApi(String receiverName, int param, String event, String data) {
            mainActivity2AppMessage.sendTo(receiverName,param,event,data);
        }
        @Override
        public void onResponseApiConnectionError() {
            Add_Loading_Text("connection error");
        }
        @Override
        public void onResponseApiScriptError() {
            Add_Loading_Text("script error");
        }
		};

3. ## Create WebAppApi Task Asynchronous
Set WebAppApi response handle

	mainActivity2WebApp.api.setWebAppApiResponse(webAppApiResponse);

Create new a WebAppApi Task Asynchronous

 	mainActivity2WebApp.api.newTask(new WebAppApiTask(webAppApiRequest)).
                                    prepare("api.php",
                                            new JSONObject(WebApp.DEFAULT_REQUEST_CONFIG_OPTIONS),
                                            new JSONObject() {{
                                                put("receiverName",MainActivity2.className); //can also change the receiverName to MainActivity.className
                                                put("param",0);
                                                put("event","my_request_event_name");
                                            }})
                                    .execute();


# Using WebAppApi Synchronous

1. ## Create WebAppApi Request synchronous
_When you execute something synchronously, you wait for it to finish before moving on to another task._
 
In this example **onRequestApi** call webapp.evalJavaScript() and then they will go run as synchronous mode. In this case to get full return we need configure async, see how configure it in need step.

 	private WebAppApiRequest webAppApiRequest = new WebAppApiRequest(){
        @Override
        public void onRequestCanceled() {
            Add_Loading_Text("request canceled");
            Toast.makeText(MainActivity3.this,"Request Api has canceled.",Toast.LENGTH_LONG).show();
        }
        @Override
        public void onRequestApi(String api_url, JSONObject options, JSONObject callback) {
            String js = "request_url('" + api_url + "',$.parseJSON( '" + options + "' ) ,$.parseJSON( '" + callback + "' ))";
            mainActivity3WebApp.evalJavaScript(js, new ValueCallback() {
                @Override
                public void onReceiveValue(Object value) {
                    //To do
                    // on request completed
                }
            });
        }
    };

2. ## Create WebAppApi Task synchronous
Configure asyn to work in synchronously.

 	JSONObject joptions = new JSONObject(WebApp.DEFAULT_REQUEST_CONFIG_OPTIONS);
    joptions.put("async",false);

Configuration of App Message to send the response to receiverName you want. in this example the response will go return to the App Message Receiver in Mainactivity3.

 	JSONObject jcallback = new JSONObject() {{
                                put("receiverName",MainActivity3.className);
                                put("param",0);
                                put("event","my_request_event_name");
                            }};


Set WebAppApi response handle

	webapp.api.setWebAppApiResponse(webAppApiResponse);


Create new a WebAppApi Task Synchronous

 	webapp.api.newTask(new WebAppApiTask(webAppApiRequest))
	.prepare("api.php?id=0", joptions,jcallback)
	.execute();


Create On Demand Tasks

 	webapp.api.newTask(new WebAppApiTask(webAppApiRequest)).prepare("api.php?id=0", joptions,jcallback).execute();
 	webapp.api.newTask(new WebAppApiTask(webAppApiRequest)).prepare("api.php?id=1", joptions,jcallback).execute();
 	webapp.api.newTask(new WebAppApiTask(webAppApiRequest)).prepare("api.php?id=2", joptions,jcallback).execute();
 	webapp.api.newTask(new WebAppApiTask(webAppApiRequest)).prepare("api.php?id=3", joptions,jcallback).execute();
 	webapp.api.newTask(new WebAppApiTask(webAppApiRequest)).prepare("api.php?id=4", joptions,jcallback).execute();
 	webapp.api.newTask(new WebAppApiTask(webAppApiRequest)).prepare("api.php?id=5", joptions,jcallback).execute();

Create On Demand "Parallel" Tasks

 	webapp.api.newTask(new WebAppApiTask(webAppApiRequest)).prepare("api.php?id=0", joptions,jcallback).executeOnExecutor(AsyncTask.THREAD_POOL_EXECUTOR);
 	webapp.api.newTask(new WebAppApiTask(webAppApiRequest)).prepare("api.php?id=1", joptions,jcallback).executeOnExecutor(AsyncTask.THREAD_POOL_EXECUTOR);
 	webapp.api.newTask(new WebAppApiTask(webAppApiRequest)).prepare("api.php?id=2", joptions,jcallback).executeOnExecutor(AsyncTask.THREAD_POOL_EXECUTOR);
 	webapp.api.newTask(new WebAppApiTask(webAppApiRequest)).prepare("api.php?id=3", joptions,jcallback).executeOnExecutor(AsyncTask.THREAD_POOL_EXECUTOR);
 	webapp.api.newTask(new WebAppApiTask(webAppApiRequest)).prepare("api.php?id=4", joptions,jcallback).executeOnExecutor(AsyncTask.THREAD_POOL_EXECUTOR);
 	webapp.api.newTask(new WebAppApiTask(webAppApiRequest)).prepare("api.php?id=5", joptions,jcallback).executeOnExecutor(AsyncTask.THREAD_POOL_EXECUTOR);
                           

## License

Free for hobbies, Dev/Test and small projects.


### Become a sponsor

[<img alt="alt_text" width="90px" src="https://user-images.githubusercontent.com/78884351/277841243-c93af54b-1d8f-401d-b361-c493654a8316.png" />](https://github.com/sponsors/thiagoschnell)