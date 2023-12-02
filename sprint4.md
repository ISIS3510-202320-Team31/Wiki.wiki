# 1. Propose and justify the Value proposition
### Value proposition:
-Hive is the ultimate mobile app for the Uniandes community, seamlessly connecting students through engaging events and community initiatives.

### Justification:
Hive is a hand-crafted app for the Uniandes community, which has all the features expected on a events app, and even more interesting features. For example, the user can create a event specifying the date, the duration, the location, and more. For the perspective of a user, the app provides a lot off functionalities, like showing the number of people joined in an event, the users that has created more events, statistics like how many time has I used the app, and other features.


# 2. Design, implement and justify micro-optimizations strategies

### Flutter video Pre-optimization:

### Flutter video Post-optimization:

### Kotlin video Pre-optimization:

### Kotlin video Post-optimization:

# 3. Implement 6 new features (videos)

### Flutter:

### Kotlin:

# 4. Implement 6 new views (photos)

### Flutter:

### Kotlin:

# 5. Implement 6 new business questions

### Flutter:

### Kotlin:

# 6. List all the functionalities and design details implemented for Sprint 4.



### a. List all the features that you will deliver in this sprint (include from sprint 2, 3, 4)

#### Sprint 2:
## 1. Sensor feature
### QR Lector for event's detail
<p align="center">
  <img width="15%" src="https://github.com/ISIS3510-202320-Team31/Wiki/assets/74617788/5683f28b-4aab-438c-827c-e4f367702e11">
  <img width="15%" src="https://github.com/ISIS3510-202320-Team31/Wiki/assets/74617788/1aadbf45-c51c-4fac-866d-6a8d0a95d3aa">
  <img width="15%" src="https://w0.peakpx.com/wallpaper/20/604/HD-wallpaper-black-screen-solid-dark-plain-all-phone-pure-noir-colors.jpg">
  <img width="15%" src="https://github.com/ISIS3510-202320-Team31/Wiki/assets/69558777/241da6fa-56e9-4e7f-b8d5-091610d4b113">
  <img width="15%" src="https://github.com/ISIS3510-202320-Team31/Wiki/assets/69558777/75cdea56-76e8-442d-a539-45e28365e0d7">
</p>

The purpose of this feature is to give users the possibility to share an event quickly. For this we use QR codes that automatically open the view of a specific event. This can be done by means of the device's camera.

This functionality can be seen in the QR icon to the left of the logo and in the main part of the application (To read QR codes). In order to share an event, a code is generated when accessing the event details. This allows to link the QR with the event.

## 2. Type 2 question - feature
### 2.1 User history
<p align="center">
   <img width="15%" src="https://github.com/ISIS3510-202320-Team31/Wiki/assets/74617788/618dc1fb-4ded-4e17-8472-56025cc2f4d6">
   <img width="15%" src="https://github.com/ISIS3510-202320-Team31/Wiki/assets/74617788/ddd92096-46b9-489f-b653-159c6853cb8e">
  <img width="15%" src="https://w0.peakpx.com/wallpaper/20/604/HD-wallpaper-black-screen-solid-dark-plain-all-phone-pure-noir-colors.jpg">
  <img width="15%" src="https://github.com/ISIS3510-202320-Team31/Wiki/assets/69558777/48dea0ca-2b41-45db-918b-e4b632c1d62f">
  <img width="15%" src="https://github.com/ISIS3510-202320-Team31/Wiki/assets/69558777/bc0ac43d-9b30-4fe3-99f9-0ca56e3b6052">
</p>


The type 2 question that we answer with this feature is: _**What are the last events I attended in the last month?**_

To answer this question we show all past events that the user joined sorted by date from the most recent to the oldest. In addition, we show the event detail to see the event information. However, the functionality of the "join" or "leave" button is removed since these are events that have already happened.

### 2.2 Number of participants of an event
<p align="center">
   <img width="15%" src="https://github.com/ISIS3510-202320-Team31/Wiki/assets/74617788/dc066761-c505-4f32-a0b7-3b08f6252574">
  <img width="15%" src="https://w0.peakpx.com/wallpaper/20/604/HD-wallpaper-black-screen-solid-dark-plain-all-phone-pure-noir-colors.jpg">
  <img width="15%" src="https://github.com/ISIS3510-202320-Team31/Wiki/assets/69558777/96315896-6943-4b12-b737-093729cb657a">
</p>

## 3. Context Aware - feature
### Notification when the user is close to the University
<p align="center">
  <img width="40%" src="https://github.com/ISIS3510-202320-Team31/Wiki/assets/78125453/d1309571-d456-4c21-882b-a0bf69eb580e">
  <img width="15%" src="https://github.com/ISIS3510-202320-Team31/Wiki/assets/69558777/67854196-a40e-46fc-83e3-1fc89b80533e">
</p>
For this feature Hive app sends notifications when the user's device, with their explicit consent, enters a predefined geographical area around Uniandes, utilizing location services and geofencing technology. This feature tracks the user's proximity to Uniandes and triggers notifications accordingly, requiring responsible data handling, privacy protection, and battery optimization to ensure an accurate, user-friendly, and ethically sound experience. It is context aware due to the fact that takes into account the surroundings and the user's location

## 4. Smart feature
The smart feature is represented in the feed of the application, the displayed Events in the feed are based on the user most inscribed events tags. It's developed based on the "most liked" tags of the user and returned by an endpoint of the backend, it corresponds to the "Home" page of the app.

<p align="center">
  <img width="15%" src="">
</p>

## 5. User authentication - feature
### Login
<p align="center">
  <img width="15%" src="https://github.com/ISIS3510-202320-Team31/Wiki/assets/74617788/2ee9aedf-8ac7-4cca-88ae-325cdaac8812">
  <img width="15%" src="https://github.com/ISIS3510-202320-Team31/Wiki/assets/74617788/e9ae5c1f-70e1-4613-8b7b-16ebe5c2200a">
  <img width="15%" src="https://github.com/ISIS3510-202320-Team31/Wiki/assets/74617788/0c8c6fe9-7f71-479e-8927-ef8e152e781c">
</p>

In this feature we do a simple implementation of a login with a username and password to know which user is entering the application. Here we do checks for both empty and non-existent user or incorrect information as you can see in the images. On the other hand, it allows an unregistered user to go to the account creation section.

Note that no information related to the application will be shown to a user who is not logged in.

## 6. External services - features

### 6.1 User profile
<p align="center">
  <img width="15%" src="https://github.com/ISIS3510-202320-Team31/Wiki/assets/74617788/7458ef3e-9b1f-4195-b16f-b93d8ae103fb">
</p>

In the profile view we make requests to the backend of the application to access the user's information and display it. We obtain the user detail and show information related to the account with which the session started (name and email). On the other hand, we show the user's participation by means of the number of total events in which the user has participated.

### 6.2 User activities
<p align="center">
  <img width="15%" src="https://github.com/ISIS3510-202320-Team31/Wiki/assets/74617788/5ae01255-440f-4689-8362-0dda0592ba05">
</p>

In the activity view, closely related to the user's history, it allows to see the active events to which the user has subscribed sorted by date from the most recent event to the most distant event.

In this feature we use 2 services from the application backend. Get active events of a user sorted by date and get the detail of an event. 

With this we can give the user an easy way to access the registered events to see their information, share it or simply decide not to participate in the previously registered event.

#### Sprint 3:

#### Sprint 4:


### b. Specify what are your BQs for this sprint (You should differentiate which BQs correspond to each sprint)

##### Type 1

1. How many times in a month do users encounter crashes or technical glitches while using the application?
>This is a type 1 question because it gathers information related to the app's performance and reliability in a day to day use by users, it gives telemetry regarding the correct operation of the app

2. What is the average loading time of our app based on a monthly average?
>This question is directly related to monitoring the application's resources and its performance, which is one of the key aspects of application telemetry. Furthermore, the answer to this question would assist the development team in identifying potential performance and stability issues in the application.

##### Type 2

4. What are the last events I attended in the last month?
> This question is intended to provide the user with a list of the events they attended in the last month. This information is directly useful to the user as it allows them to recall the events they recently attended easily. It can help the user keep track of their activities and plan their future schedule based on their past experiences.

6. What are the events I would like the most on this app based on my interactions?
> This question improves the user experience because it allows him to seek relevant events that serve his interests. 

7. How much attendance does a specific event have?
> This question aims to provide the user with relevant information about how many persons will attend an event that the user is interested in. This can help the user decide if assisting an event can be fulfilling or not.


#### Sprint 3:
##### Type 2

### 1. Am I already registered for a specific event?
This is a type 2 question because this question is made by the user for the user. This could help the user know if he is already part of an event, this is valuable information because if the user is already registered he may want to cancel his registration, invite his friends, and more options. This is relevant for users because they may forget if they registered or not in some event while searching for nice events to participate in.

### 2. How many events have I attended?
This is a type 2 question because this question answers a user question. This answer adds value to the user by helping them keep track of how many events they have attended, sharing this information with their friends, and having this record as relevant information for their user profile. We address this type 2 question by showing the user the events they have joined and have ended, as well as the events that will take place in the future.

### 3. What are the events that I have created?
This is a type 2 question because it answers a user request. This BQ adds a valuable feature for the users, as they are now able to see in a certain place in the app, which are their own events, so they can see the activity they have had, even though the number of events that are in the feed, which could be a lot; also, the user is able to visualize how many attendants do their events have.

##### Type 4

### 4. Which are the most visited events?
This is a type 4 question as it intends to general purposes information, like the trending events and the most requested assets from users. This question can help the business to understand what the focus of users' attention is currently, and this information could be sold by the business to third-party companies to make a profit from it or create new events of that nature.

#### Sprint 4:
- TO-DO
- TO-DO
- TO-DO


### c. Specify what is your eventual connectivity strategy(ies).

### d. Specify what is your local storage strategy(ies).

### e. Specify what is your multi-threading strategy(ies).

### f. Specify what is your caching strategy(ies).


