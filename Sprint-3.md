# Plan
During this sprint our goal is to improve the overall functionality of the customer web page, add all functionalities of web page for the manager and implement the card payment API. We will also work on the overall non-functional requirements. 

**Backlog**

Continue implementing functionality to the following tasks from Sprint 2:

* Implement a feature to allow the customer to sign up for a membership, and the ability to cancel it.
* Implement a visual calendar for the booking system.
* Adapt the feature from ID6: make the calendar interactive to be able to book sessions by selecting them on the calendar.
* Implement the management interface to allow the manager to amend prices, add and amend details of the facilities and activities, add additional staff members and change the discount amount.
* Implement a feature to allow the manager to be able to visualise usage and sales, per facility and per activity in graphs for a week duration.

New tasks:

* Develop and implement a feature to allow a customer to book sessions up to two weeks in advance, it should allow for single session booking (at a specific date and time) or multiple sessions (15% discount for booking 3+ sessions in a 7 day period). It should also allow them to cancel their booking if it has not yet occurred.
* Implement a feature to accept and process card payments for bookings, including saving booking that they can view at any time.
* Following ID5, implement a feature to allow a faster checkout process by keeping a reference/saving the card (this can be simulated using API/third party in test-mode-do not use real card details).
* Provide the customer with upcoming sessions and activities availability. Also provide the customer with their booked activities/sessions.
* Implement testing

# Minimum Viable Product(MVP)
**Outcomes:**

* Finished implementing all functionalities of manager web page.
* Finished implementing most of the functionalities of employee web page.
* Created working booking system linked to the the database. User can book any facility linked to activity and events from database which is saved in database table "bookings". The users bookings will be displayed in their profile (backend was done in sprint 3 and front end will be done in sprint 4).

**Addressing the plan for Sprint 4 and what we have achieved so far:**

1. All functionalities for manager webpage have been completed and implemented in Sprint 3. We will focus on making minor changes and user interactive webpage in Sprint 4.
2. Most functionalities for employee webpage have been completed and implemented in Sprint 3. We will focus on making minor changes and user interactive webpage in Sprint 4.
3. We have implemented entire database and will not need to make any particular changes in sprint 4 unless error occurs.
4. We support a complete user, employee and manager signup as well as login where the manager will assign the employee and the employee can use the details to login employee webpage and later change their password.
5. We have used google API for implementing payment. Once the membership is bought it is displayed in the users profile. In sprint 4 we will need to test this to make sure it works for the booking system.
6. In sprint 4 we will display the interactive calendar as we have already done the back-end and only need to finish the front-end.
7. We will be debugging the code and focusing on finishing all the lighter tasks related to all the interfaces in Sprint 4.
8. We will be creating unit tests for each function of the webpage to make sure it is working to the best of its abilities in Sprint 4.

**Reflection on TA's meeting (11:00am-11:30am)(31.03.2023):**

* Need to make the webpage more user interactive.
* Will need to focus on front-end of the code to display all functionalities as back-end has been completed.
* Testing required for the website.

**Overall Reflections and improvements for Sprint 4:**

* We focused on all functionalities for manager and employee webpages and finished implementing and revising all functionalities of user webpage in sprint 3.
* Our meetings are long, but we also work on coding and design during these meetings. It is a very productive environment to ask for help and brainstorm code debugging ideas.
* We discussed more on the testing. These will be worked upon in sprint 4.