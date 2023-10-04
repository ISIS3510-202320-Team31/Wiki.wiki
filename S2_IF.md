# List of the implemented features in the app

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
### 6.1 User registration
<p align="center">
  <img width="15%" src="">
</p>

### 6.2 User profile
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


