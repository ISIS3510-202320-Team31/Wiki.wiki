# List of Features

!! Falta por hacer
- [List of Features](S3+Features)

# Business Questions 

- [BQs Sprint 3](S3+BQs)

# Eventual Connectivity Scenarios

- [Eventual Connectivity Scenarios](S3+ECns)

# Eventual Connectivity Diagram [ya están (L-V)]

!! Falta por hacer

# Local Storage Strategies

- [Local Storage Strategies](S3+Local+Storage)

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



