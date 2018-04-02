* Install Java 8
    * On Windows, install the latest [JDK 8](http://www.oracle.com/technetwork/java/javase/downloads) from Oracle. 
    * On Linux, you can just install OpenJDK 8:
    ````
    sudo apt-get install openjdk-8-jdk
    ````

* Install the Android SDK
    * Download the latest SDK tools from [here](https://developer.android.com/studio/#command-tools).
    * Extract the ZIP file in a new folder (`android-sdk` for example). This is your SDK folder.
    * On Linux, open the terminal and enter:
    ````
    export ANDROID_HOME="[your path to the SDK folder]"
    mkdir "$ANDROID_HOME/licenses"
    echo -e "\n8933bad161af4178b1185d1a37fbf41ea5269c55" > "$ANDROID_HOME/licenses/android-sdk-license"
    "$ANDROID_HOME/tools/bin/sdkmanager" "extras;google;m2repository"
    ````
    _Tip: you can add the first command to your `~/.bashrc`-file to remain the variable after a reboot._

    * On Windows:
        * Add ANDROID_HOME as a new system variable and set it to your path to the SDK folder.
        * Open cmd and enter:
        ````
        mkdir "%ANDROID_HOME%\licenses"
        echo |set /p="8933bad161af4178b1185d1a37fbf41ea5269c55" > "%ANDROID_HOME%\licenses\android-sdk-license"
        "%ANDROID_HOME%\tools\bin\sdkmanager.exe" "extras;google;m2repository"
        ````

* Clone the [source repository](http://github.com/SapuSeven/BetterUntis) from Github
    * On the command line, enter:
    ````
    git clone https://github.com/SapuSeven/BetterUntis.git
    ````
    * Otherwise, you may be able to clone the repository using a GUI or by downloading the source directly from GitHub.

* Connect your own Google Firebase Account

    _You can choose to enable or disable Firebase by changing the value of `enableFirebase` at the top of `app/build.gradle`. If you disable Firebase, you can skip this step._
    * Login to your [Google Firebase](https://firebase.google.com/) account or create one.
    * Create a new project and add this app to it.
    * Download the `google-services.json` file and place it in the `app` folder. You can simply ignore the other steps.

* Connect your own Fabric Account

    _You can choose to enable or disable Fabric by changing the value of `enableFabric` at the top of `app/build.gradle`. If you disable Fabric, you can skip this step._
    * Login to your [Fabric](https://fabric.io/) account or create one.
    * Follow the instructions and get your API Key and API Secret [here](https://www.fabric.io/settings/organizations).
    * Create the file `fabric.properties` and place it in the `app` folder. Fill it with the following content:
    ````
    # suppress inspection "UnusedProperty" for whole file
    apiKey=[your API Key]
    apiSecret=[your API Secret]
    ````

* Build the app
    * On Windows, open cmd and change to the directory where you cloned BetterUntis. Then type:
    ````
    gradlew.bat build
    ````
    * On Linux, open the terminal and change to the directory where you cloned BetterUntis. Then type:
    ````
    ./gradlew build
    ````

    Alternatively, you can build the debug version by executing `gradlew assembleDebug`.

    _When building for the first time, you'll need to have a connection to the internet, because additional files need to be downloaded._

* The final APK is located in `app/build/outputs/apk`.