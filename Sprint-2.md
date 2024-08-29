# Plan
During this sprint our goal is to improve the overall functionality of the customer web page, create the responsive web page for the manager and implement the card payment API. In Sprint 3 we will focus on non-functional requirements.

**Backlog**

Continue implementing functionality to the folowing tasks from Sprint 1:

1. Support user accounts and user login.
2. Display pricing list for facilities, sessions and activities.
3. Implement a feature to allow the customer to sign up for a membership, and the ability to cancel it.
4. Implement a visual calendar for the booking system.
5. Adapt the feature from ID6: make the calendar interactive to be able to book sessions by selecting them on the calendar.
6. Implement the management interface to allow the manager to amend prices, add and amend details of the facilities and activities, add additional staff members and change the discount amount.
7. Implement a feature to allow the manager to be able to visualise usage and sales, per facility and per activity in graphs for a week duration.

New tasks:

8. Develop and implement a feature to allow a customer to book sessions up to two weeks in advance, it should allow for single session booking (at a specific date and time) or multiple sessions (15% discount for booking 3+ sessions in a 7 day period). It should also allow them to cancel their booking if it has not yet occurred.
9. Implement a feature to accept and process card payments for bookings, including saving booking that they can view at any time.
10. Following ID5, implement a feature to allow a faster checkout process by keeping a reference/saving the card (this can be simulated using API/third party in test-mode-do not use real card details).
11. Provide the customer with upcoming sessions and activities availability. Also provide the customer with their booked activities/sessions.
12. Implement testing

# Minimum Viable Product(MVP)
**Outcomes:**

* Designed manager and employee base code.
* Created manager web pages (Home, Navigation bar, Signup/Login, Cookies, Personal Details, Edit Profile, Change Password)
* Created Employee web pages (Home, Navigation bar, Signup/Login, Cookies)
* Created Database (musers - manager users)
* Worked on the booking system and decided on prototype for working booking system.
For our Sprint 2 plan we intended to work through tasks: 3, 8, 9, 10, 12 from the given backlog, or as I have given details in the Sprint 1 plan above, tasks 10-14. For the given backlog tasks: 3, 8, 10, 12, have been completed partially (database and html implementation), but functionality is still faulty so we moved everything to Sprint 3 in order to make improvements before moving to another task.

**Addressing the plan for Sprint 3 and what we have achieved so far:**

1. We have made a functional webpage for manager. We have implemented most html pages, but functionality in the web page still lacks and has to be resolved in Sprint 3.
2. We have made a functional webpage for employee. We have implemented most html pages, but functionality in the web page still lacks and has to be resolved in Sprint 3.
3. We have implemented all customer database: forms, models, database and linked it.
4. We do support a complete user, employee and manager signup as well as login.
5. For the membership we have a database and html, linking it to the html is still an issue.
6. Implementation of the calendar has been started and is in progress.
7. We have debugged the code and focused on finishing all the lighter tasks related to all the interfaces.
8. We will be creating unit tests for each function of the webpage to make sure it is working to the best of its abilities.

**Reflection on Peer reviews:**

1. Give descriptive names and information to each commit.
2. Password used to login to user, employee user and manager accounts will have requirements (8+ characters)
3. Testing required for the website - will be focused on in sprint 4.

**Overall Reflections and improvements for Sprint 3:**

1. We focused on functionality and implementation of manager and employee webpages creating separate tables in the database for storing account ID's.
2. Our meetings are long, but we also work on coding and design during these meetings. It is a very productive environment to ask for help and brainstorm code debugging ideas.
3. We discussed more on the booking system and have decided on the functionalities and process. These will be worked upon in sprint 3.