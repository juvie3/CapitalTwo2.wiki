## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

##
## Checking Accounts

### Create Checking Account

* As a logged in user, I want to be able to sign up for a new Checking Account.
  * When I'm on the `/checking/new` page:
    * I can create a new account
      * So that I can have a place to safely keep my money

### View Checking Account

* As a logged in user, I want to be able to view all the transactions from and to my checking account, and see how much money I have left.
  * When I'm on the `/checking` page:
    * I can view all transactions in order of most recent to least recent.
  * When I'm on the `/checking/categories/<type>` page:
    * I can filter by transaction type

* As a logged in user, I want to be able to view a specific transaction and its details.
  * When I'm on the `/transactions/<int:id>` page:
    * I can view the content of the transaction, as well as the associated details.

### Updating Checking Account

* As a logged in user, I want to be able to edit my Checking Account by clicking an Edit button.
  * When I'm on the `/checking/edit` page:
    * I can click "Edit" to make permanent changes to my Checking Account.
      * So that I can fix any errors I make in creating the account, or if personal information has changed such as email.

### Deleting Checking Account

* As a logged in user, I want to be able to delete my Checking Account by clicking a cancel button.
  * When I'm on the `/checking/delete` page:
    * I can click "Cancel" to permanently delete my checking account, and information is given on how my funds will be sent to me.
      * I should expect a confirmation modal before my account is permanently deleted.

##
## Money Transfers

### Initiate Money Transfers

* As a logged in user, I want to be able to start a money transfer.
  * When I’m on the `/moneytransfer/create` page:
    * I can initiate a money transfer.
      * I will be asked who I am sending the funds to and when I want it sent.
      * After confirming the information, the transfer will go into a pending status.

### Pending Money Transfers

* As a logged in user, I want to be able to view a pending money transfer.
  * When I’m on the `/moneytransfer/<int:id>` page:
    * I can view the detail of the money transfer.

### Updating Pending Money Transfers

* As a logged in user, I want to be able to update a pending money transfer by clicking an Update button.
  * When I’m on the `/moneytransfer/<int:id>/` page:
    * I can click “Update” to update the information needed for a money transfer.
      
### Deleting Pending Money Transfers

* As a logged in user, I want to be able to delete a pending money transfer by clicking a Delete button.
  * When I’m on the `/moneytransfer/<int:id>/` page:
    * I can click “Delete” to permanently delete a pending money transfer.

### Sending a Pending Money Transfers

* As a logged in user, I want to be able to complete a pending money transfer by clicking a Send button.
  * When I’m on the `/moneytransfer/<int:id>/` page:
    * I can click “Send” to send the pending money transfer to the intended receiver.
    * I should expect a modal to confirm that decision before it is completed.

##
## Credit Cards (possible future implementation)

##
## Car Loans (possible future implementation)

##
## Investment Accounts (possible future implementation)