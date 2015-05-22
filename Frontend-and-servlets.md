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

## Technologies
### JSP and Java Servlets
The application backend is written in Java using Servlets API. Servlets logic ensures logging in of users using session attribute. Form validation and all other complex tasks are done in separet classes which are all unit tested. Servlets heavily depend on UserService and CVService interfaces. Servlets do logging of all important events.

In edit.jsp and profile.jsp, the JSON object containing CV of logged in user is injected into a JavaScript property. It is later utilized by AngularJS framework.

### HTML5
HTML pages use HTML5 standard. The biggest advantage is the form validation using HTML5 iput type attribute values. Together with AngularJS and Bootstrap CSS this ensures seamless user experience of client side validation with direct indication of invalid data enterd.

Since AngularJS uses many custom attributes, "data-" prefix was added so that all pages are HTML5 valid.

### AngularJS
AngularJS framework is utilized on edit.jsp and profile.jsp pages. It handles all the work with form data on edit.jsp. It was chosen because of it MVC architecture and easy data binding which requires only adding additional HTML attributes. 

Thanks to Angular, user is not restricted on how many elements "phone" or "employment" he wants to have in his CV, with minimal code overhead. The form is dynamic and new elements can be added or deleted by simply clicking on buttons.

After clicking on "Save" button, default form action is overriden in JavaScript code and custom HTTP POST method is initiated, with payload containing JSON of user defined data. The POST action is handled by servlet, it extracts the JSON and send it to service layer which handles all other work. Depending on the result of recieved data validation, message is sent back to JavaScript code and is later displayed to user.

### Bootstrap CSS
Bootstrap library was used as primary source of Cascading Style Sheets. The main advantage of using Bootstrap is its responsivenes. It ensures that the page content is properly displayed according to device it is being viewed on. Some other custom CSS styles were defined in main.css and sticky-footer.css. 
