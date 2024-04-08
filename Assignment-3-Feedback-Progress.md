FEEDBACK FROM PART 3

Addressing Feedback: Feedback from Part 2 not completely addressed.
1. UI Mockups still missing some prototypes: Event Details Page for each Event for US 04.04.01. Components missing in some screen, navigation between interfaces not properly shown on the Storyboard.

Answer: We fixed the navigation issue both in storyboard and in our app,the storyboard was recreated from scratch and this was kept in mind while building this.


2. UI Prototypes missing

Answer: Added the missing admin ui prototypes.Other missing prototypes were added as well.

Implementation + Prototype + Demo:
1. US 01.01.02: Show the exiting QR codes as an image to the user to allow them to make an informed decision on which QR code to use. The user should also be able to see which event is that specific QR code associated with? There should be a check to only allow QR codes from events that have already passed. Currently the QR codes are shown as strings.

Answer: There was a bug in our code which showed the qr codes as strings rather than image/bitmap. We fixed that.

2. US 01.02.01: Currently, the list of attendees is very unclear. You should be able to see the events you created as an organizer and then show attendees specific to the selected event; i.e there should be a way to identify which event has an attendee checked into.

Answer: We created a new event/attendee dashboard as well as a new activity named my_events activity in our code just to handle this. One can now see the events they have created as an organizer and can see attendees to that specfic event.

3. US 02.01.01: One suggestion to improve the user flows, you should ask the user for a name if they already don’t have a profile before they are checked in to the event.

Answer: Implemented a dialog box pop up at the check in story code which does exactly this.

4. US 03.02.01: No way to test this functionality yet, the app does ask for location permission tho.

Answer: We have upadted our app so now we can test it.

5. US 04.01.01, US 04.04: Before removing events, the Admin should be able to see details about the event.

Answer: We have upadted the specfic code and made the requested changes.

6. US 04.02.01: Before removing profiles, the Admin should be able to see details about the profile.

Answer: Yes,now the admin see the profile information which is available in the firestore and then they can decide to delete that profile or not.

7. US 04.06.01: Not completely implemented.

Answer; Now it is.

Code Documentation: Missing code comments in certain files

Answer: Comments ere added to make the code understandable to the third person.

Test Cases: Some UI Tests present but missing appropriate testing that cover all workflows.

Answer: Added

Object Oriented Design: UML Class Diagram missing relationships between classes; missing multiplicities; some classes missing attributes and functions.

Answer: Done

Product Backlog: Up-to-Date

UI Prototypes/Storyboard: Not updated according to the current changes in the app, missing UI prototypes in the repo

Answer: Updated to show the working of the current version of our app.

Sprint Planning and Reviews: Documented the Sprints, missing feedback Reviews with the TA

Tool Use:
1. Use Github and any team groups regularly to communicate within your team members about your progress and anything you are struggling with
2. Please keep all the documentation, UI prototypes, Storyboard sequences, CRC Cards, UML Class Diagram updated on the Github
3. Please ensure all the images that you attach on wiki are readable