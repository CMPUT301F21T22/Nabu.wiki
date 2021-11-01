# Data Model

## Friendship

Responsibilities:
- Tracks the two users who are in a Friendship relationship
- Friend1(String), user email
- Friend2(String), friend's email

Collaborators:
- [User](#user)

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

## Habit Event List

Responsibilities:
- Stores a list of Events of a Habit in the order of their creation (String)
  - Event Date (String)
  - Comments (String)
  - Photo 
  - Location

Collaborators:
- [Habit Event](#habit-event)

## My Card Adapter

Responsibilities:
- Handles constructing cards representing that day's relevant habits
  -[My Day Fragment](#my-day-fragment)
- Changes card contents when clicked on by a user to indicate whether or not a habit has been done that day
- Detects and relays when a card is clicked to indicate whether or not a habit has been done that day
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

Collaborators:
- [Habit Event](#habit-event)
- [Habit Occurrence](#habit-occurrence)
- [Habit Progress](#habit-progress)
- [Habit List](#habit-list)

## Social Fragment

Responsibilities:
- Displays the habits of other users that have been allowed by the user, a.k.a. "friends"
- Allows for the user to add habits from "friends" to their own habits
- Allows for the user to send a request to be "friends" with another account
- Displays a list of "friend" requests by other users
- Allows for user to accept or reject "friend" requests
- Allows for user to remove "friends"
- Holds a list of users that are "friends"

Collaborators:

- [Add Friend Fragment](#add-friend-fragment)
- [Confirmation Fragment](#confirmation-fragment)
- [Friendship](#friendship)

## Habits Fragment

Responsibilities:
- Holds the existing list of habits
- Create new habits and stores relevant data
- Allows the user to edit existing habits
- Allows the deletion of existing habits

Collaborators:
- [Habit](#habit)
- [Habit List](#habit-list)
- [Confirmation Fragment](#confirmation-fragment)
- [Edit Habit Fragment](#edit-habit-fragment)

## Events Fragment

Responsibilities:
- Holds the existing list of a habit's events
- Creates new habit events and stores relevant data
- Allows the user to edit existing events
- Allows the deletion of existing events

Collaborators:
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