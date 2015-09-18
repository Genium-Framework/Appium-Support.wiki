# Appium Support Library
Since I wrote the topic [Start/Stop Appium Server Programmatically using Java](https://www.linkedin.com/pulse/startstop-appium-server-programmatically-using-java-hassan-radi), a lot of people got in touch with me asking about ways to do the same on Mac and other operating systems. Also a lot of people were experiencing problems putting things together and getting the server to start correctly. That is why I decided to build this library to take care of the previous issues and serve as an extension to [Appium's Java Client](https://github.com/appium/java-client) to provide support to writing mobile automated test cases using Appium.

[The library](https://github.com/Genium-Framework/Appium-Support) is hosted on the main Maven repository. You can download it from [here](https://search.maven.org/#search%7Cga%7C1%7Cg%3A%22com.github.genium-framework%22%20AND%20a%3A%22Appium-Support%22) or just add the following to your pom.xml file:

`<dependency>`

`<groupId>com.github.genium-framework</groupId>`

`<artifactId>Appium-Support</artifactId>`

`<version>1.0.4</version>`

`</dependency>`


I am gonna explain next how you can use the [Appium Support library](https://github.com/Genium-Framework/Appium-Support) to take full control over your Appium server.

## **First:**
you create a ServerArguments instance and add all your server arguments to it (A complete list can be found [here](http://appium.io/slate/en/master/?java#appium-server-arguments)):

`ServerArguments serverArguments = new ServerArguments();`

`serverArguments.setArgument("--address", "127.0.0.1");`

`serverArguments.setArgument("--no-reset", true);`

`serverArguments.setArgument("--local-timezone", true);`

## **Second:**
You create an AppiumServer instance and pass your ServerArguments to it:

`AppiumServer _appiumServer = new AppiumServer(serverArguments);`

######Note (1):######
The library searches automatically for Appium on certain directories on your system depending on the operating system. In case you have Appium installed in a custom directory, you need to specify that directory when initializing the server instance. You do that by replacing the previous line with:

`AppiumServer _appiumServer = new AppiumServer(new File("C:/Appium_Custom_Directory"), serverArguments);`

######Note (2):######
In case you have Appium installed via npm or you have your appium.js & node executable files in custom locations for any reason, you can use the following line:

`AppiumServer _appiumServer = new AppiumServer(new File("C:/node_Executable_File_Path"), new File("C:/appium_JavaScript_File_Path"), serverArguments);`

Interacting with the server after that is a piece of cake. You just invoke the AppiumServer instance that you created and do the operation you desire.

**to start the server:**

`_appiumServer.startServer();`

**to stop the server**

`_appiumServer.stopServer();`

**to check if the server is running or not:**

`_appiumServer.isServerRunning();`

[The library](https://github.com/Genium-Framework/Appium-Support) is licensed under the Apache License, Version 2.0. Feel free to edit or share it with others. I hope this was helpful. For any questions, issues you stumble on or feature requests, please feel free to contact me.