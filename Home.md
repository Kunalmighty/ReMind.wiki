Welcome to the ReMind wiki!

Detailed implementation plan:

Iteration 2 2/20:
Be able to recognize different faces on webcam using Kairos facial recognition algorithm and
display information about the faces upon recognition.
Once Kairos’ algorithm recognizes a face from a pre - existing database of facial information it
will display the database’s entry information. This database would have to be first formed by
inputting facial pictures of the people in the patient’s life and corresponding information about
them.
This will be done through a Chrome browser app with Python, which will have the Kairos API
built in (https://github.com/ffmmjj/kairos-face-sdk-python).
We will also include text and picture display methods for the results of the facial recognition to
be displayed on the live video feed.

Iteration 3 3/6:
Basic Android app that demonstrates a caretaker uploading faces for the glasses to recognize
and corresponding information. We will getting camera permissions to use the phone’s camera
to take pictures or upload from the camera roll and use processing in Kairos to recognize the
faces (https://github.com/kairosinc/Kairos-SDK-Android). We will be using Firebase for our
database to store the faces and corresponding information.
The app will be written in Java and made on Android Studio.

Iteration 4 3/27:
Add activities to the Android app that demonstrate a caretaker uploading events and display
corresponding information on the webcam video feed. This week we will be focusing on getting
the Android app and the Chrome browser app to communicate through the internet (We are
choosing this mode of connection instead of Bluetooth or WiFi - Direct because we want the
caregiver to be able to update the patient side device remotely.)

Iteration 5 4/10:
Debug and polish webcam display and Android app, make sure the components don’t break.
Make sure that the facial recognition is on point.
Ensure that the communication between the patient device and caregiver device is faultless.

UI sketches: 

https://drive.google.com/file/d/11rpqsVy3Je3kfoGqENcygci0rbavT1oY/view?usp=sharing

Explanation of UI sketches: 

a) Patient-side device (prescription AR glasses) 
The AR glasses’ UI will be divided vertically into 3 parts - 
looking at the UI from the patient's perspective:
1) The rightmost part is where the basic device status icons will be placed. 
These icons will include the WiFI status, Battery Level status and the Sync status (for syncing with the Caregiver’s smartphone app.)
These status icons can be turned off at will.
2) The middle part is reserved for any and all facial recognition activity. Though the face can be present in any part of the camera’s  input, the recognition process status will be presented in this middle section of the UI. 
3) The leftmost section of the UI is where the results of the facial recognition process are going to be displayed, along with other timely information such as calendar appointments and location information. The results of the facial recognition include the name of the person whose face is 	recognized, along with their relationship to the patient, and pictures associated with this person, 	as a slow slideshow, if any have been added by the caregiver on their app. 

b) Caregiver-side phone app (Android app) 
The Android phone app UI will only be used by the caregiver, to feed information into and retrieve usage information from the AR glasses: 

1) This is the **introductory screen**, that a first time user will see upon installing the app, or upon signing out of the app later. This is where the user can enter the Device ID of the AR Glasses they have purchased into a text box (The Device ID will be clearly stated in the packaging) and then once they tap the “CONNECT” button, the app will establish 	communication with the AR Glasses, register this app on this phone as one of the Caregiver stations, and will allow information sent from this app to the Glasses to be inserted into its 	memory. The glasses will also send usage information to this smartphone that is now registered with the glasses.
 
2) Once the user has signed in to the app, they will be able to access this **Main Menu** page, which consists of a list of menu options that will be explained below. 

3a) The **Manage Faces → Add Face** page is where the caregiver can add a face to the system using the 	phone’s camera. Once the Kairos face recognition algorithm has successfully saved all the 	needed facial structural information, the status symbol will turn green on the right hand side. On 	the left hand side, there is a flash status symbol, which upon tapping will turn the camera flash 	on and off. Below the camera UI, there are text-boxes for the caregiver to enter information 	about the face being registered, such as their name and relationship to the patient, and also image or video files associated with this face that can be displayed on the glasses for the patient to help recognize the face. 

3b) The **Manage Faces → Modify Face** page shows a list of already registered faces. Upon tapping on any of 	these, the next page will be exactly the same as the Add Face page above, and the user can edit any of the pre – existing information in the image space and the textboxes. 

3c) The **Manage Faces → Delete Face** page also shows a list of already registered faces. Upon tapping any of these, the registered face will be deleted from the system, but only after a confirmation popup. 

4) The **Manage Calendar** page has a list of 3 options, which are all self – explanatory. The events that will be added, deleted and modified will be the events that the patient will be notified of on their glasses when the time comes. They will serve as reminders for the patient to remember what they are supposed to do. 

5) The **Manage Photostream** page is where the caregiver can view the list of pictures added to the system. Each of these pictures is associated with at least 1 face. On this screen, the caregiver can add more image or video files, and associate each with pre – existing faces from the database of faces in the system (on page 5b). Also on page 5b, the user can do basic edits on the picture selected, such as applying a Black and White filter, or crop the image to better suit the display on the glasses. 

6) The **View History** page is where the caregiver can view a list of things that the glasses have recently  showed or recognized, such as a recognized face, or an event successfully notified. 

7) The **Send Immediate Reminder** page is where the caregiver can instantly make a new event notification and send it out to the glasses for immediate notification, if need be. This could be useful in the case of emergencies, or for real - time help that the patient may need, or just a notification for an unplanned event that just came up. 

8) The **Disconnect Device** page is self explanatory. It is the page where a caregiver can disconnect the smartphone from the AR glases it is currently connected to. This could be useful if the same caregiver manages multiples glasses for multiple patients. In future implementations, we may have multiple glasses on the same app instead. 

9) The **Sign Out** page is self explanatory. 









