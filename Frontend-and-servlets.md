According to he assignment, the application should support creation of user accounts, saving and later editing created CVs by the user. 

## Web interface
The web interface basicaly consists of four web pages:
### login page 
Already registed user is able to log in and edit existing CV. User can also move to sign-up page in case he wants to create a new account.


### sign-up page
User can create a new account here. The application ensures there are no two users with same login. In case user tries to use an already existing username, he is informed about it and asked to pick a different username.

### edit page
Contains a form with all necessary attributes for standard curriculum vitae.

If the user's CV is already present in the database, the form will be prefilled with previously saved data. Otherwise blank form is displayed. 

After filling in all necessary fields, user can click on "Save" button. First validation is done on the client side using JavaScript. If an error occures, user is informed about it by inline error message and the errorneous fields will have red border.

Additional validation takes place on the server side. The CvServiceImpl.java class is used here, precisely its checkValidity method. The user data in form of XMl document is validated by XML schema. If any invalid content is found (which should not happen because of extensive JavaScript validation), the error message with schema validation result is displayed to user. He can the accordingly fix the invalid from content and try to save the data once more. No prefilled content is lost.

Once valid form is saved, the XML file is stored in database. User can then move to profile page.

### profile page
Contains basic contact information about logged in user. User can download his CV here. He can also select the language it the resulting CV. Currently supported languages are English and Slovak. After selecting the language and pressing the "Download" button, servlets call methos for generating the CV and the PDF file is downloaded by the browser.