# Overview

WebApp Api is Android extended Webview Client are flexible, safe and easier request your Api and supports for using Cross-Origin Resource Sharing (CORS).

This sample WebApp app uses App Message integration for send and receive messages through broadcasts.

# Instalation

> ### App Message for receive and send broadcasts messages
add files [AppMessage.java](https://github.com/thiagoschnell/webappapi/blob/main/app/src/main/java/com/after_project/webappapi/AppMessage.java) and [AppMessageReceiver.java](https://github.com/thiagoschnell/webappapi/blob/main/app/src/main/java/com/after_project/webappapi/AppMessageReceiver.java) to your project

> ### Web App Api
 add files [WebApp.java](https://github.com/thiagoschnell/webappapi/blob/main/app/src/main/java/com/after_project/webappapi/WebApp.java) to your project

# Using App Message
The primary class to use is [AppMessage](https://github.com/thiagoschnell/webappapi/blob/main/app/src/main/java/com/after_project/webappapi/AppMessage.java) which you can just create 
	
	AppMessage appmessage = new AppMessage(this);

There is also a class [AppMessageReceiver](https://github.com/thiagoschnell/webappapi/blob/main/app/src/main/java/com/after_project/webappapi/AppMessageReceiver.java) available that can be used to create a new receiver callback, this will be used to get called when you received a message on your broadcast.

	private AppMessageReceiver.ReceiverCallback appMessageReceiverCallback = new AppMessageReceiver.ReceiverCallback() {
        @Override
        public void onReceiveMessage ( int param, String event, String data){
            switch (event) {
                case "on_request_my_url": {      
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


Now register the receiver in the appMessage, to identify the registered receiver add a name to there, you can use the class name of activity

	appMessage.registerReceiver(MainActivity.className,appMessageReceiver.receiver);

> **NOTE**: you are free to reuse the same object appMessage for register multiple AppMessageReceiver.ReceiverCallback on appMessage.registerReceiver.

You can do a test, calling sendTo()

	appMessage.sendTo(MainActivity.className,0,"test","Hello");


# Using WebApp and api

The primary class to use is [WebApp](https://github.com/thiagoschnell/webappapi/blob/main/app/src/main/java/com/after_project/webappapi/WebApp.java).

1.  ### Creating a new WebApp
The following is an example shows how to create a new WebApp and configure WebViewAssetLoader in CORS compilance policy, please check if you have Assets directory on your Android App. Set the Domain withing name of your Server, it will be reference as Base Url and Origin.
	
	WebView webview = new WebView(this);

	WebApp webapp = new WebApp(webview,  new WebViewAssetLoader.Builder()
                    .setDomain("webappapi-server.azurewebsites.net")
                    .addPathHandler("/assets/", new WebViewAssetLoader.AssetsPathHandler(this))
                    .build());

2. ### Creating Receiver for WebApp to handle requests and responses

1. 3. ### Creating a Handle Request