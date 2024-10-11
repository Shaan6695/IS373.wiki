Persona - a student or end-user who has no prior knowledge or experience with information architecture 

# Initiative - 
As a user I want to be able to register and login to the system

## Epic : User Registration
- As a user I want to be able to register

### Story : Registration Page
- As a user, I want to be brought to the registration page to create an account when I click the register button

Acceptance Criteria : 
- In the user interface, there needs to be a page that directs the user to the registration page if they click the register button
- The registration form loads with the fields email, username and password

### Story : Email
- As a user, I want to be able to enter my email for registration

Acceptance Criteria : 
- The email must not have been already registered in the database
- The email must be a valid email address with the @ symbol

### Story : Username
- As a user, I want to be able to enter my username for registration

Acceptance Criteria : 
- The username has to be at least 4 characters long
- The username cannot exceed 20 characters in length

### Story : Password
- As a user, I want to be able to enter my password for registration

Acceptance Criteria : 
- The password must be at least 8 characters long
- The password must have numbers and characters
- There must be at least 1 capital letter in the password

### Story : Submit 
- As a user, I want to be able to submit my registration information 

Acceptance Criteria : 
- Clicking the submit button adds the users information to the database and adds them as an existing member
- Gives an error message if any of the fields in the registration page was entered incorrectly

## Epic : User Login
- As a user, I want to login

### Story : Login Page
- As a user, I want to be able to login to the site once I have already been registered

Acceptance Criteria : 
- In the user interface, there needs to be a page that directs the user to the login page

### Story : Username 
- As a user, I want to be able to enter my username that I registered

Acceptance Criteria : 
- The username credential must match what is already logged in the database of existing users

### Story : Reset Password
- As a user, I want to be able to reset my password

Acceptance Criteria : 
- The user is brought to the reset password page
- There is a field to enter their email they registered with 
- The email will be sent to the user with instructions on how to reset their password
- Their new password must meet the requirements (password length, characters and #'s, at least 1 capital letter)

### Story : Account Management
- As a user, I want to be able to view and update my account details

Acceptance Criteria : 
- Once successfully logged in, the user can go to their account details page
- The user can update their email and password on that page
- The users new password has to meet the password requirements (password length, characters and #'s, at least 1 capital letter)
- The changes are saved for the users account if all of their input (email and password) was entered correctly. 


 
