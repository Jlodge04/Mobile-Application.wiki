# GymTrack Mobile Application Project Outline

**Joshua Lodge**  
Saint Leo University  
Dr. Marwan Omar

## I. Project Description
A. GymTrack is a mobile fitness application that helps users record and organize exercise information.

B. Users enter exercise names, sets, repetitions, and weight in pounds.

C. Saved exercise entries include the date and time and appear in Workout History.

D. The goal is to provide a simple way to review previous exercise information when planning future workouts.

## II. Problem Being Addressed
A. People who exercise may have difficulty remembering the exercises, sets, repetitions, and weights used during previous workouts.

B. Paper notes and phone notes can become disorganized.

C. GymTrack keeps exercise records together in one application.

D. Users can review their saved entries to help decide what exercises and weights to use during later workouts.

## III. Platform
A. GymTrack targets Android and was built using MIT App Inventor.

B. The interface was created with the Designer, and application behavior was created with programming blocks.

C. Live testing was performed on an iPhone using MIT AI2 Companion.

D. An Android installation file (.apk) and an editable project file (.aia) were exported.

E. The APK requires Android. Testing through the iPhone Companion does not make the APK compatible with iOS.

## IV. Front-End and Back-End Support

### A. Front-End Support
1. The application uses one screen containing the GymTrack logo, input fields, buttons, status messages, workout history, and a canvas.
2. Four input fields collect the exercise name, sets, repetitions, and weight.
3. Save Exercise validates and saves an entry.
4. Clear Fields clears the input fields without deleting saved entries.
5. A horizontal arrangement places the buttons beside each other.

### B. Data Storage and Application Logic
1. TinyDB stores the workout history locally on the device.
2. Each saved entry contains the exercise name, sets, repetitions, weight, date, and time.
3. The application retrieves stored entries when the screen initializes.
4. A global workouts list holds the entries used by the interface.
5. RefreshHistory updates the history list and canvas entry count.
6. ClearFields resets the four input fields.
7. The current version does not use a remote server, user accounts, or cloud synchronization.

## V. Functionality
A. Users can enter and save individual exercise records.

B. Missing fields trigger a warning.

C. Sets and repetitions must be greater than zero, and weight must be zero or greater.

D. Saved entries appear in Workout History.

E. A confirmation sound plays after a valid entry is saved.

F. The input fields clear after saving, and a confirmation message appears.

G. The canvas displays the number of saved entries.

H. Touching the canvas draws a small circle at the touch location.

I. Shaking the phone displays a motivational message.

J. Editing and deleting saved entries are planned improvements.

## VI. Design and Wireframes
A. The original wireframes proposed multiple screens for navigation, workout entry, history, and progress.

B. The implemented version combines exercise entry and workout history on one screen.

C. The screen displays a welcome heading and GymTrack logo above the input fields.

D. Save Exercise and Clear Fields buttons appear below the inputs.

E. Workout History and the interactive canvas appear below the status message.

F. Separate screens and progress charts remain possible future improvements.

## VII. Conclusion
A. GymTrack provides a working way to record and review exercise information.

B. The completed version includes input validation, local storage, dated history, sound feedback, canvas interaction, and a sensor response.

C. The project demonstrates interface design, event handling, variables, lists, procedures, and local data storage.

D. Future development could add record editing, deletion, progress charts, and optional cloud backup.

## VIII. Final Project Update
A. Development moved from planning and wireframes to a working application built in MIT App Inventor.

B. The final implementation uses one screen to keep exercise entry and history together.

C. TinyDB was added to store and retrieve workout entries.

D. Sound, canvas interaction, and an accelerometer event were implemented.

E. Testing through MIT AI2 Companion confirmed saving entries, missing-field warnings, invalid-value warnings, clearing fields, multiple entries, sound, canvas behavior, and the shake message.

F. Button widths and history text size were adjusted after reviewing the app on a phone.

G. The AIA and APK were exported and packaged in GymTrack_App.zip.

H. The README and Wiki were updated to describe the completed version.

## IX. Version Changelog

### Version 0.1 — Initial Planning
- Selected GymTrack as the project.
- Identified the workout tracking problem.
- Selected Android as the target platform.
- Created the initial outline.

### Version 0.2 — Design and Wireframes
- Created preliminary wireframes.
- Planned workout entry, history, and progress screens.
- Considered navigation and data storage needs.

### Version 0.3 — Documentation Review
- Reviewed the outline and application design.
- Updated the GitHub Wiki and README.
- Continued planning the implementation.

### Version 0.4 — Implementation
- Used MIT App Inventor for development.
- Combined core features into one screen.
- Added exercise inputs, buttons, and workout history.
- Implemented TinyDB storage and input validation.
- Added reusable procedures, sound, canvas interaction, and a shake event.

### Version 1.0 — Completed App Build
- Tested the application through MIT AI2 Companion on an iPhone.
- Adjusted the interface based on testing.
- Exported the Android APK and editable AIA project.
- Packaged the application files in a ZIP.
- Updated the README and Wiki to reflect the final implementation.

## References

GitHub. (n.d.). *Hello world*. GitHub Docs.  
https://docs.github.com/en/get-started/using-github/hello-world

Massachusetts Institute of Technology. (n.d.). *Storage*. MIT App Inventor.  
https://ai2.appinventor.mit.edu/reference/components/storage.html