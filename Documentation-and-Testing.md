### Documentation
All source codes are properly documented using JavaDoc documentation. Generated JavaDocs in form of web pages can be found in folder [JavaDoc/apidocs](https://github.com/Suzii/pb138-cv_generator/tree/master/JavaDoc/apidocs).

These wiki pages should serve as an additional documentation of the developed application. For configuring the application visit [App configuration page](https://github.com/Suzii/pb138-cv_generator/wiki/Application-configuration).

### Logging
Application backend uses Java sfl4j and logback libraries for logging. All errors are properly logged in ERROR level and all other actions in DEBUG level. Logging is done to the console output for easy debugging in development process and logging to files for release version is ensured as well. Logging configuration is placed in logback.xml file.

### Testing
All used interfaces and their implementations are unit tested. JUnit library was utilized for this.

Unit testing of XSLT transformation itself was done as well.

