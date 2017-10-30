The implementation view,  also known as the development view, describes a system from the programmer's perspective. 
The UML component diagram is the main diagram used to describe the system's components and how they interact.

# Component Diagram

[[images/ComponentView.jpg]]

The diagram above outlines the components implemented in the Habitat platform and their interactions.
The Android Habitat component interacts with the various PHP interfaces in order to access mySQL and make changes to the remote database.

The components provide the following functionality:

1. **Android Habitat** provides the user interface through which users can enter sign-up, login and evaluation data, as well as view existing evaluations and flag houses as favourites.
2. **PHP Interfaces** provide Android Habitat with the following:
* Sign Up interface provides the application with the functionality to create new users
* Log in interface provides the application with the functionality to verify that a user exists
* Fetch weights provides the application with the functionality to retrieve weights to evaluate a house
* Submit evaluation provides the application with the functionality to create new evaluations for persistent storage
* View evaluation provides the application with the functionality to retrieve existing evaluations
* List evaluations provides the application with the functionality to retrieve all evaluations meeting a certain criteria
* Flag fav provides the user with the ability to favourite a house
* Check fav provides the application with the functionality to check if the current user has favorited a house
3. **The mySQL interface** provides PHP with the functionality to make its changes to the database