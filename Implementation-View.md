The implementation view,  also known as the development view, describes a system from the programmer's perspective. 
The UML component diagram is the main diagram used to describe the system's components and how they interact.

# Component Diagram

[[images/ComponentView.jpg]]

The diagram above outlines the components implemented in the Habitat platform and their interactions.
The Android Habitat component interacts with the various PHP interfaces in order to access mySQL and make changes to the remote database.

The components provide the following functionality:

1. **Android Habitat** provides the user interface through which users can enter sign-up, login and evaluation data, as well as view existing evaluations and flag houses as favourites.
2. **PHP Interfaces** provide Android Habitat with the following:
* eufhuei
* woei