# List of Features [T]



# BQs [L]



# Eventual Connectivity Scenarios

| Item | Scenario Description | 
|---|---|
| Title/ID |  New User Registration in a Customer Management System. |
| Event Description | When a new user registers in the customer management system, a registration request is sent to the server. This request includes information such as name, email address, and password. | 
| System Response | The system verifies the information provided by the user, and if it is valid, it creates a user entry in the relational database. Then, it sends a registration confirmation to the user. |
| Possible Anti-patterns | Possible anti-patterns could include duplicate registration of the same user due to concurrency in user creation, which could lead to database integrity issues. Another possible anti-pattern would be inadequate validation of user information, which could allow registrations with incorrect or malicious data. | 
| Storage and Retrieval Strategy | The storage strategy would involve using a relational database that allows for transaction and concurrency control to ensure data integrity. Retrieval could be based on the use of transactions and record locking to prevent conflicts and maintain consistency. | 
| Storage Type | In this scenario, a relational database such as MySQL, PostgreSQL, or Microsoft SQL Server would be used, providing ACID (Atomicity, Consistency, Isolation, and Durability) to ensure data integrity and safe recovery in case of failures. | 

| Item | Scenario Description | 
|---|---|
| Title/ID | Creating a New Event |
| Event Description | A user creates a new event in the application. | 
| System Response |  The system confirms the creation of the event and displays a success message to the user. |
| Possible Anti-patterns | The network connection is unstable, and the event creation request is not sent immediately. | 
| Storage and Retrieval Strategy | The system stores the event creation request locally on the user's device and sends it to the server when the connection is restored. | 
| Storage Type | Local storage on the user's device. | 

| Item | Scenario Description | 
|---|---|
| Title/ID | articipation in an Event |
| Event Description | A user wishes to join an existing event by clicking on a "Participate" button. | 
| System Response | The system processes the participation request and updates the list of participants in the event. |
| Possible Anti-patterns | The confirmation response for participation doesn't arrive immediately due to network issues. | 
| Storage and Retrieval Strategy | The participation request is locally stored on the user's device and is forwarded to the server when the connection is restored. | 
| Storage Type | Local storage on the user's device. | 

| Item | Scenario Description | 
|---|---|
| Title/ID |  User wants to check for events when there is no Wifi connection |
| Event Description | The user has previusly being logged in the app, but his wifi connection goes off. Because the user is boring, it decides to check for an event to do while the wifi goes back. | 
| System Response | The system shows the last events that were available when the wifi was turn on. |
| Possible Anti-patterns | The user do not sees any message that the events displayed are outdated, so the information the user is seeing can have changed and the user will not be noticed. Another Anti-pattern is that there were not events previusly loaded in the app local storage, so the user sees a view with any event, which makes him think that the app has a bug or is not working. | 
| Storage and Retrieval Strategy | The strategy would be to save the events in local storage, in order to keep track of the events that were available when there was connection wifi. In case the wifi comes back, the events must be reloaded form the current events, and the local storage must be updated with the actual events. | 
| Storage Type | In this scenario, the best way is using the own app memory to save the data from this events. | 

# Eventual Connectivity Diagram [ya están (L-V)]



# Local Storage Strategies [ya están (L-V)]



# Multi-Threading Strategies [C]

... mirar cómo es mejor

# Caching Strategies [N]

... mirar cómo es mejor

# Functionality in the app [T-D]



