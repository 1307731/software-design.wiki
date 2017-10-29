# Component Diagram

[[images/ComponentView.jpg]]

The diagram above outlines the components implemented on the platform, and their interactions.
The android habitat component interacts with the various PHP interfaces in order to access mySQL and make changes to the database.

The components provide the following functionality:

1. **Android Habitat** provides the user interface through which users can enter sign-up, login and evaluation data, as well as view existing evaluations and flag houses as favourites.
2. **PHP Interfaces** provide Android Habitat with the following:
a. 