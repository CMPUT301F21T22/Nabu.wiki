# Data Model

## Follower List

Responsibilities:
- Tracks the other users who the user is following
  - Following(ArrayList<String>), list of the emails of the users that they are following

Collaborators:
- [User](#user)
- [User Repository](#user-repository)

## Social List Adapter*

Responsibilities:
- Constructs views that represent a user, their habits, and recent completed habit events
- Creates and handles a popup menu when the user clicks on a button next to a habit view
- Allows the user to add an existing habit from another user to their habit list

Collaborators:
- [Habit](#habit)
- [Habit List](#habit-list)
- [Follower List](#follower-list)

Note: May be further split up in the future

## Habit

Responsibilities:
- Maintain details of a habit
  - Title (String)
  - Reason (String)
  - Start Date (Date)
  - What days of the week (String)
    - [Habit Occurrence](#habit-occurrence)

Open the Habit: 
- View Event
  - [Habit Event List](#habit-event-list)

Collaborators:
- [Habit Event](#habit-event)
- [Habit Occurrence](#habit-occurrence)
- [Habit Progress](#habit-progress)

## Habit Occurrence

Responsibilities:
- Maintains what days of the week a habit occurs
  - Day List (array<int>)

Collaborators:
- [Habit](#habit)

## Habit Progress
Responsibility:
- Tracks how closely a user is following the plans for a habit

Collaborators:
- [Habit Occurrence](#habit-occurrence)

## Habit List

Responsibilities:
- Stores a list of habits to display separately
  - Title (String)
  - Reason (String)
  - Start date (Date)
  - what days of the week (String)
    - [Habit Occurrence](#habit-occurrence)
- Overflow menu
  - View Event button
    - [Habit Event List](#habit-event-list)
  - Edit Habit button
    - [Edit Habit Fragment](#edit-habit-fragment)
  - Delete Habit button
- Organizes list whenever it is updated
  -  sorting the Habits alphabetically
  -  sorting the Habit Event by time

Collaborators:
- [Habit Occurrence](#habit-occurrence)
- [Habit Event List](#habit-event-list)
- [Edit Habit Fragment](#edit-habit-fragment)
- [User](#user)

## Habit Card

Responsibilities:
- Keeps track of a habit card's data
- Keeps track of a habit card's state (expanded or not expanded)

Collaborators:
- [Habit](#habit)
- [Event](#event)

## Habit Card Adapter

Responsibilities:
- Constructs cards that represent habits
- Creates and handles a popup menu when user clicks on button
- Allows the user to edit existing habit
- Allows the deletion of existing habit
- Allows the user to change to a view of a habit's events

Collaborators:
- [Habit](#habit)
- [Habit List](#habit-list)
- [Habit Event List Adapter](#habit-event-list-adapter)

## Habit Event

Responsibilities:
- Gathers details of user's habit event
  - Event Date(Date)
  - Comments (String)
  - Photo
    - [Photo](#photo)
  - Location

Collaborators:
- [Photo](#photo)

## Habit Event Comparator

Responsibilities:
- Compares the dates of two events

Collaborators:
- [Event](#event)

## Habit Event List

Responsibilities:
- Stores a list of Events of a Habit in the order of their creation (String)
  - Event Date (String)
  - Comments (String)
  - Photo 
  - Location

Collaborators:
- [Habit Event](#habit-event)

## Habit Event Card Adapter

Responsibilities:
- Constructs cards that displays event elements
- Creates and handles a popup menu when user clicks on button
- Allows the user to edit existing event
- Allows the deletion of existing event

Collaborators:
- [Habit](#habit)
- [Habit List](#habit-list)
- [Habit Event List Adapter](#habit-event-list-adapter)

## My Day Card

Responsibilities:
- Stores a habit
  - Habit (habit)
- Stores a corresponding habit event for each day of the last 7 days
  - WeekEvents (ArrayList<Event>)
- Stores a null object on days that events were not completed

Collaborators:
-[Habit](#habit)
-[Habit Event](#habit-event)
-[My Day Fragment](#my-day-fragment)

## Complete Card Adapter

Responsibilities:
- Handles constructing cards representing that day's relevant habits that are complete.
  -[My Day Fragment](#my-day-fragment)
- Changes card when clicked on by a user to indicate a habit has not been done that day
- Detects and relays when a card is clicked to indicate a habit has not been done that day
  -[My Day Fragment](#my-day-fragment)

Collaborators:
-[My Day Fragment](#my-day-fragment)

## Incomplete Card Adapter

Responsibilities:
- Handles constructing cards representing that day's relevant habits that are incomplete.
  -[My Day Fragment](#my-day-fragment)
- Changes card when clicked on by a user to indicate a habit has been done that day
- Detects and relays when a card is clicked to indicate a habit has been done that day
  -[My Day Fragment](#my-day-fragment)

Collaborators:
-[My Day Fragment](#my-day-fragment)

## User

Responsibilities:
- Stores user's email (String)
- Stores user's password (String - hashed and salted, or whatever format Firebase provides to us)

## Photo

Responsibilities:
- Maintains data for a digital image

# Primary UI Fragments

## Authentication Fragment

Responsibilities:
- Perform single sign-on authentication
- Collect user email & password

Collaborators:
- [User](#user)

## My Day Fragment

Responsibilities:
- Displays the habits that are relevant to that day
- Displays the progress of the last week for the habits that are relevant to that day
- Allows user input to mark if they have done a task or not
- Creates a habit event when a user confirms they have done the corresponding habit for that day
- Allows user to edit a habit event after they have done the corresponding habit for that day
- Displays the habits of other users that are followed by the user

Collaborators:
- [Habit Event](#habit-event)
- [Habit Occurrence](#habit-occurrence)
- [Habit Progress](#habit-progress)
- [Habit List](#habit-list)
- [Social List Adapter](#social-list-adapter)

## Social Fragment

Responsibilities:
- Displays the habits of other random users
- Allows for the user to add habits from others to their own habits
- Allows for the user to follow or unfollow another account
- Updates relevant data of who the users is following

Collaborators:
- [Follower List](#follower-list)
- [Social List Adapter](#social-list-adapter)
- [Confirmation Fragment](#confirmation-fragment)
- [Social Picker](#social-picker)

## Habits Fragment

Responsibilities:
- Holds the existing list of habits
- Create new habits and stores relevant data
- Handles the display of a list of cards representing the habits
- Holds the existing list of a habit's events
- Creates new habit events and stores relevant data
- Allows the user to edit existing events
- Allows the deletion of existing events

Collaborators:
- [Habit](#habit)
- [Habit List](#habit-list)
- [Confirmation Fragment](#confirmation-fragment)
- [Edit Habit Fragment](#edit-habit-fragment)
- [Habit List Adapter](#habit-list-adapter)
- [Habit Event](#habit-event)
- [Habit Event List](#habit-event-list)
- [Edit Habit Event Fragment](#edit-habit-event-fragment)

## Settings Fragment

Responsibilities:
- Allows the user to log out of their account
- Allows the user to 'reset' their account by deleting all habits and associated data
- Handles 'reset,' deleting all habits and associated data when prompted

Collaborators:
- [Authentication Fragment](#authentication-fragment)
- [Confirmation Fragment](#confirmation-fragment)
- [Habit List](#habit-list)

# Minor UI Fragments

## Add Friend Fragment

Responsibilities:
- Collect a user input email (String)

Collaborators:
- [User](#user)

## Confirmation Fragment

Responsibilities:
- Displays a warning message about the consequences of an action
- Allows the user to take an affirmative action, or cancel

## Edit Habit Fragment

Responsibilities:
- Allows user input to edit habit details
  - Title (String)
  - Reason (String)
  - Start date (Date)
  - What days of the week it should occur (Habit Occurrence)
- Performs validation of the habit details
  - Ensure Title is less than 20 characters
  - Ensure Reason is less than 30 characters
  - Ensure Start date is valid

Collaborators:
- [Habit](#habit)
- [Habit Occurrence](#habit-occurrence)

## Edit Habit Event Fragment

Responsibilities:
- Takes user input to edit the details of an event

Collaborators:
- [Habit Event](#habit-event)
- [Edit Photo Fragment](#edit-photo-fragment)

## Edit Photo Fragment

Responsibilities:
- Take user input to remove or select a new photo

Collaborators:
- [Habit Event](#habit-event)
- [Photo](#photo)

# Database Handling Classes:

## Event Repository

Responsibilities:
- Retrieve event data from database
- Deposit event data within proper event lists
- Ensure consistency between database and local data
- Inform listening objects of changes to the data

Collaborators:
- [Event](#event)
- [Event List](#event-list)

## Habit Repository

Responsibilities:
- Retrieve habit data from database
- Deposit habit data within proper habit list
- Ensure consistency between database and local data
- Inform listening objects of changes to the data

Collaborators:
- [Habit](#habit)
- [Habit List](#habit-list)

## User Repository

Responsibilities:
- Retrieve User data from database
- Deposit user data within User object
- Ensure consistency between database and local data
- Inform listening objects of changes to the data

Collaborators:
- [User](#user)
- [Follower List](#follower-list)

## Event Controller

Responsibilities:
- Update/write event data to userbase

Collaborators:
- [Event](#event)
- [Event List](#event-list)

## Habit Controller

Responsibilities:
- Update/write habit data to userbase

Collaborators:
- [Habit](#habit)
- [Habit List](#habit-list)

## User Controller

Responsibilities:
- Update/write User data to userbase

Collaborators:
- [User](#user)
- [Follower List](#follower-list)

## Add Event Command

Responsibilities:
- Calls on controllers to add an event to the database

Collaborators:
- [Event Controller](#event-controller)

## Add Habit Command

Responsibilities:
- Calls on controllers to add a habit to the database

Collaborators:
- [Habit Controller](#habit-controller)

## Add User Command

Responsibilities
- Calls on controllers to add a user to the database

Collaborators
- [User Controller](#user-controller)

## Delete Habit Command

Responsibilities:
- Calls on controllers to delete a habit from the database

Collaborators:
- [Habit Controller](#habit-controller)

## Delete Event Command

Responsibilities:
- Calls on controllers to delete an event from the database

Collaborators:
- [Event Controller](#event-controller)

## Update Habit Command

Responsibilities:
- Calls on controllers to update a habit in the database

Collaborators:
- [Habit Controller](#habit-controller)

## Update Event Command

Responsibilities:
- Calls on controllers to update an event in the database

Collaborators:
- [Event Controller](#event-controller)

## Update User Command

Responsibilities:
- Calls on controllers to update a user's information in the database

Collaborators:
- [Habit Controller](#habit-controller)

## Social Picker

Responsibilities:
- Creates and stores array of random users from the database
  - RandomAccounts(ArrayList<String>), list of the emails of the randomly chosen users

Collaborators:
- 

# View Models

## Edit Event View Model

Responsibilities:
- Handles interactions within the view of the edit event view
- Updates events based on changes to fields

Collaborators:
- [Update Event Command](#update-event-command)
- [Event](#event)

## Edit Habit View Model

Responsibilities:
- Handles interactions within the view of the edit habit view
- Updates habits based on changes to fields

Collaborators:
- [Add Habit Command](#add-habit-command)
- [Update Habit Command](#update-habit-command)
- [Habit](#habit)
- [Occurrence](#occurrence)
- [User](#user)

## My Day View Model

Responsibilities:
- Handles interactions within the view of the my day fragment view
- Creates events and changes habit card contents based on clicks within the view

Collaborators:
- [Event](#event)
- [Habit](#habit)
- [My Day Card](#my-day-card)
- [User](#user)
- [Add Event Command](#add-event-command)
- [Delete Event Command](#delete-event-command)

## Settings View Model

Responsibilities:
- Handles interactions within the view of the settings fragment view
- Updates app settings based on clicks within the view

Collaborators:
- [User Repository] (#user-repository)
- [User](#user)

## Social View Model

Responsibilities:
- Handles interactions within the view of the social fragment view
- Updates user's followers when clicking to add a follow request
- Updates user's pending followers when clicking to add or reject a follow request
- Updates habit lists when clicking to add a habit from another user

Collaborators:
- [User Repository] (#user-repository)
- [User](#user)

## Habits View Model

Responsibilities:
- Handles interactions within the view of the habits fragment view
- Updates habits and events based on interactions

Collaborators:
- [Event](#event)
- [Event Chronological Comparator](#event-chronological-comparator)
- [Habit](#habit)
- [Habit Card](#habit-card)
- [User](#user)
- [Add Event Command](#delete-event-command)
- [Delete Event Command](#delete-habit-command)
