# List of Features

- [List of Features](S3+Features)

# Business Questions 

- [BQs Sprint 3](S3+BQs)

# Eventual Connectivity Scenarios

- [Eventual Connectivity Scenarios](S3+ECns)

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



