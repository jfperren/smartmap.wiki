# SmartMap wiki
This wiki quickly explains the global architecture of the SmartMap app and the main design choices. The application is composed by an android client app that display informations to the user on a map and a server backend that clients use to share data.

## The client app
### Running tests for the client
As the client app uses GooglePLayServicesLib, the Espresso tests cannot be run on an AVD. Even with GooglePLayServicesLib installed on the AVD, an error popup spawns on test start and Espresso doesn't know what to do with it... So tests must be run on a real android device with GooglePLayServicesLib installed on it.  
Unit tests can be run on the emulator.

## The server
The different users of the app communicate with each other through a server. Communication is done with HTTP(S) and the server backend is coded in PHP.
### A few words about PHP and Silex
[Silex](http://silex.sensiolabs.org/) is a lightweigh PHP framework based on Symfony 2's components. It allows to declare routes for the app matching to functions. These functions are typically regrouped by functionnality in separate classes called controllers. These controllers depend on other classes to manipulate the app data, repositories for the database in our case. The instances of these classes are provided to the controller at construction, according to the dependency injection pattern.  
The controllers and repositories are abstracted by interfaces, allowing to easily switch between different implementations, for example to manage authentication (currently we are using facebook but it is easy to change).  
This architecture leads to code that is loosely coupled and easy to maintain and unit test by mocking dependencies.
### Access page
For a simple demo of server interactions, [here](http://girod.ddns.net/postServer.html) is a simple html page to send requests to the server from the web browser.
### Running server unit tests
In order to run the tests you must install the dependencies of the project with composer (the package manager for php) by running  
`composer install`  
in the server directory.
To run the tests for the repositories, you need to have a database with the right tables running and configured in a phpunit configuration file (A template is provided in server/tests/). The table structure can be found in the Documentation/SQL schema directory.
The tests can be run with the following command in the server repository:  
`phpunit --bootstrap vendor/autoload.php --configuration tests/phpunit.xml tests/`
