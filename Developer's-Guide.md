
# Building and Testing
Building, testing, and running Hulinalu requires three components: this project Java 6 SDK or greater, and version 2.3.8 of the Play! Framework. 

1. Install the Java SDK.
2. Install [version 2.3.8](https://www.playframework.com/download) of the Play! framework. Installation instructions can be found [here](https://www.playframework.com/documentation/2.3.x/Installing).
3. Fork, clone, download, or otherwise get a copy of this project from GitHub.
4. Obtain an API key from Google for location services. Instructions for obtaining a key can be found [here](https://developers.google.com/maps/documentation/javascript/tutorial#api_key).

Once all these components have been installed, it's best to check if everything was setup correctly. From a terminal, go to the directory with the Hulinalu project and type:

    $ activator test

This will build the project and run the available tests. If all goes well, this should just pass and you're all set to work with the project. To run the application, just type:

    $ activator run

This will perform a build and start the development web server. To view the application, use your favorite development browser and go to "localhost:9000". Play! may need to build some additional files, so the first load may take a bit. If everything was setup properly, you should see the main page:

# Structure
This section provides an overview of the structure of the project. Hulinalu follows the typical MVC design pattern and is organized in the default structure provided by the Play! framework. 

## Model
The model has two components: Locations and Features. Locations represent, not surprisingly, a specific location. It contains coordinates, associated images, a list of features, and any other data relevant to a location. Features represent user updatable components such as crowd size, parking conditions, etc. Presently, the model is simply a simulated, in-memory database. Information contained within the application is volatile and generally isn't reliable. All source for the model is in the "app/models" subdirectory.

## View
There are currently three primary elements to the project: the main landing page, the results list, and the location page. Each element has a primary HTML and Less (compiles to CSS) file for each page. These files are located in the "app/views" subdirectory of the project. Supporting code is stored in "utility" directories and contains commonly used widgets and styles.

## Controller
The controller processes all requests and is implemented in the "Application.java" file in the "app/controllers" subdirectory. All search requests are sent with the GET protocol - this allows the resulting URL to be bookmarked where as updates are sent using POST requests. Due to the nature of the update widget used to display feature status and collect user input without page reloads, Javascript is used to asynchronously generate Ajax requests. 

# Location Services
The application uses the Google Maps API to gather location information and display maps. In order to use this application you must add your own key in the "Main.scala.html" file of the project. Replace "YOUR_KEY" in the following code with a key obtained from Google. 

    https://maps.googleapis.com/maps/api/js?key=YOUR_KEY