### **User Story 1: Login**
As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.

1. Will the user enter a username or an email address to login?
* User will login with an email 

2. What routes should we use for login?
* The user will login at the ```/login``` route

3. Where should the user be redirected after login?
* The user will be redirected to the home page with a new session.

4. What happens if the user doesn't exist yet?
* Redirect to the signup page. 

5. What happens if the user enters the wrong password?
* Display the message "Login failed for the provided username and password"

6. Should this story include allowing a user to reset their password?
* No; could be a future feature.

7. Should logging in use session-based or use token-based authentication?
* Session-based authentication. 

8. How long should the user session last?
*  --- minutes of inactivity or the window is closed.

9. How can I log out?
* Once the user is logged in, there will be a logout button in the navbar that will end the session.

### **User Story 2: Register**
As an unauthorized user, I want to be able to register as a user via a form, so that I can log in.

1. What information are we collecting from the user?
* We are collecting the first name, last name, email, username and password.

2. What does the UX look like? What does the form look like? How simple is it?
* A simple form 

3. Where should the user be redirected after signup?
* User should be redirected to the user home page with a logged-in session.

4. What happens if the user has signed up previously? (what makes a user unique?)
* The user would not be allowed to use an existing email.

5. What are the password requirements?
* Must have one special character, one digit, one capital letter, and one lowercase letter, and be at least 7 characters long.

6. What happens if the user's password isn't strong enough?
* Display a message that indicates the password does not fulfill the strength requirements.

7. Do we need a confirmation email?
* Not for MVP.

8. What data do we need to store?
* First name, last name, email, profile photo, bio and hashed password.

### User Story 3: Goals
As an authorized user I want to be able to set a goal with a description of the goal, steps to complete the goal and a deadline

1. Where on the site can I create a goal and where will it be visible?
* The user home page will have a create goal button, and they will be visible from the home page. 

2. How many goals can a user have?
* As many as they want to make. 

3. Can a goal be deleted?
* They can be deleted.

4. Can a user edit a goal?
* Users can update a goal and mark it as completed. 


### User Story 4: Journal
1. What are the features of a Journal? 
*  There will be multiple journal templates that will allow a user to save their thoughts and feelings based on a prompt. Journals will also have a 'mood' section where the user can track their mood across multiple journal entries

2. Can a user have multiple journal entries?
* A user can have as many journals as they want  

### User Story 5: Community Page
1. What is on a community page?
* The community page will allow users to make posts and interact with other users. Users will be able to comment and like posts from other users. The community page is meant to allow users to talk with and encourage people dealing with similar issues.
2. Can a user delete a post from the community page?
* Yes

3. Will there be different sub communities on the community page?
* Not at this point, hopefully at some point


