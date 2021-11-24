## Oct. 14, 2021

### Agenda

- Finalizing Part 2
- How to organize work for Part 3
- Navigating GitHub issues
- Setting up the Android Studio project
- Best practices for working collaboratively on code

### Minutes

How do we handle data sync conflicts?
- We could overwrite based on the most recent data, based on timestamp
- We could present a choice to use local data, or cloud data

Timezones and timestamps:
- Use either standardized UTC, or a unix time stamp when uploading a timestamp to the server, or comparing against timestamps retrieved from the server

Firestore user data:
- Before authentication, we'll treat the Firestore as a single user profile
- **We should design Firestore collection access such that we can modify the paths to accommodate user profiles later**

## Oct. 26, 2021

### Attendees
- tliu1
- wigandt
- jtvuong
- h1an1
- amalik2

### Pre-Meeting Planning

1 Progress: What have we gotten done.
- 1.1: If we haven't gotten much done, what is the obstacle? What is stopping us? How can we avoid these in the future?

2 Branches, GitHub: Why have we not seen much activity from GitHub?
- 2.1: Two members have not even made branches yet
- 2.2: No actual code has been pushed by four of the members

3 Communication: There has been no communication since our last meeting on the discord server itself except for two members
- 3.1: It's concerning if one does not ask for clarity on other people's code, since that implies they may not be considering the other pieces in the puzzle
- 3.2: Lack of communication will likely lead to conflicts in design as we are not discussing it with one another
- 3.3: If you were struggling and did not tell your team, it is harmful to your team's progress, and takes up more time than if you were to ask your team

## Nov, 2, 2021

### Attendees
- tliu1
- wigandt
- h1an1
- amalik2

### Meeting Docket:

- 1: Review progress
- 2: Why hasn't progress been made?
- 3: State of the group
- 4: Work before Friday

### Minutes:

- jtvuong dropped the class, down to 4 group members
- tliu1 work on integrating the different branches
- wigandt working on the tests (both unit and intent)
- h1an1 create UML diagrams
- amalik2 working on updating and completing documentation. Checking on UML diagrams and updating them as necessary

## Nov. 9, 2021

### Attendees
- tliu1
- wigandt
- h1an1
- amalik2

### Minutes:

- Documentation was lacking, what were the reasons:
  - hlan1: Responding to comments
  - amalik2: Was assigned UML, but much was already done
- Model tests missing:
  - wigandt: Complexity in direction and tools
- For next week:
  - wigandt: Layout and implementation for Social features
  - hlan1, amalik2: Improve UML
  - tliu1: Model unit testing

## Nov. 16, 2021

### Attendees
- tliu1
- wigandt
- h1an1
- amalik2

### Minutes:

- Work division:
  - wigandt: UI for Social features
  - hlan1: maps and location features for habit events
  - amalik2: photo fragment for habit events
  - tliu1: reset button, bug fixing, social repository

## Nov 23, 2021

### Attendees
- tliu1
- wigandt
- amalik2

### TA Minutes
- Need to focus on the process
- Rearrange elements
- Updates on work by members
- Focus on completing requirements and wiki elements, not polish the code until we are done
- Afterwards could use changes to UI.

### Team Minutes:
- Stick to current design for now, a week left
- Finish up required code features
- UML, Documentation, and the process is just as important as the code
- Tests Tests Tests

- Work Division:

- wigandt
  - Finishing viewmodel and fragment editing for socialfragment and mydayfragment
  - Work on intent tests
  - Write script for Demo
  - Update CRC cards
- tliu1
  - Take over photo and geolocation features
  - If possible, work on Java Docs
  - Update mockup and storyboard
- amalik2
  - Revising UML and combining diagrams
  - Work on presentation for demo
  