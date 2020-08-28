### User Story 1: Login  
As a user I want to be able to login to my account to view my emails  
[Core Feature]  
Priority: High  
Risk: High  
Story Points: 3   
Sub Stories:  
* As a user I want to navigate to the login page to be able to login
* As a user I want to submit my email and password to securely login
* As a user I want to be taken to the emails page after a successful login

Task Breakdown:  
* Make default login page
* Take user’s email and redirect to Gmail sign-in page
* Redirect back the the client page with a gmail token
* Handle Gmail API OAuth 2 for signing in

### User Story 2: Compose, Edit, and Send Emails  
As a user I want to be able to interact with my emails in a way that allows me to express my ideas with others  
[Core Feature]  
Priority: High  
Risk: High  
Story Points: 5  
Sub Stories:  
* As a user I want to be able to click a button to *compose* new emails
* As a user I want to be able to view and *edit* my drafts so that I may return to writing an email at a later time
* As a user I want to be able to *send* my finished emails so that others will receive my messages in their inbox

Task Breakdown:  
* Create compose email modal
* Add button for composing new emails that will display the compose email modal
* Add tab for viewing previous drafts
* User should be able to select previous draft and continue where they left off
* Composing emails should display a modal that allows for the specification of “To”, “Subject”, “Attachments”, and “Message”.
  * If the user is trying to continue composing a message from a draft, the compose email modal should display with the fields populated with it’s previous information
* Add a send button to the compose email modal.

### User Story 3: Search  
As a user I want to be able to search my emails so that I can refine what emails are shown to me.  
[Core Feature]  
Priority: High  
Risk: Low  
Story Points: 3  
Sub Stories:  
* As a user I want to be able to open a search field.
* As a user I want to be able to type search terms or phrases into the search field.
* As a user I want to be able to see results of the search that contain the search terms or phrases.  

Task Breakdown:  
* Add a text field that allows for phrases and terms to be entered into
* Add a button that on click calls the search function and passes through the text from the text field
* Create a function that returns only the emails that contain the phrases or terms passed into the function. 

### User Story 4: Add Attachments 
As a user I want to be able to Send Attachments with my Email  
[Core Feature]  
Priority: High  
Risk: High  
Story Points: 3  
Sub Stories:  
* As a user I want to be able to click a button to upload an attachment from my computer. 
* As a user I want my attachment to be added to my email and sent correctly to the recipient 
* As a user I want to be able to remove my attachment if I decide I do not want to send it  

Task Breakdown:  
* Add button to give option to upload attachment
* Allow user to choose file from local file system and attach it to the email
* Add button that cancels the action of adding an attachment
* Allow user to remove attachment from email, if one was previously added  

### User Story 5: Forward  
As a user I want to be able to take an email that I have received and be able to send  it to another email address.  
[Core Feature]  
Priority: High  
Risk: Medium  
Story Points: 3  
Sub Stories:  
* As a user I want to be able to open an email that I have received
* As a user I want to be able to click a button that says “Forward”
* As a user I want to be able type in a destination email address for the email and click send. 

Task Breakdown:  
* Add a button to the email display that onclick opens a forward email modal.
* Create a modal that allows the user to input a target email address and has two buttons, cancel and add. 
* On click of the add button, it triggers the function that takes the target email address and forwards the email contents. 
* Create function that takes a given email address and a email from the users account and sends it to the target email. 
