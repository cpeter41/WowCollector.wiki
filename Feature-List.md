## 1. Users

* Users can sign up, log in, and log out.
  - Dedicated buttons for sign up and log in.
  - Modal pop ups when buttons are clicked.
    - Sign up and login modals have respective forms.
* Users can use a demo log in to try the site.
  - Dedicated demo log in button on the navigation bar
* Logged in users are directed to the main page.
  - The main page consists of a navbar containing user info, character info, and the category of collection they are viewing.
  - Users logged in will see a dedicated Logout button from the profile dropdown in the user management section.
* Any user, logged in or not, can view a character's collections.
  - Only a logged in user can start tracking a character.
    - Link structure: `/us/{serverSlug}/{characterName}`
    - Characters not tracked by the site will return a 404

## 2. Achievements

* Users can click "Achievements" in the middle of the navbar.
  - Achievements page has a selection of achievement categories
    - Each category has a list of achievements.
  - Users can select an achievement to have its details appear in the main window.
  - If the user is logged in and has an attached character, 
    - The achievements list will be modified to indicate which have been obtained.
* Achievement can be "tracked", which adds it to a list of tracked achievements for user reference.
  - Achievements can only be tracked if user is logged in.
  - Tracked achievements can be removed from list.
  - Tracked achievements can be reordered in list.
* Tracked achievements can be viewed in a popup sidebar.

## 3. Mounts

* Users can click "Mounts" in the middle of the navbar.
  - Mounts page has a selection of mount source categories
    - Each category has a list of mounts.
  - Users can select a mount to have its details appear in the main window.
  - If the user is logged in and has an attached character, 
    - The mounts list will be modified to indicate which have been obtained.
* Mount can be "tracked", which adds it to a list of tracked mounts for user reference.
  - Mounts can only be tracked if user is logged in.
  - Tracked mounts can be removed from list.
  - Tracked mounts can be reordered in list.
* Tracked mounts can be viewed in a popup sidebar.

## 4. Titles

* Users can click "Titles" in the navbar.
  - Titles page has a list of titles.
  - Users can select a title to have its details appear in the main window.
  - If the user is logged in and has an attached character, 
    - The titles list will be modified to indicate which have been obtained.
* Title can be "tracked", which adds it to a list of tracked titles for user reference.
  - Titles can only be tracked if user is logged in.
  - Tracked titles can be removed from list.
  - Tracked titles can be reordered in list.
* Tracked titles can be viewed in a popup sidebar.

## 5. Heirlooms

* Users can click "Heirlooms" in the navbar.
  - Heirlooms page has a list of heirlooms.
  - Users can select an heirloom to have its details appear in the main window.
  - If the user is logged in and has an attached character, 
    - The heirlooms list will be modified to indicate which have been obtained.
* Heirloom can be "tracked", which adds it to a list of tracked heirlooms for user reference.
  - Heirlooms can only be tracked if user is logged in.
  - Tracked heirlooms can be removed from list.
  - Tracked heirlooms can be reordered in list.
* Tracked heirlooms can be viewed in a popup sidebar.

## 6. BONUS: Pets

* Users can click "Pets" in the middle of the navbar.
  - Pets page has a selection of pet source categories
    - Each category has a list of pets.
  - Users can select a pet to have its details appear in the main window.
  - If the user is logged in and has an attached character, 
    - The pets list will be modified to indicate which have been obtained.
* Pet can be "tracked", which adds it to a list of tracked pets for user reference.
  - Pets can only be tracked if user is logged in.
  - Tracked pets can be removed from list.
  - Tracked pets can be reordered in list.
* Tracked pets can be viewed in a popup sidebar.

## 7. BONUS: Toys

* If character is being tracked, then users can click "Toys" in the navbar.
  - Toys page has a selection of toy source categories
    - Each category has a list of toys.
  - Users can select a toy to have its details appear in the main window.
  - If the user is logged in and has an attached character, 
    - The toys list will be modified to indicate which have been obtained.
* Toy can be "tracked", which adds it to a list of tracked toys for user reference.
  - Toys can only be tracked if user is logged in.
  - Tracked toys can be removed from list.
  - Tracked toys can be reordered in list.
* Tracked toys can be viewed in a popup sidebar.