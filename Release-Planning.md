# Release 1 – Release Planning

## Sprint 1 Summary

This sprint focused on GitHub repository setup. We assigned organization permissions to members of this project, created yml scripts for GitHub workflows, organized our GitHub Wiki according to the SOEN390-documentation-template, created our project Backlog in GitHub Projects (user stories were made for all project requirements as well as their sub-tasks and acceptance criteria), defined potential users of our app and typical tasks they would perform on our app, generated UI mockups for US-1 that will be implemented in Sprint 2, and began the architectural design of our app in addition to exploring external APIs and frameworks such as Google Maps API, Concordia Open Data API, MappedIn, ArcGIS, Flutter libraries, Firebase. 

During this sprint, we encountered challenges related to deciding how to implement feature #3 - Directions to my next class. It required thorough discussions as a group as well as with our TA which approach was best for mobile application. As a result of our discussions, we concluded to implement feature #3 (to be continued).

No user stories were completed during Sprint 1 , as this Sprint focused on planning the trajectory of our project and creating user stories. During Sprint 2, we intend to complete EPIC-1: Access Personalized Dashboard and EPIC-2: Explore the Campus Map after agreement with the product owner. 

### Sprint 1 User Stories

| Story ID | Actual USP | Planned USP | Status |
|--------|---------|-------------|--------|
| US-1.1 |  |  | PUSHED TO SPRINT 2 |
| US-1.2 |  |  | PUSHED TO SPRINT 2 |
| US-1.3 |  |  | PUSHED TO SPRINT 2 |
| US-1.3 |  |  | PUSHED TO SPRINT 2 |
| US-2.1 |  |  | PUSHED TO SPRINT 2 |
| US-2.2 |  |  | PUSHED TO SPRINT 2 |
| US-2.3 |  |  | PUSHED TO SPRINT 2 |
| US-2.4 |  |  | PUSHED TO SPRINT 2 | 
| US-3.1 |  |  | PUSHED TO SPRINT 3 | 
| US-3.2 |  |  | PUSHED TO SPRINT 3 | 
| US-3.3 |  |  | PUSHED TO SPRINT 3 | 
| US-3.4 |  |  | PUSHED TO SPRINT 3 | 
| US-3.5 |  |  | PUSHED TO SPRINT 3 | 
| US-3.6 |  |  | PUSHED TO SPRINT 3 | 
| US-4.1 |  |  | PUSHED TO SPRINT 4 | 
| US-4.2 |  |  | PUSHED TO SPRINT 4 | 
| US-4.3 |  |  | PUSHED TO SPRINT 4 | 
| US-4.4 |  |  | PUSHED TO SPRINT 4 | 
| US-5.1 |  |  | PUSHED TO SPRINT 5 | 
| US-5.2 |  |  | PUSHED TO SPRINT 5 | 
| US-5.3 |  |  | PUSHED TO SPRINT 5 | 
| US-5.4 |  |  | PUSHED TO SPRINT 5 | 
| US-5.5 |  |  | PUSHED TO SPRINT 5 | 
| US-5.6 |  |  | PUSHED TO SPRINT 5 | 
| US-6.1 |  |  | PUSHED TO SPRINT 6 | 
| US-6.2 |  |  | PUSHED TO SPRINT 6 | 
| **Total** | | **17** | **9 Completed** |

### Sprint Velocity

**Project velocity after Sprint 1:**  
0 USPs completed out of 37 planned  
- 3 USPs pushed to next sprint  
- 5 USPs removed after product owner approval

### Burndown Chart

[Sprint 1 Burndown Chart]

### Sprint 1 Retrospective

[Sprint 1 Retrospective]

**Keep doing:** Daily scrum.
**Start doing:** Standing up during scrum.
**Stop doing:** Playing League of Legends during group work sessions.
**Do more of:** Updating JIRA tasks.
**Do less of:** Micromanaging by PM.
---

## Sprint 2 Summary

This sprint focus on delivering EPIC-1: Access personnalised dashboard and EPIC-2: Explore Campus Map. 

EPIC-1 was about allowing a user to create an account with our app that's stored on a cloud database called Firebase or continue as a guest. Account creation is not part of the requirements, however our team decided accounts would allow a more personalized user experience by being able to save preferences, settings and upload custom schedules. Our account creation and login simply requires an email and a password, and our login page also offers the option to reset an account's password (the backend for this was not implemented in Release #1). To finalize our first iteration of EPIC-1, UI tests were written to ensure that UI components such as buttons and text appear correctly on the home page and login/sign up pages. 

EPIC-2 was about allowing a user to explore the SGW and Loyola Campus on an interactive outdoor map. The frontend team implemented the mockups for outdoor navigation, which included a navigation bar, highlighting on Google Maps which building the user is currently situated in, and a toggle button to switch between campus views. The backend team was responsible for integrating the Google Maps API with our flutter app, rendering the indoor floor plans with the provided SVG files, and live location tracking. 

During this sprint, we encountered challenges with the division of tasks due to User Stories that contained duplicate information which resulted in a few team members working on variations of the same User Story. As a result, this encouraged our team to thoroughly review the User Stories for EPIC-3 that will be implemented in Sprint 3. 


### Sprint 2 User Stories

| Story ID | Actual USP | Planned USP | Status |
|--------|---------|-------------|--------|
| US-1.1 |  | 8 | DONE |
| US-1.2 |  | 3 | PUSHED TO SPRINT 2 |
| US-1.5 |  | 5 | REMOVED |
| US-1.3 |  | 1 | DONE |
| **Total** | | **17** | **9 Completed** |

### Sprint Velocity

**Project velocity after Sprint 1:**  
9 USPs completed out of 17 planned  
- 3 USPs pushed to next sprint  
- 5 USPs removed after product owner approval

### Burndown Chart

[Sprint 2 Burndown Chart]

### Sprint 2 Retrospective

[Sprint 2 Retrospective]