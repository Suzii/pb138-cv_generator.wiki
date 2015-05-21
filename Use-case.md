### A. New User ###
1. User creates an account on signup page. Application ensures there are no two users with same login.
2. After successfull account creation, User is redirected to edit page and blank form is displayed.
3. User fills in the form. Basic data validation is done realtime in the user browser using JavaScript. 
4. User tries to save changes by clicking "Save" button on the botton of the page.
5. Data fron the form is posted to server. It is validated once more with XML Schema. 
     1. If validation is successful, resulting XML file is stored and success message is displayed to user. 
     2. In case of an error, message is displayed to user, informing him about what happened. 
         1. User can try to fix problems he was informed about by editing from content and continues with step 4.
6. User goes to profile page by clicking on "Go to profile" button at the top of the page.
7. User chooses language of the resulting CV by picking one of supported languages form the drop-down list.
8. User clicks on "Download PDF" button.
9. In a few seconds, PDF of User's CV will be downloaded.
10. User can then:
    1. log out,
    2. go back to edit page and repeats the proces from step 3.

### B. Existing User ###
1. User logs in on login page.
2. User is redirected to edit page and the form is already prefilled with previously saved content, which was loaded from the database.
3. User follows steps 3. - 10. from part A.