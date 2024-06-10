## Users

### Sign Up

* As an unregistered user, I should be able to sign up for the website by clicking the "Sign Up" button.
  * When I click the "Sign Up" button, a modal appears that contains the signup form
    * The form has fields for my username/email, and password. Below is a "Submit" button.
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
  * The achievements page starts as a grid of cards for each achievement category.
  * If I click on a category, then the page redirects to the subcategories of said category.
    * If I click on a subcategory, then the main section of the page populates with:
      * A list of achievements in the subcategory.

### View an Achievement's Details

* Clicking on a single achievement populates the "full details" section with the achievement.
  * The full details of an achievement include the name, description, and sub criteria (if any).

### Track an Achievement

* If I am logged in, the full details section of the achievement page has a crosshair icon that I can click.
  * Clicking the button will add it to my tracked achievements list.
  * This button indicates if I already have it tracked or not, since my tracked achievements list can only have 1 of each achievement.

### View Tracked Achievements

* If I press the Tracker icon on the navbar, a popup sidebar appears.
  * This sidebar contains all of my tracked achievements (as well as mounts.)
  * Clicking on an achievement will close the modal and populate the main page with the selected subcategory and achievement.
  * This feature is similar to a "cart" on an e-commerce site, except the quantity of an achievement cannot be modified.

### Modify Tracked Achievement Notes

* If I press the "Comment" button next to an achievement, a modal pops up, allowing me to edit my personal note for it.
  * If I fill out the input field and press submit, my note will appear on the tracker list.
  * Additionally, If I have the achievement selected, my note will appear in the full details screen.

### Untrack an Achievement

* If I press the delete button on an achievement in this list, it is removed.
* I can also select the crosshairs in the full details page to untrack the achievement.

## Mounts

### View All Mounts

* As a registered OR unregistered user, I can view a list of all mounts that exist in World of Warcraft.
  * The mounts page has a list on the left containing alphabetized categories of mounts.
  * If I click on a category, then the main section of the page populates with:
    * A list of mounts in the selected category.

### View a Mount's Details

* Clicking on a single mount populates the "full details" section with the mount.
  * The full details of an achievement include the name, description, and source of the mount.

### Track a Mount

* If I am logged in, the full details section of the mount page has a crosshairs icon
  * Clicking the button will add it to my tracked mounts list.
  * This button indicates if I already have it tracked or not, since my tracked mounts list can only have 1 of each mount.

### View Tracked Mounts

* If I press the Tracker icon on the navbar, a popup sidebar appears.
  * This sidebar contains all of my tracked mounts (as well as achievements.)
  * Clicking on a mount will close the modal and populate the main page with the selected category and mount.

### Modify Tracked Achievement Notes

* If I press the "Comment" button next to a mount, a modal pops up, allowing me to edit my personal note for it.
  * If I fill out the input field and press submit, my note will appear on the tracker list.
  * Additionally, If I have the mount selected, my note will appear in the full details screen.

### Untrack an Achievement

* If I press the delete button on a mount in this list, it is removed.
* I can also select the crosshairs in the full details page to untrack the mount.