The application [WAR file](https://github.com/Suzii/pb138-cv_generator/blob/master/application-deploy/cv-generator-1.0-SNAPSHOT.war) is included in root directory of the project. 
To run the CV Generator web app locally, it is required, that your PC has installed:
* Tomcat
* PdfLaTeX

You also have to download the directory [pb138-database](https://github.com/Suzii/pb138-cv_generator/blob/master/application-deploy/pb138-database.rar) containing additinal files that are requided for application to work properly. 

The initial configuration of application is required after downloading the above mentioned files. It is necesarry to specify paths to your pdflatex.bin and tell the application the exact location of its database.

To do this, open properties file **cv-generator/src/main/resources/cvgenerator.properties** (in the WAR file or in source codes if you cloned the whole repository) and change the values of:
* database.folder -- absolute path to pb138-database which should have been downloaded by now
* latex.folder -- absolute path to the pdflatex.bin of your TeX distribution

The initial configuration of the application should now be finished. You can now deploy the WAR file to the webapps of your Tomcat distribution, or if you cloned whole repository, build the source codes and run the application.

Enjoy :)