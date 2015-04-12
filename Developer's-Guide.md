
## Building and Testing
Building, testing, and running Hulinalu requires three components: this project Java 6 SDK or greater, and version 2.3.8 of the Play! Framework. 
1. Install the Java SDK.
2. Install version 2.3.8 of the Play! framework.
3. Fork, clone, download, or otherwise get a copy of this project from GitHub.

Once all these components have been installed, it's best to check if everything was setup correctly. From a terminal, go to the directory with the Hulinalu project and type:

    $ activator test

This will build the project and run the available tests. If all goes well, this should just pass and you're all set to work with the project. To run the application, just type:

    $ activator run

This will perform a build and start the development web server. To view the application, use your favorite development browser and go to "localhost:9000". Play! may need to build some additional files, so the first load may take a bit. If everything was setup properly, you should see the main page:



Instructions for installing Play! can be found [here](https://www.playframework.com/documentation/2.3.x/Installing).

The Play! framework can be Version The Play framework 
Hulinalu uses the Play Framework