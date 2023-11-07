# Multi-Threading Strategies

## Kotlin

<p align="center">
  <img width="55%" src="https://github.com/ISIS3510-202320-Team31/Wiki/assets/74617788/4f0dece6-604c-43b2-a957-ded74780e0a3">
  <img width="44%" src="https://github.com/ISIS3510-202320-Team31/Wiki/assets/74617788/8982dd67-f91f-4dea-8904-85407f32ff1f">

</p>

| Strategy | Description |
|---|---|
| Coroutines/launch  | Coroutines are a key concept in Kotlin that enable asynchronous concurrency. They provide a simple and efficient way to write asynchronous code that is easy to read and maintain. Coroutines allow code to be executed asynchronously without blocking the main thread. In the first example, CoroutineScope.launch is used to perform background tasks on the I/O thread. Dispatchers.IO is utilized for working with I/O or performing network operations, and Dispatchers.Main is used to make UI changes after the background operation is completed. The launch method is used to start a new coroutine without blocking the current execution. Within the context of a coroutine, it can be used to perform background tasks without blocking the main thread. In the first example, launch is used to check for internet connection in the background. |
| Suspend Functions | Suspended functions are a core component of coroutines in Kotlin. They allow the execution of long-running or blocking tasks asynchronously without blocking threads. They are used in conjunction with coroutines to perform network or I/O operations asynchronously. In the second example, suspended functions are used to perform insert and delete operations in the database, as well as to make network calls via Retrofit. |



## Flutter

<p align="center">
  <img width="80%" src="https://github.com/ISIS3510-202320-Team31/Wiki/assets/66848068/cbcbf31b-9cb3-40e3-bd78-ebba9ef089bd">
  <img width="55%" src="https://github.com/ISIS3510-202320-Team31/Wiki/assets/66848068/48172cda-8ea3-4148-98a9-d8732ecaf67e">
  <img width="40%" src="https://github.com/ISIS3510-202320-Team31/Wiki/assets/66848068/1db83c03-9003-46e8-8ac5-2193419a614b">
</p>

| Strategy | Description |
|---|---|
| Async-await  | Async-await functions are a crucial part of modern programming languages because it enables asynchronous concurrency. This in really useful to us, developers, to write code that can efficiently manage time-consuming and non-blocking operations. In the context of Flutter, these functions are used to handle tasks such as network requests, repetitive task on background, complex calculations and other operations that may take time to complete. In order to make Hive application always responsive and not blocking, we use a lot of Async-await operations to manage time-consuming task, such as save the data to local storage, get the data from local storage, do login and signUp request, and event manage the Context aware system, which is based on check each X times where is the user actual location. |
| Future | Future is really usefull in Flutter because it handles asynchronous operations that takes time to complete without blocking the main thread. On our implementation, we decided to use Future to declarate lists of events, which retrive the information of the events from local storage to Show in the different views the events when the user do not has connectivity. This implementation is done 3 times, in the feed view for knowing all the available events, and in the Calendar view, which has a Future lsit to load from local storage the events that will occur in the future, and the events that will ocurr in the past.  |
