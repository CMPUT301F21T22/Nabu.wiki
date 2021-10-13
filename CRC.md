# Data Model

## Friendship

Responsibilities:
- Tracks the two users who are in a Friendship relationship

Collaborators:
- [User](#user)

## Habit

Responsibilities:
- Maintain details of a habit

Collaborators:
- [Habit Event](#habit-event)
- [Habit Occurrence](#habit-occurrence)
- [Habit Progress](#habit-progress)

## Habit Occurrence
- Maintains what days of the week a habit occurs

## Habit Progress
- Tracks how closely a user is following the plans for a habit

Collaborators:
- [Habit Occurrence](#habit-occurrence)

## Habit List

Responsibilities:
- Stores a list of habits to display
- Allows for user to add habits to list
- Allows for user to delete habits from list
- Allows for user to edit list
- Organizes list whenever it is updated
- Allows for the deletion of all habits and their habit

Collaborators:
- [Habit](#habit)

## Habit Event

Responsibilities:
- Gathers details of user's habit event
- Gathers date and time of habit event

Collaborators:
- [Photo](#photo)

## Habit Event List

Responsibilities:
- Stores a list of Habit Events of a Habit in order of their creation
- Allows for the removal of Habit Events from the list
- Allows for the addition of Habit Events from the list

Collaborators:
- [Habit Event](#habit-event)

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

Requirements:
- Displays the habits that are relevant to that day
- Displays the progress of the last week for the habits that are relevant to that day
- Allows user input to mark if they have done a task or not

Collaborators:
- [Habit Occurrence](#habit-occurrence)
- [Habit Progress](#habit-progress)
- [Habit List](#habit-list)

## Habits Fragment

Responsibilities:
- Holds the existing list of habits
- Create new habits and stores relevant data
- Allows the user to edit existing habits
- Allows the deletion of existing habits

Collaborators:
- [Habit List](#habit-list)

# Minor UI Fragments

## Add Friend Fragment

Responsibilities:
- Collect a user input email

Collaborators:
- [User](#user)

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

## Confirmation Fragment

Responsibilities:
- Displays a warning message about the consequences of an action
- Allows the user to take an affirmative action, or cancel