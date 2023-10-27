## Introduction
The proof of concept was developed as a website application, where most functionalities are simulated using preset data. The events displayed in the application are all preset and hardcoded, using HTML and JavaScript. The map view page has been implemented using the Google Maps API, along with its Heat Map Layer functionality, and adding custom markers (which were created in Adobe Illustrator) using the Marker class to display preset events. A multiuser functionality has been implemented using Express, where a notification or pop up will appear on the event when a friend of the user books an event. This functionality is only functional for one specific event in this proof of concept, and is only implemented in the list view; however, is intended to be implemented in the map view too. 

The purpose of the development of the proof of concept was to be able to provide users with a high quality user journey, which would closely represent how it would be used when the application is made into an actual product. From the evaluations conducted with the proof of concept, the team aimed to answer the question "to what extent does the application affect users' involvement in events?" In order to answer this question, we conducted a design walkthrough of the user journey and post-testing interviews which asked questions such as: "which event were you most interested in?" and "What features of the application made you become interested in that event?" to understand which features of the application was able to influence the user? We predicted the multiuser aspect with notifications would be the greatest influence; and "How was the overall experience of the application?" to understand whether users would continue using the application for a prolonged time. 

_Note: by "friends", it is meant as friends/mutual followings on social media such as Instagram and Facebook. We tend to integrate the application with social media accounts, so that users can login and see friends on their social media account in UniJam. This was suggested, as users tend to exchange their main social media accounts when they become friends._

## How to run the web app 
1. Prepare a mobile device and a computer. Make sure they are connected on the same network (to experience the real-time multi-user functionality, prepare two mobile devices connected on the same network as the computer).
2. Download the "UniJam Final" folder onto your computer.
3. Open the folder in Visual Studio Code.
4. Open the terminal and run: node server.js
5. Open your network settings on your computer and retrieve the IPv4 address (local IP address not public)
   https://www.avg.com/en/signal/find-ip-address
6. Go to your terminal and locate the log "listening on *:" followed by a number. This is the port number.
7. On your mobile device, open a web browser and type in the IP address retrieved in 5, followed by a colon and the port number from 6.
   "[IP address]:[port number]"
8. You have successfully run the web app! Thank you so much for taking time to set up the environment.

## List View Page
The list view page of the application displays current or events happening today and upcoming events in a list format. 

### Explore events
Users are able to toggle between "what's happening today" and "upcoming events" to display events based on whether they want to explore events happening today, or on another day. Users can scroll through the events, with information displayed including the event poster, the event name, the date, time and venue, and also see whether their friends are attending the event. 

![Screen Shot 2023-10-26 at 13 02 21](https://github.com/UQdeco3500/UniJam/assets/91102176/31f9638e-6aa3-4290-af6b-10d9b44511cc)

By clicking on the image or the name of the event, users can open a screen displaying further information about the event. At the moment this includes photos from previous occurrences of the event, as a way of conveying the event atmosphere to the users; in addition to the administrative information about date, time, venue; and your friends who are attending the event. 

![Screen Shot 2023-10-26 at 13 02 45](https://github.com/UQdeco3500/UniJam/assets/91102176/54e3efbb-6a22-4071-890d-b90d6a52ce46)

### What events are your friends attending?
When users click on the attendee icons displayed in the event information box or in the pop up of event details, as in the previous screen shots, it brings up a screen displaying a list of all attendees (left image) since not all can be displayed on the event details screen. Furthermore, clicking on a particular user will display all the events that the user is or is going to attend (right image), so users can track their friends' activities.

![Screen Shot 2023-10-26 at 13 02 30](https://github.com/UQdeco3500/UniJam/assets/91102176/4d77e6ac-1e1b-44b3-99cd-de643929669a)

### Filter events based on your interests
Users have the option to be able to filter events depending on their interests, by pressing on the filter icon in the top-left corner of the screen. For the proof-of-concept, there are only three preset event data ("What's on Today"), and the filtering only works for the "Art", "Culture" and "Educational" interests, and only works for the "What's On Today" events.

![Screen Shot 2023-10-26 at 13 02 57](https://github.com/UQdeco3500/UniJam/assets/91102176/dddbb037-75de-4827-96ca-92274812468c)

### Be notified when your friend books an event 
When a user books a ticket by clicking on the blue button in the event details section which says "book a ticket", another user (presuming that it is their friend) will see a popup on the event saying "Your friend just booked a ticket!" (left image); and that user will be added to the attendees list when they click on the attendees section of the event details.

_Note: this functionality only works for the "2023 Trade Show" event in the list view._

![Screen Shot 2023-10-26 at 13 03 04](https://github.com/UQdeco3500/UniJam/assets/91102176/e2fd7a75-7998-44c7-a557-8d3ab8b526b1)

## Map View
* **Using a location framework in Our Web Application** 

The web application integrates Google Maps, developed by Google Inc., to provide users with an immersive and efficient location-based experience. By incorporating the various features of Google Maps, we were able to create upon the existing framework functionality and offer our users useful mapping tools:

We placed our markers through Google's mapping infrastructure to highlight key locations and provide detailed information with interactive pop-up event windows.

Also, we transformed location details into geographical coordinates using Google Maps' geocoding services. We applied them on the map into a javascript function to dynamically place the event information on the intended location.

* **See events relative to on-campus location**  

The application retrieves the user's current location using the HTML geolocation API. In addition to being able to see the whereabouts of an event, When users are on campus, they are able to discover events relative to their location on-campus.

The events are displayed on the map using custom markers, which is the event poster image inside the landmark icon. Clicking on these markers will take users to the respective event details page, as it did in the list view page when the event image or name was clicked. User account icons are displayed surrounding the marker when there are friends of the user attending that particular event.  

_Note: In the proof of concept, the geolocation service may not work depending on browser and platform permissions._

* **See how populous the events are or are predicted to be**  

Using the Heat Map Layer functionality in the Google Maps API, a heat map was created over the map to convey how "popular" an event is, or is predicted to be. This will allow users to be able to understand how populated the event is, which communicates aspects about the event, such as being very popular or being a quiet event. 

![Screen Shot 2023-10-26 at 13 09 10](https://github.com/UQdeco3500/UniJam/assets/91102176/dbf48206-9c9b-474e-9108-3c67e9cfbf3f)

We tested the Proof of Concept with 7 people. Most of the users were able to follow the user journey. The most liked feature was the Heat Map in the application. “You should actually sell this to UQ.”, “Now, I wouldn’t be missing on any of the events, it is very useful”.   

Expressions/Human Values:
Everyone seemed excited and happy. After receiving the notification about the event that their friends are attending. All of them agreed that the notification had influenced them to look at the details of the events. The UI was easy to follow through. The eighth user mentioned that he usually used to ask his friends to send a link of the event he’s attending on Instagram. He really liked the fact that now he can just view the events his friends are attending without even messaging them. Notification about a friend attending an event helped the user to view/select an event, even though they had different Preferences.

Improvement required for the user journey steps 4-6. The users were confused when we asked them to walk through steps 4-6 and jump back and forth between map and list views.  They feel overwhelmed in finding the attendee list, and most of them go back to the map view and click the avatar on the map. 

The frequent question among participants was: what questions do you want to ask during the evaluation? The justification of what’s the difference between Facebook and our idea was that we were trying to keep personal privacy, and individual's personal information and activity traces would only be revealed to their friends.
1. How do you feel about the user journey?
2. What feature do you like the most?
3. Do you have any suggestions or improvements?
4. Do you find notification features would affect you to book the event?


User: This app looks legit. I would like to events sorted out by Groups (like Engineering Group,etc) 
Another User: Feels familiar, easy to follow and go throw. 
They both really liked the HeatMap feature. The notification will influence them to book the events. They both suggested a PUSH notification feature.
The events list that their friends are going to
“Heat map view are nice, show them the real-time popular event.”(Intuitive)
“It would make my life easier, bc i always want to know where my friends are going.” 
Notificant to be more specific
“The app is really neat”


