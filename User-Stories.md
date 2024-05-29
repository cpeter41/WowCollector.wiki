## Users

### Sign Up

* As an unregistered user, I should be able to sign up for the website by clicking the "Sign Up" button.
  * When I click the "Sign Up" button, a modal appears that contains the signup form
    * The form has fields for my username, profile image, and password. Below is a "Submit" button.
    * Clicking the image "field" opens up a selection modal that contains a list of predefined profile images.
      * A random picture from this list is chosen by default.
    * The submit button should redirect the user to the main page (if form validations pass).
  * When I enter invalid data on the sign-up form:
    * The website should inform me of the validations I failed to pass.
    * I can try again without needing to refill forms I entered valid data into.

### Log in

* As an unregistered user, I should be able to log in by clicking the "Log in" button.
  * When I click the "Log in" button, a modal appears that contains the log in form.
    * The log in form has the fields username and password. Below is a "Log In" button.
    * The log in button should redirect me to the main page (if form validations pass).
  * When I enter invalid data on the log-in form:
    * The website should inform me of the validations I failed to pass.
    * I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered user, I should be able to sign in as a demo user.
  * When I'm on the landing page, I should see a "Demo User Log In" button next to the "Sign Up" and "Log In".
    * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I should be able to log out from the User Management dropdown menu in the navbar.
  * On the dropdown menu, there is a "Log Out" button.
     * When clicked, I am logged out and redirected to the landing page.

## Achievements 

### View All Achievements

* As a registered OR unregistered user, I can view a list of all achievements that exist in World of Warcraft.
  * The achievements page has a list on the left containing categories and subcategories of achievements.
  * If I click on a category, then the subcategories populate below the category in the list.
    * If I click on a subcategory, then the main section of the page populates with a list of achievements in that subcategory.

### View an Achievement's Details

* Clicking on a single achievement populates the main section with the full details of the achievement.
  * The full details of an achievement include the name, description, category, subcategory, source, and reward (if any).

### Track an Achievement

* The full details section of the achievement page has a "Track this Achievement" button somewhere at the top.
  * If I am logged in, clicking the button will add it to my tracked achievements list.
  * This button indicates if I already have it tracked or not, since my tracked achievements list can only have 1 of each achievement.
  * If I am not logged in, I am prompted with a message saying that I should log in to use this feature.

### View Tracked Achievements

* If I press the Tracker icon on the navbar, a popup sidebar appears.
  * This sidebar contains all of my tracked achievements (as well as mounts.)
  * This feature is similar to a "cart" on an e-commerce site, except the quantity of an achievement cannot be modified.

### Modify Tracked Achievements Order

* My tracked achievements are in a list.
  * If I hold and drag an achievement, I can change the order that the achievements are displayed in.
  * This allows me to re-prioritize my list in the event that I am using this as a "todo" list.

### Untrack an Achievement

* If I press the delete button on an achievement in this list, I am prompted with a modal.
  * The modal asks me if I am sure if I would like to untrack this achievement.
* I notice a small message on the top of the tracker list telling me that If I hold `SHIFT` while clicking a delete button, I can delete faster.
  * If I hold `SHIFT`and click the delete button on an achievement, it is immediately removed from the list without a confirm modal.

## Mounts

### View All Mounts

* As a registered OR unregistered user, I can view a list of all mounts that exist in World of Warcraft.
  * The mounts page has a list on the left containing categories of mounts.
  * If I click on a category, then the main section of the page populates with a list of mounts in that subcategory.

### View a Mount's Details

* Clicking on a single mount populates the main section with the full details of the mount.
  * The full details of an achievement include the name, description, category, and source of the mount.

### Track a Mount

* The full details section of the mount page has a "Track this Mount" button somewhere at the top.
  * If I am logged in, clicking the button will add it to my tracked mounts list.
  * This button indicates if I already have it tracked or not, since my tracked mounts list can only have 1 of each mount.
  * If I am not logged in, I am prompted with a message saying that I should log in to use this feature.

### View Tracked Mounts

* If I press the Tracker icon on the navbar, a popup sidebar appears.
  * This sidebar contains all of my tracked mounts (as well as achievements.)

### Modify Tracked Mounts Order

* My tracked mounts are in a list.
  * If I hold and drag a mount in this list, I can change the order that the mounts are displayed in.
  * This allows me to re-prioritize my list in the event that I am using this as a "todo" list.

### Untrack a Mount

* If I press the delete button on a mount in this list, I am prompted with a modal.
  * The modal asks me if I am sure if I would like to untrack this mount.
* I notice a small message on the top of the tracker list telling me that If I hold `SHIFT` while clicking a delete button, I can delete faster.
  * If I hold `SHIFT`and click the delete button on a mount, it is immediately removed from the list without a confirm modal.