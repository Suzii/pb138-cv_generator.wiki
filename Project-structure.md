Project is using Standard Directory Layout of Maven based projects. 

JSP pages are located in **/webapp ** folder which also contains subdirectories for CSS and JS files.

Project is further structured into Java packages.
* **cz.muni.fi.pb138.cv.common** - contains SpringConfig.file. Spring is used for instantiations of service classes as well as configuring the whole application according to values in properties file.
* **cz.muni.fi.pb138.cv.servlets** - constains Java servlets
* **cz.muni.fi.pb138.cv.servlets.utils** - contains some util files for servlets for better unit testing
* **cz.muni.fi.pb138.cv.service** - contains CvService.java and UserService.java intergaces and their implementations. Mocked implementations are also included, which were used in early stages of development and are also used in unit tests of servlets util classes.
* **cz.muni.fi.pb138.cv.transformation** - contains Xml2Json and Json2Xml interfaces and their implementations.

Test packages are placed in test/ directory.

Another directories which are part of the downloaded project are:
* **pb138-database** - constains database files and util files like XML Schema and XSLT Transformation.
* **sample_data** - contains sample XML, JSON, XSLT Transformation, XML Schema and resulting PDF files.
* **defence** - contains files used for project defence including screenshots and PDF presentation.
