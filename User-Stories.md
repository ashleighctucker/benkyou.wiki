# General

##  Replace default README File
### User Story
As a Project Manager, I want to see a completed Readme file so that I can understand more about your project. 
### Acceptance Criteria
- [ ] Readme located at the root of your project has been updated with info from the wiki.   



## Replace default favicon File
### User Story
As a Project Manager, I want to see an updated favicon so that I can easily identify your application in a list of tabs. 
### Acceptance Criteria
- [ ] Favicon has been updated from the default icon provided by the project starter



## Deploy for the first time
### User Story
As a Developer, I want to deploy Manabu to Heroku so that I can make sure I can deploy changes consistently. 
### Acceptance Criteria
- [ ] The cloned starter app has been deployed to Heroku.



## Create About Links on the Home Page
### User Story
As a Developer, I want to display links to my GitHub and LinkedIn profiles so that prospective hiring managers can learn more about me after looking at my project. 
### Acceptance Criteria
- [ ] Links to your LinkedIn and GitHub profiles should appear on the homepage of your application 


***
# User Auth

## Sign Up Functionality
### User Story
As a User, I want to create an account so I can use Manabu. 
### Acceptance Criteria
- [ ] A link/button appears in the navigation for Sign Up (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a sign up modal.
- [ ] After filling out the form and clicking a Submit button an account is created. 
- [ ] The user is redirected to profile
- [ ] The user has some indication that the user is now logged in. 



## Login Functionality
### User Story
As a User, I want to login with my previously created account so I can use Manabu. 
### Acceptance Criteria
- [ ] A link/button appears in the navigation for Log In (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a login modal.
- [ ] After filling out the form with username and password and clicking a Login button the user is logged in.  
- [ ] The user is redirected to their profile.
- [ ] The user can visually identify they’ve been logged in by having their Name displayed in the navigation bar. 



## User Error handling Complete
### User Story
As a Developer, I want to validate the LogIn/Signup forms being submitted so my users have a good experience when using Manabu. 
### Acceptance Criteria
- [ ] (Log In) If the username/password combination is wrong, or the user does not exist the login fails. 
- [ ] (Log In) A message is displayed to the end user indicating which fields are invalid. 
- [ ] (Sign Up) If the username/email already exists, the signup form fails
- [ ] (Sign Up) A message is displayed to the end user indicating which fields are invalid. 



## Logout Functionality Complete
### User Story
As a Logged In User, I can log out of my account so I can ensure it isn’t used without my permission. 
### Acceptance Criteria
- [ ] A link/button appears in the navigation for Log Out (only when logged in)
- [ ] When clicking this button/link the session ends and the user is logged out. 
- [ ] When refreshing the page or traveling to other pages the user does not appear to be logged in 
- [ ] The logged out user can log in with a separate account without issue. 



## Demo Login Functionality Complete
### User Story
As a Project Manager, I can use a Demo Account so that I can use Manabu without having to use the signup form.  
### Acceptance Criteria
- [ ] A button appears in the login and signup modals to login to the Demo account.
- [ ] When clicking this button/link the user is automatically logged in as a Demo User (a previously created account for testing) without the need to fill out the signup/login form. 
- [ ] The user is redirected as if they successfully completed the Log In form.



## Auth Styling Complete
### User Story
As a User, I would like to see at least basic styling on the signup and login forms so that the application doesn’t appear too similarly to the default application provided. 
### Acceptance Criteria
- [ ] Sign up and Login forms have been styled appropriately. 

***
# Decks

## Deck Creation
### User Story
As a logged in user, I would like to be able to create a new deck so that I can add cards to it. 
### Acceptance Criteria
- [ ] The profile page has a button that links to a page to create a new deck
- [ ] The deck form takes a title, cover photo url, and will have a dropdown option to choose a category.
- [ ] A message is displayed to the end user indicating which fields are invalid, if any fields left blank. (photo url is optional)
- [ ] After clicking the create deck button a new deck is created and the user is redirected to the deck view.


## Deck Editing
### User Story
As a logged in user, I would like to be able to edit my decks. 
### Acceptance Criteria
- [ ] The deck view will have an edit button that will then allow you to edit the title/photo url/category of the deck
- [ ] A message is displayed to the end user indicating which fields are invalid, if any fields left blank. (photo url is optional)
- [ ] After clicking the save edit button the deck edit is saved and the user remains on that deck's view page. 


## Deck Deleing
### User Story
As a logged in user, I would like to be able to delete my decks. 
### Acceptance Criteria
- [ ] On the deck view page there is button to delete the deck, which brings up a confirmation modal. 
- [ ] The confirmation modal will tell you that this cannot be undone, and the cards in your deck will not be removed if you don't move them to another deck first. There will be a cancel button and a confirm delete button. 
- [ ] The cancel button will close the modal 
- [ ] The confirm delete button will cascade delete the deck, with all of its cards, and redirect to the profile page. 


***
# Cards

## Card Creation
### User Story
As a logged in user, I would like to be able to add cards to my deck. 
### Acceptance Criteria
- [ ] On the deck view page, I will have a button to add a card to a deck. 
- [ ] This will bring you to a card creation form, which will take title, pronunciation, type, definition, example, image_url, and emoji. Most of which will be optional except for title, definition, and type. 
- [ ] A message is displayed to the end user indicating which fields are invalid.
- [ ] A new card is created when the create card button is clicked 
- [ ] On creation the user is directed back to the deck view. 

## Card Editing
### User Story
As a logged in user, I would like to be able to edit the cards in my decks. 
### Acceptance Criteria
- [ ] On the deck view page, I will have buttons on each card to edit the card.
- [ ] This will bring you to a card edit form, which will take title, pronunciation, type, definition, example, image_url, and emoji. Most of which will be optional except for title, definition, and type. You can also switch which deck this card is associated with on the edit page, with a dropdown menu option of you other existing decks. 
- [ ] A message is displayed to the end user indicating which fields are invalid.
- [ ] The card is edited once the edit card button is clicked
- [ ] On creation the user is directed back to the deck view. (will be the new deck, if the user changed which deck the card is associated with)

## Card Deleting
### User Story
As a logged in user, I would like to be able to delete my cards.
### Acceptance Criteria
- [ ] On the deck view page, I will have buttons on each card to delete the card.
- [ ] This will pull up a confirm delete modal, which will tell you this cannot be undone. 
- [ ] There will be a cancel and a confirm delete button
- [ ] The cancel button will close the modal
- [ ] The confirm delete button will delete the card 


***
# Deck Lists

## Deck List Creation
### User Story
As a logged in user, I would like to be able to create a list of decks. 
### Acceptance Criteria
- [ ] On a user's profile page, there will be a button to link to create a deck list. 
- [ ] This will pull up a form to create a new deck list, which will allow you to search for decks and choose them to add them to your list. You will also need to add a title. 
- [ ] A message is displayed to the end user indicating which fields are invalid.
- [ ] A new list is created when the create list button is clicked 
- [ ] Redirects to the Deck List view (similar to deck view)

## Deck List Editing
### User Story
As a logged in user, I would like to be able to edit a list of decks. 
### Acceptance Criteria
- [ ] On the deck list view, you will have a button to edit the deck list. 
- [ ] This will pull up a modal to add/remove decks to the list. Or change the title. 
- [ ] A message is displayed to the end user indicating which fields are invalid.
- [ ] The list is edited when the edit list button is clicked 
- [ ] Redirects to the Deck List view (similar to deck view)


## Deck List Deleting
### User Story
As a logged in user, I would like to be able to delete a list of decks. 
### Acceptance Criteria
- [ ] On the deck list view, you will have a button to delete the deck list. 
- [ ] This will pull up a confirm delete modal. 
- [ ] There will be a cancel and confirm delete button. 
- [ ] The modal closes on cancel
- [ ] The list is deleted when the confirm delete button is clicked 
- [ ] Redirects to the profile page


***
# Badges

## Badge Viewing
### User Story
As a logged in user, I can see my badges in my profile. 
### Acceptance Criteria
- [ ] On each deck page there is a button to mark the deck as mastered 
- [ ] After mastering decks, users are sometimes rewarded badges which will be displayed on the profile page 