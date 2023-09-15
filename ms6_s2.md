# Value proposal
Hive is your go-to platform for Uniandes students, offering a one-of-a-kind space for all sorts of important events, whether they're academic gatherings, student initiatives, or even events organized by fellow students. Designed exclusively for the Uniandes Community, Hive provides a distinctive experience for both students and event organizers. It comes packed with user-friendly features that make event creation and participation a breeze, ensuring an engaging and unparalleled experience for all involved, without ads or any other kind of intrusive distractions, and a really intuitive platform. It differs from other alternatives as WhatsApp thanks to its centralized event system that works with all the Uniandes events. It also provides analytics from the event participation that can feed information to the event creators so they can improve their events and target a more specific audience.

TODO: Luccas (expandir)

## Existing Solutions

TODO: Laura

# UI/UX desing

## Color palette
<img src="https://github.com/ISIS3510-202320-Team31/Wiki/assets/62764177/5559543d-4288-42b5-af88-604beb1014d9"  width="500" height="400">

The color palette shown above is going to be used because it represents strongly our proposal.

**Blue**: Going to be used for special buttons as filters or special options.

**DarkGray**: Dark gray is going to be the color we use for text and highlighted or selected items in our UI so it can have a good contrast with the LightGray, White, and AlmostWhite.

**Yellow**: This is the main color of our application because it represents a hive, the main idea we always surround because of the idea of gathering people up in places, such as bees do in their hives.

**AlmostWhite**: This color is going to be used for the cards of events and as a general background because yellow can be too bright.

**LightGray**: Light gray is going to be used for text and elements that are not selected by the user but can be selected.

## Fonts

TODO: Nicolás

## Chosen Icons 
This symbol stands for a beehive, which is why we created hexagonal shapes resembling a flat design hive. These hexagons have open edges so that when you look at them, your brain naturally completes the shape, giving the icon a modern and futuristic appearance. The beehive represents our project because it's a gathering place for bees to eat and carry out their activities. Similarly, we hope people will come together for the events organized by the community, fostering a sense of togetherness.

<img src="https://github.com/ISIS3510-202320-Team31/Wiki/assets/62764177/150bda88-55e8-4705-a9fd-89e2c9753eea"  width="200" height="200">


## UI Prototype

A prototype interface design is proposed for the application, following the common pattern for such applications. It starts with a login section, followed by a main screen or "Feed," and a bottom bar for toggling between the app's main functions.

Regarding the design, a simple and intuitive approach is suggested, based on a flat design. This choice is due to the application's target audience, which consists of students familiar with this design style from other University of Los Andes platforms, such as the Uniandes app or the Senecare app that they may have used previously.


### Log in and sing up
<img src="https://github.com/ISIS3510-202320-Team31/Wiki/assets/62764177/26947dd6-3710-4e70-9a65-06b474f1b958"  width="500" height="450">

Regarding the login and registration process, a form-based interface is employed, requesting primarily three pieces of information: the user's username or email and password. This setup makes it straightforward for users to log in. For the application's registration, we may use either the university's login API directly or perform registration directly through the platform.


### Event list and detail
<img src="https://github.com/ISIS3510-202320-Team31/Wiki/assets/62764177/b70f9318-d961-4d6c-87dc-90ce3af939f4"  width="500" height="450">

This view corresponds to the application's Feed, where the user will have access to the primary list of events and groups available to them. Ideally, this view would be part of a Smart Feature, where these recommendations would vary based on the user's preferences, and the system would learn from the user's interactions and taps to provide better recommendations.

In the Feed, only the most important information for each item is displayed: Creator, Name, Description, Date, and Logo. The two little logos on the right of each event represent the Group/Event (only these two options) and Category (each event should have a primary category, such as sports or technology). When a user hovers over or taps these little logos he will get information about them


### Create event view
<img src="https://github.com/ISIS3510-202320-Team31/Wiki/assets/62764177/a9e75242-7608-4e25-8abf-d802d89a9d9b"  width="200" height="450">

For event creation, it has been decided that the most important aspects to store and display for an Event/Group are as follows:

- Name
- Location
- Date and Time
- Category (a selection list, as each event can belong to only one specific category)
- Maximum number of attendees
- Relevant links for the user
- Tags (optional); these would be used to provide better event recommendations to users.


### Your events
<img src="https://github.com/ISIS3510-202320-Team31/Wiki/assets/62764177/8540ec7e-6337-4714-b437-d87c6867622f"  width="200" height="450">

Finally, this view aims to display to users the events they plan to attend or have reserved. A calendar format was considered the most suitable, as it provides an organized and chronological way for users to manage their different events, making it likely the most useful view for users.


## Navigation Patterns

TODO: Daniel



