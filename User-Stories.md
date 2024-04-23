# Users

## Sign Up
As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
When I'm on the /signup page:
I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
I would like the website to log me in upon successful completion of the sign-up form.
So that I can seamlessly access the site's functionality
When I enter invalid data on the sign-up form:
I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
So that I can try again without needing to refill forms I entered valid data into.
## Log in
As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
When I'm on the /login page:
I would like to be able to enter my email and password on a clearly laid out form.
I would like the website to log me in upon successful completion of the lob-up form.
So that I can seamlessly access the site's functionality
When I enter invalid data on the log-up form:
I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
So that I can try again without needing to refill forms I entered valid data into.
# Demo User
As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
When I'm on either the /signup or /login pages:
I can click on a Demo User button to log me in and allow me access as a normal user.
So that I can test the site's features and functionality without needing to stop and enter credentials.
Log Out
As a logged in user, I want to log out via an easy to find log out button on the navigation bar.


# Cart
> Create, Read, Update, Delete

## Create Cart
* As a logged-in user, I want to be able to add opportunities to my cart.
* On the /opportunity/:opportunityId page, there should be an 'Add to Cart' button for adding opportunities.

## Read Cart
In my navigation bar, I should be able to view my cart in detail (opportunity(s) and Subtotal).
Clicking on the 'View Cart' button should redirect me to /user/:userId/cart, displaying all items in my cart.
## Update Cart
* As a logged-in user, I want to update my cart item in my cart.
* Clicking the trash can icon will allow for me to remove item from cart.

## Delete Cart
* While I'm the logged-in user, I want to be able to delete opportunities from my cart with a delete button.
* Clicking 'Delete' should update the subtotal and remove the item(s) from the cart.


# Reviews
> Create, Read, Update, Delete

## Create Review
As a logged-in user, I want to be able to create a review upon an opportunity.
If I have completed a booking with the brand a badge of "verified review" will appear
On the /opportunity/:opportunityId page, there should be a 'Create Review' button prompting a new review window.
The review window should allow me to input a review rating and description.
## Read Reviews
As a user I want to be able to view all reviews of a business, regardless if I'm logged in or out.
When I am on the /opportunity/:opportunityId page, I should be able to view the opportunity in detail along with all its reviews.
## Update Review
As a logged-in user and owner of my review, I want to have the ability to update my existing review by clicking an 'Edit' button.
When I am on the /opportunity/:opportunityId page, I can click on an 'Edit' button associated with my review to make changes.
## Delete Review 
As a logged-in user, I want to delete my existing review by clicking a 'Delete' button.
A 'Delete' button next to my review should allow me to remove it from the opportunity page.