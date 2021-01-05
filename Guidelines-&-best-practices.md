# Table of contents
* [Project structure](#project-structure)
* [Aliases](#aliases)
* [Database](#database)
* [Styling](#styling)
* [Naming conventions](#naming-conventions)
* [Testing](#testing)

# Project structure
The structure of a project is essential to have a solid base to build on and allow the project to nicely scale.\
See:
- https://cheesecakelabs.com/blog/efficient-way-structure-react-native-projects/
- https://thoughtbot.com/blog/best-practices-while-developing-a-react-native-app

# Aliases
Creating and using aliases avoid nested imports, path errors and improve the readability of the code.

# Database
This project use Realm (mobile database). We need to separate the rendering (view) from the business logic (BU, Model).

# Styling
* Global styling must be at one place (in the Styles directory). We have one file for each "type": color, typo, buttons, spacing. There is also an index file. See https://thoughtbot.com/blog/structure-for-styling-in-react-native for more information. It will allow us to easily implement features like *Themes* or *Night mode*.
* We can go further by separating the style from the component. See https://www.reactnative.guide/8-styling/8.3-separating-styles-from-component.html. \
* For the themes, see https://www.reactnative.guide/8-styling/8.1-theme-variables.html

# Naming conventions
See https://unbug.gitbooks.io/react-native-training/content/45_naming_convention.html

# Testing
Every part of the code should be tested. We can use **Jest** to automate these tests. See https://reactnative.dev/docs/testing-overview
