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
The AR glasses UI will be divided vertically into 3 parts - looking at the UI from the patient's 
perspective, 












