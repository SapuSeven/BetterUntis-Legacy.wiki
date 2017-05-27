* Install Java 8
    * On Windows, install the latest [JRE 8](http://www.oracle.com/technetwork/java/javase/downloads) from Oracle. 
    * On Mac OS X, download and install [JDK 8](http://www.oracle.com/technetwork/java/javase/downloads). 
    * On Linux, you can just install OpenJDK 8:
    ````
    sudo apt-get install openjdk-8-jre
    ````

* Install the Android SDK
    * Download the latest SDK tools from [here](https://developer.android.com/studio/#command-tools).

* Clone the [source repository](http://github.com/SapuSeven/BetterUntis) from Github
    * On the command line, enter:
    ````
    git clone https://github.com/SapuSeven/BetterUntis.git
    ````

* When building for the first time, you'll need to have an internet connection, because additional files need to be downloaded. 

* Connect your own Google Firebase Account
    * Login to your [Google Firebase](https://firebase.google.com/) account or create one.
    * Create a new project and add this app to it.
    * Download the `google-services.json` file and put it into the `app` folder. You can simply ignore the other steps.
    
* Open a terminal/console/command prompt, change to the directory where you cloned BetterUntis, and type:
    ````
    ./gradlew
    ````