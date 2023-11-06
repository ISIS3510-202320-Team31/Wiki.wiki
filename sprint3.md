# List of Features [T]



# Business Questions 
- Type 1(Added to complement the BusinessQuestions from sprint 1): What is the loading time for each feature to retrieve its data?
This is a business question type 1, because this server the telemetry of the app, checking how much time each feature lasts helps the business understand which features are lasting longer in updating. This data will help to improve performance in the future.
- Type 2: Am I already registered for a specific event?
This is a type 2 question because this question is made by the user for the user. This could help the user know if he is already part of an event, this is valuable information because if the user is already registered he may want to cancel his registration, invite his friends and more options. This is relevant for users because they may forget if they registered or not in some event while searching for nice events to participate.
- Type 2: How many events have I attended?
This is a type 2 question because this question answers a user question. This answer adds value to the user in keeping track of how many events the user has been to, for sharing this information with his friends and having this record as relevant information for the user profile.
- Type 3: How many clicks do the events from the feed receive on an average day?
This is a type 3 question because it checks the different feature usage, in this case, the events from the feed. This information is valuable for the development team, so they can upgrade or change the smart feature that provides the information for the feed. It also shows if people are getting into events via friends sharing from QR or via scrolling down in the feed because these are the only 2 ways the app allows users to sign up for an event.

[//]: <> (Cambiar la 1 y la 4 por las siguientes:)
[//]: <> (- BQ4: ¿Cuáles son los eventos más visitados?)
[//]: <> (- BQ2: ¿Cuáles son los eventos que yo he creado?)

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


| Item | Scenario Description | 
|---|---|
| Title/ID |  User wants to create an event, but there is not Wifi connection |
| Event Description | The user decided to create an event, but in the middle of filling the form the wifi goes off. The user decided to continue and click the button "create event" until the event is created, because at any time the Wifi can go back | 
| System Response | The system must show that there is not Wifi when it goes off, and when the user clicks to create the event, the app must reply that there is not wifi and when the wifi come back, the event can be created. The information the user has already typed must be saved in the form untill wifi comes back, in order to let the user whene the wifi connection is back if it really wants to create the event with all the information previusly loaded in the form.  |
| Possible Anti-patterns | The user click the button of submit the event and nothing happens. The user thinks this is a bug and start clicking the button many times because is confused of why the event is not created. Another anti-pattern is that the user change the view, and when he comes back all the information the user has previusly typed is gone. | 
| Storage and Retrieval Strategy | The strategy would be to save the events in cache, in order to keep track of what the user has typed, so when the wifi comes this information can still be used by the user to create an event | 
| Storage Type | In this scenario, the best way is using cache instead of local storage. This is a good idea because local storage is only for data that must reamin in the app always, while creating and event is more like temporary data, because this data can be changed by any time by the user, and when the event is created, this data will go to the server instead of being obly in the device. | 


| Item | Scenario Description | 
|---|---|
| Title/ID |  The user wants to see his profile to see how much time it has used the app, or how many events it has joined, but there is not Wifi |
| Event Description | The user want to share with his friends the time it has spent in Hive app looking for groups, and telling them in how many events he has registered. What happens is that the user has no Wifi connection, but he still wants to check his info to share it with his friends. | 
| System Response | The system is aware that there is not Wifi, so the system show from local storage the last information it has about the users time spend in the app, and how many events the user has joined. |
| Possible Anti-patterns | The user click the Profile view and nothing is shown. The user wants to see at least its name in order to log off, but nothing is shown so the user think the app has crashed and his credentials to log in, with the events the user has joined are lost forever  | 
| Storage and Retrieval Strategy | The strategy would be to save the data showed in the Profile view in local storage, in order to access at any time to this data and showing this always to the user. | 
| Storage Type | In this scenario, the best way is using local storage in order to hace important data that do not change regularly, like the user name or the email associated to the user. Also, having in local storage the time the user has spend on the app can be really good in order to have easily this information available at any time. | 

# Eventual Connectivity Diagram [ya están (L-V)]



# Local Storage Strategies [ya están (L-V)]
## Storage then network
![Storage then network](https://github.com/ISIS3510-202320-Team31/Wiki/assets/62764177/b61fe01d-3f52-4c43-b516-5b9698ff6b72)
In the sequence of operations that occur when accessing the feed and calendar view in the application, a data storage and transfer process from the server to the user's device is followed.

Firstly, upon opening the application, the initial feed is loaded. This feed is stored locally in the SharedPreferences on the user's device, ensuring that the user can access the information even in the absence of an online connection. However, this local version may not necessarily reflect the most up-to-date information available on the server.
Subsequently, the application checks for new data available on the server. If new data is detected, the application updates the local storage with this refreshed information. Simultaneously, the application renders and displays the new elements obtained from the server to keep the user informed about the most recent changes.

This same approach for handling the feed is applied to the calendar view, which displays events to which the user is subscribed, including both past and future events. The application ensures that events the user has attended and those they plan to attend in the future are stored in the local storage (SharedPreferences). Every time the user accesses the application and requests an update, the application performs a round-trip operation with the server to fetch and reflect any changes in the events. While this process is underway, the application presents information to the user to keep them engaged and provide a seamless experience, even during the data synchronization.

## Cache, falling back to network

![Classes Hive - Página 2](https://github.com/ISIS3510-202320-Team31/Wiki/assets/74617788/cedadd47-6fcb-4eb4-b983-9aae284fa1e4)


When the user accesses the profile view in the application, a data storage and transfer process occurs between the server and the user's device.

Initially, upon opening the profile, the application loads the user's information from the local cache stored in the device's SharedPreferences. This ensures that the user can access their profile details, such as name, email, and participation number, even when an internet connection is unavailable. However, the locally stored information may not reflect the most recent updates made on the server.

Subsequently, the application checks for any new updates or changes to the user's profile on the server. If there are any updates, the application refreshes the locally stored information to reflect the latest data. At the same time, it displays the updated profile details to the user, ensuring they are aware of the most recent changes.

This approach allows the user to access their profile information seamlessly, even when offline, while also ensuring that the displayed data is updated according to any recent modifications made on the server. For this reason, we employ the mentioned strategy, as the profile information is not expected to change frequently over time.

# Multi-Threading Strategies

<p align="center">
  <img width="40%" src="https://github.com/ISIS3510-202320-Team31/Wiki/assets/74617788/4f0dece6-604c-43b2-a957-ded74780e0a3">
  <img width="40%" src="https://github.com/ISIS3510-202320-Team31/Wiki/assets/74617788/8982dd67-f91f-4dea-8904-85407f32ff1f">
</p>

| Strategy | Description |
|---|---|
| Coroutines/launch  | Coroutines are a key concept in Kotlin that enable asynchronous concurrency. They provide a simple and efficient way to write asynchronous code that is easy to read and maintain. Coroutines allow code to be executed asynchronously without blocking the main thread. In the first example, CoroutineScope.launch is used to perform background tasks on the I/O thread. Dispatchers.IO is utilized for working with I/O or performing network operations, and Dispatchers.Main is used to make UI changes after the background operation is completed. The launch method is used to start a new coroutine without blocking the current execution. Within the context of a coroutine, it can be used to perform background tasks without blocking the main thread. In the first example, launch is used to check for internet connection in the background. |
| Suspend Functions | Suspended functions are a core component of coroutines in Kotlin. They allow the execution of long-running or blocking tasks asynchronously without blocking threads. They are used in conjunction with coroutines to perform network or I/O operations asynchronously. In the second example, suspended functions are used to perform insert and delete operations in the database, as well as to make network calls via Retrofit. |

# Caching Strategies [N]

... mirar cómo es mejor

# Functionality in the app [T-D]



