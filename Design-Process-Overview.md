## Summary
UniJam is a UQ-based event information WebAPP designed specifically for University of Queensland (UQ) students to enhance their campus experience, allowing them to search nearby and upcoming events based on their interests. It provides event information, encourages social connections, and provides insights into event popularity via a dynamic heat map. UniJam improves campus engagement by focusing on UQ's on-campus events and enhancing awareness. This allows students to stay informed, connected, and involved in their university community.


## Conference poster & Promotional Material
* [UniJam Poster.pdf](https://github.com/UQdeco3500/UniJam/files/13172614/UniJam.Poster.pdf)
* [UniJam Flyer.pdf](https://github.com/UQdeco3500/UniJam/files/13172616/Red.and.Turquoise.Playful.Doodle.Creativity.Children.Trifold.Brochure.1.pdf)
* Exhibition picture

## Proof of Concept 

The proof of concept prototype was developed in the form of a website, incorporating feedback from the medium fidelity prototype testing. Most of the application features were simulated from pre-set events data to display to users. The map view page has the google map API implemented along with its Heat Map Layer functionality, and added custom markers to represent the preset events. There is a real-time multi-user functionality implemented in the application, which can be seen when one user clicks the “book event” button for a specific event, a popup will occur on the other user’s application screen on the same event saying “You friend just booked a ticket!”. Other multi-user functionalities such as being able to see who of your friends are attending which events are preset, and hard coded into the web app.

For more details please see our [proof of concept page](https://github.com/UQdeco3500/UniJam/wiki/The-Proof-of-Concept)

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

## Pre-Project Summary
### Initial Problem Space
Navigation in UQ is challenging with vibrant events, countless pathways, and buildings as far as the eye can see. For newcomers, especially during significant events like the recent Open Day and Careers Expo, navigating this massive space can be overwhelming. While there are tools available, from traditional maps and signs to digital resources like Google Maps and UQ Maps. However, there are gaps. For instance, while Google Maps may lead you to a building, but in some circumstances, you might want to know about the details of the building, such as the specific class location but it does not show. Also, it won't inform you about any pop-up events nearby.
 
Key challenges in campus navigation include:
1. Large campuses often have multiple buildings, floors, and outdoor areas that may not be intuitively laid out. 
1. Inadequate or inconsistent signage can lead to confusion.
1. Digital maps are not always up to date.
1. Campuses often undergo renovations, expansions, or changes in the layout due to events
1. Campuses are active places with numerous events happening simultaneously. No centralized system to notify students and faculty.
1. New students can feel overwhelmed without proper orientation, causing stress and skipping events or classes.
1. Difficult navigation reduces participation in campus activities.

### New Direction
After getting feedback from the tutors on our initial proposal and doing further research we changed our direction to focus only on events. UQ  students’ well-being is our case in point. Delving into the deeper context behind campus navigation, we found that a specific problem space causes a lack of a sense of belonging and awareness in students’ Uni lives. Campuses are active places with numerous events happening simultaneously. If there's no centralised system to notify students and faculty, many of them might miss out on attending lectures, workshops, or social events. Also, the existing methods won't inform students about any pop-up events nearby or upcoming events. Most of the students are not aware of the social events happening on campus. They rely on second-hand information from others, such as hearing the event by word-of-mouth. Due to that, they were not able to experience the social aspects of university life. In addition, new students can feel overwhelmed without proper orientation, causing stress and skipping events or classes.
### Target Audience
The primary users will be new and existing UQ students who may be unfamiliar with the event information, requiring event exploration support. We aim that the system will inform, encourage and motivate involvement in campus attractions and events. Our secondary users will be families of students/staff and other visitors, to allow efficient event exploration towards their desired content, as well as exploration around the campus. 
### Final Statement 
The concept is to provide a social and mobile solution for event exploration for UQ students and staff by enhancing awareness, coordination, location specific and multi user engagement.


## Design Process

Domain Exploration --> [week 9 standup](https://github.com/UQdeco3500/UniJam/wiki/Stand-Up-One:-Week-9)

Ideation, Low Fidelity Prototype, Medium Fidelity Prototype --> [week 11 standup](https://github.com/UQdeco3500/UniJam/wiki/Stand-Up-Two:-Week-11)

Proof of Concept -->  [week 13 Trade Show ](https://github.com/UQdeco3500/UniJam/wiki/Tradeshow:-Week-13)

## Role & Responsibility
* **Shivam Shipankar** - Leader and UX Design and Testing
* **Yu-Hsuen Wu** - UX Design and Prototype Development
* **Deepanshi Chauhan** - UX Design and Prototype Development 
* **Rio Tanabe** - UX Design and Prototype Development
* **Mihir Shah** - UX Design and Testing



