# User Stories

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
    * I would like the website to log me in upon successful completion of the lob-up form.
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

## Lego Sets

### Create Lego Sets

* As a logged in user, I want to be able to add new lego sets.
  * When I'm on the `/new-lego` page:
    * I can complete a "create set" form and add the lego set to my collection of sets.
      * So that I can share the sets I have available to trade.

### Viewing Lego Sets

* As a logged in _or_ logged out user, I want to be able to view a selection of the available lego to trade.
  * When I'm on the `/legosets` page:
    * I can view the ten most recently added sets.
      * So that I can review the available sets and add them to my wishlist.

* As a logged in _or_ logged out user, I want to be able to view a specific lego set.
  * When I'm on the `/lego/:id` page:
    * I can view the details of the lego sets.
      * So that I can message the owner of the set about trading or add the set to my wishlist.

### Updating Lego Sets

* As a logged in user, I want to be able to edit my Lego Sets by clicking an Edit button associated with the Lego Sets on my profile page.
  * When I'm on the `/users/:id/lego` page:
    * I can click "Edit" to make permanent changes to Lego Sets I have added.
      * So that I can fix any errors I make in my Lego Sets.

### Deleting Lego Sets

* As a logged in user, I want to be able to delete my Lego Sets by clicking a Delete button associated with the Lego Sets on my profile page.
  * When I'm on the `/users/:id/lego` page:
    * I can click "Delete" to permanently delete a Lego Sets I have added.
      * So that when I realize I shouldn't I no longer want to trade this set, I can easily remove it.

## Tags

### Create Tags

* As a logged in user, I want to be able to add tags to my lego sets.
  * When I'm on the `/lego/:id` page:
    * I can click a button "Add Tags" and a pop up window prompts me to add tags.
      * So that my lego sets can be grouped with similar sets.

### Viewing Tags

* As a logged in _or_ logged out user, I want to be able to view the tags of the available lego to trade.
  * When I'm on the `/legosets` page:
    * I can view the tags of the lego sets.
      * So that I can review the available sets with tags that interest me.

* As a logged in _or_ logged out user, I want to be able to view a specific lego sets tags.
  * When I'm on the `/lego/:id` page:
    * I can view the tags as part of the details of the lego sets.
      

### Updating Tags

* As a logged in user, I want to be able to edit my Tags by clicking an Edit button associated with the Lego Sets on my profile page.
  * When I'm on the `/users/:id/lego` page:
    * I can click "Edit Tags" to make permanent changes to Tags I have added.
      * So that I can fix any errors I make in my Tags.

### Deleting Tags

* As a logged in user, I want to be able to delete my Lego Sets by clicking a Delete button associated with the Tags on my profile page.
  * When I'm on the `/users/:id/lego` page:
    * I can click "Delete Tag" to permanently delete a Tag I have added.
      * So that when I realize I shouldn't I no longer want a tag on this set, I can easily remove it.

## Direct Messages

### Create Messages

* As a logged in user, I want to be message other users.
  * When I'm on the `/lego/:id` or `/user/:userId` page:
    * I can message other users about their lego sets.
      

### Viewing Messages

* As a logged in user, I want to be able to view the messages I've sent and received.
  * When I'm on the `/users/:userId/inbox` page:
    * I can view the ten most recently received messages.
      * So that I respond to messages I've received.
  * When I'm on the `/users/:userId/outbox` page:
    * I can view the ten most recently sent messages.
      * So that I review the messages I've sent.

### Deleting Message Threads

* As a logged in user, I want to be able to delete message threads by clicking a Delete button associated with the messages in my inbox.
  * When I'm on the `/users/:userId/inbox` page:
    * I can click "Delete" to permanently delete a message tread.
      * So that when I am done with a conversation, I can delete the thread and keep my inbox organized.

## Search/Filter

### Search Lego Sets

* As a logged in _or_ logged out user, I want to be able to search available lego sets.
  * When I'm on the `/legosets` page:
    * I can complete a use the search box to filter sets by name, id, theme, tags.
      * So that I can easily find sets I am looking for.

### Viewing Search results

* As a logged in _or_ logged out user, I want to be able to view a selection of the available lego that match my search criteria.
  * When I'm on the `/legosets` page:
    * I can view the relevant lego sets.
      * So that I can review the sets and add them to my wishlist.