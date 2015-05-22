The root of this repository contains following directories:
* [**JavaDoc/apidocs**](https://github.com/Suzii/pb138-cv_generator/tree/master/JavaDoc/apidocs) - contains JavaDoc documentation of the project.
* [**application-deploy**](https://github.com/Suzii/pb138-cv_generator/tree/master/application-deploy) - contains files necessary for deployment of the application.
* [**cv-generator**](https://github.com/Suzii/pb138-cv_generator/tree/master/cv-generator) - contains all project cource codes.
* [**final-reports**](https://github.com/Suzii/pb138-cv_generator/tree/master/final-reports) - contains final reports of all developers.
* [**pb138-database**](https://github.com/Suzii/pb138-cv_generator/tree/master/pb138-database) - contains database files and util files like XML Schema and XSLT Transformation necessary for application to run properly. This directory should be referenced from application properties file. For more info, visit [App configuration page](https://github.com/Suzii/pb138-cv_generator/wiki/Application-configuration).
* [**sample_data**](https://github.com/Suzii/pb138-cv_generator/tree/master/sample_data) - contains sample XML, JSON, XSLT Transformation, XML Schema and resulting PDF files.
* [**defence**](https://github.com/Suzii/pb138-cv_generator/tree/master/defence) - contains files used for project defence including screenshots and PDF presentation.

Project is using Standard Directory Layout of Maven based projects. 

JSP pages are located in **/webapp** folder which also contains subdirectories for CSS and JS files.

Project is further structured into Java packages.
* **cz.muni.fi.pb138.cv.common** - contains SpringConfig.file. Spring is used for instantiations of service classes as well as configuring the whole application according to values in properties file.
* **cz.muni.fi.pb138.cv.servlets** - constains Java servlets
* **cz.muni.fi.pb138.cv.servlets.utils** - contains some util files for servlets for better unit testing
* **cz.muni.fi.pb138.cv.service** - contains CvService and UserService interfaces and their implementations. Mocked implementations are also included, and were utilized in early stages of development and are also used in unit tests of servlets util classes.
* **cz.muni.fi.pb138.cv.transformation** - contains Xml2Json and Json2Xml interfaces and their implementations.

Test packages are placed in test/ directory.