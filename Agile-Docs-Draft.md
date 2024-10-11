Persona - a student or end-user who has no prior knowledge or experience with information architecture 

# Initiative - 
As a user I want to be able to successfully register and login to the system. I want to be able to use this user account system to register and login. 

## Epic : User Registration
- As a user I want to be able to register

### Story : Registration Page
- As a user, I want to be brought to the registration page to create an account when I click the register button

**Acceptance Criteria** : 
- In the user interface, there needs to be a page that directs the user to the registration page if they click the register button
- The registration form loads with the fields email, username and password

### Story : Email
- As a user, I want to be able to enter my email for registration

**Acceptance Criteria** : 
- The email must not have been already registered in the database
- The email must be a valid email address with the @ symbol

### Story : Username
- As a user, I want to be able to enter my username for registration

**Acceptance Criteria** : 
- The username has to be at least 4 characters long
- The username cannot exceed 20 characters in length

### Story : Password
- As a user, I want to be able to enter my password for registration

**Acceptance Criteria** : 
- The password must be at least 8 characters long
- The password must have numbers and characters
- There must be at least 1 capital letter in the password

### Story : Submit 
- As a user, I want to be able to submit my registration information 

**Acceptance Criteria** : 
- Clicking the submit button adds the users information to the database and adds them as an existing member
- Gives an error message if any of the fields in the registration page was entered incorrectly

## Epic : User Login
- As a user, I want to login after registering

### Story : Login Page
- As a user, I want to be able to login to the site once I have already been registered

**Acceptance Criteria** : 
- In the user interface, there needs to be a login button that directs the user to the login page
- The page loads with the fields : email and password
- The password field hides the characters that are written inside of it

### Story : Username 
- As a user, I want to be able to enter my username that I registered

**Acceptance Criteria** : 
- The username credential must match what is already logged in the database of existing users

### Story : Password
- As a user, I want to be able to enter my password that I made when I registered 

**Acceptance Criteria** : 
- The password field hides the characters that are written inside of it
- The password must match what is in the database for their account they registered for.

### Story : Login Button
- As a user, I want to be able to press the login button once all of my information has been entered

**Acceptance Criteria** : 
- All of the users credentials must be correct in order to login
- It will successfully login the user and bring them to the homepage 

### Story : Reset Password
- As a user, I want to be able to reset my password

**Acceptance Criteria** : 
- The user can click on the link to be brought to the reset password page

## Epic : Reset Password Page
- As a user I want to be able to reset my password 

### Story : Reset Password Page
- As a user, I want to be brought to the reset password page when I click the reset password button

**Acceptance Criteria** :
- The reset password form loads with the email field

### Story : Email for reset password
- As a user, I want to be able to enter my email that I registered already, so I can reset my password

**Acceptance Criteria** :
- The email must match the email of existing users in the database
- The email must have the @ symbol and a .com at the end

### Story : Reset Password Button 
- As a user, I want a reset password button to click after entering my email to reset my password

**Acceptance Criteria** :
- Only clickable once an email has been entered into the email form
- Will trigger a reset password email sent to the email that the user entered in the email field in the reset password page

---

Work In progress -
Story : Account Management
- As a user, I want to be able to view and update my account details

Acceptance Criteria : 
- Once successfully logged in, the user can go to their account details page
- The user can update their email and password on that page
- The users new password has to meet the password requirements (password length, characters and #'s, at least 1 capital letter)
- The changes are saved for the users account if all of their input (email and password) was entered correctly. 


 
