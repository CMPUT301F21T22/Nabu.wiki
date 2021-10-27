# Oct. 14, 2021

## Agenda

- Finalizing Part 2
- How to organize work for Part 3
- Navigating GitHub issues
- Setting up the Android Studio project
- Best practices for working collaboratively on code

## Minutes

How do we handle data sync conflicts?
- We could overwrite based on the most recent data, based on timestamp
- We could present a choice to use local data, or cloud data

Timezones and timestamps:
- Use either standardized UTC, or a unix time stamp when uploading a timestamp to the server, or comparing against timestamps retrieved from the server

Firestore user data:
- Before authentication, we'll treat the Firestore as a single user profile
- **We should design Firestore collection access such that we can modify the paths to accommodate user profiles later**

# Oct. 26, 2021

## Agenda

- Progress in the last week
- Being transparent with progress on GitHub
- Issues with communication
- Work for the next week, and how to assign work going forward
