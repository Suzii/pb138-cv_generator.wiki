To run the CV Generator web app locally, it is required, that your PC has installed:
* Tomcat
* PdfLaTeX

The initial configuration of application is required after download. It is necesarry to specify paths to your pdflatex.bin and tell the application the exact location of its database which is downloaded along with the project.

To do this, open properties file **pb138-cv_generator/cv-generator/src/main/resources/cvgenerator.properties** and change the values of:
* database.folder -- absolute path to pb138-database which is located in root directory of downloaded project
* latex.folder -- absolute path to the pdflatex.bin of your TeX distribution

The initial configuration of the application should now be finished. You now have to build the project and run it in Tomcat.

Enjoy :)