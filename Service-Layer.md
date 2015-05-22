## UserService

UserService class is used for work with database of users.Path to database is given in the constructor of class. The database is implemented with XML file, which has structure :

      <users>
          <user>
             <login>text</login>
             <passwordHash>text</passwordHash>
          </user>
             .
             .
             .
      </users>

When user tries to log in, service checks if user already exists in database and then verifies his credentials. Values of login and passwrod hash are getted from XML file using XPath. 

Hashing is done using PasswordHash class, which was downloaded with licencies. Class used PBKDF2 salted password hashing to keep password safe and sound (example of password hash for "anicka" : 1000:b68e1c104aa09597830401cc4a8e67c0c3b8b8d7ed64f65e:027b02be78a738c8072de181d5ab970cd2369ffa8dc20e0d). 

Registering of new users is also available, but each login must be unique.

PasswordHash class source:
 * Author: Taylor Hornby, havoc AT defuse.ca
 * www: http://crackstation.net/hashing-security.htm

***
## CvService
CvService class is used for work with Cv of users. Constructor takes as arguments path to database folder and also path to pdflatex.exe folder.

The class take care of saving cv from web application. By the saving are made these processes:

1. Transform Json to XML.
2. Validate XML with given XML Schema.
3. If XML is valid then is saved to the database with name : <login>.xml. 

Loading of Cv is made in reverse order without validating.

This class provided generating the PDF file of CV. First XML file of cv is transformed to tex file using XSLT transformation. Langauge of cv (sk/en) is injected into transformation. Then process with parameters of path to pdflatex.exe folder (which was given in constructor) and absolute path to tex file is builded. When the process is started PDF Cv is generated with some other files. After downloaded PDF through web application all unnecessary files are deleted.