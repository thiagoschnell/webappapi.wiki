<h1>Download Android Studio and Configure</h1>


Now Webapp Api can run with your favorite android version with full compatible with latest versions:<br>

Android Studio download archives [here](https://developer.android.com/studio/archive)<br>
Install Android Studio [here](https://developer.android.com/studio/install)

**Choose your download version**
* [Android Studio Preview download page](https://developer.android.com/studio/preview)
* [Android Studio Stable download page](https://developer.android.com/studio)
* [NEW - Android Studio Nightly download page](https://developer.android.com/studio/nightly)

also you can install [JetBrains Toolbox App - Update quickly and easily](https://www.jetbrains.com/toolbox-app/)


<h3>SDK Location</h3>
Please follow the below steps:

    Go to Android Studio and open WebApp Api Project then go to the android directory and open the following file:

    local.properties

    on the sdk.dir line digit your SDK path or click in the icon as in the image below to open the settings dialog to change the directory 
    
![sdk2](https://github.com/thiagoschnell/webappapi/assets/78884351/ccd1830b-dfed-425a-b31b-61dd8e4ff8b0)

New versions of Android Studio on beginning importing project they are showing this message as bellow

<img alt="alt_text" width="300px" src="https://github.com/thiagoschnell/webappapi/assets/78884351/92fe9f57-7b9f-4717-a7b3-e03b0ade309c" /><br>
Just click on blue button.

<img alt="alt_text" width="300px" src="https://github.com/thiagoschnell/webappapi/assets/78884351/24642160-8322-4f2f-89be-32dbdbb36113" /><br>
Just click on OK button.

<h3>Locate your SDK installation directory</h3>
The default location of this directory varies by platform:

    On Windows, it's the %LocalAppData%\Android\Sdk directory. This normally expands to C:\Users\<username>\AppData\Local\Android\Sdk, although it might vary based on your system.
    On macOS, it's the $HOME/Library/Android/sdk directory.
    On Linux, it's the $HOME/Android/Sdk directory.

You can check where your SDK installation directory is by opening Studio and clicking Android Studio > Preferences > Appearances & Behavior > System Settings > Android SDK. The Android SDK Location file path is your SDK installation directory location.

If you're using macOS and browsing using Finder, the Library folder might not be visible by default. To navigate there, open Finder and click Go > Go to Folder and search for "Library."


<h3>Gradle sync - Android Gradle Plugin (AGP)</h3>
   If a message appears in Android Studio like the image below
   
<img alt="alt_text" width="300px" src="https://github.com/thiagoschnell/webappapi/assets/78884351/94f56e26-32be-41bb-b24d-0c8b2948f9aa" /> <br>

Then click "Sync project" to finish the configuration.