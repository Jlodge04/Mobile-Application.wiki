# App Design and Development

GymTrack was designed to help users enter exercise information and review saved workout entries. The completed application was built using MIT App Inventor.

## Importance of App Design

GymTrack groups related information together so users can enter an exercise, save it, and review their history on the same screen.

The design includes descriptive input hints, clearly named buttons, validation messages, and confirmation feedback.

## Who, What, When, Where, How, and Why

**Who:** GymTrack is designed for people who want to keep a record of their exercises.

**What:** Users record exercise names, sets, repetitions, and weight. Saved entries include the date and time.

**When:** Users can enter information before, during, or after exercising.

**Where:** GymTrack can be used at a gym, at home, or wherever someone exercises.

**How:** Users enter information into four fields and tap Save Exercise. Saved entries appear in Workout History.

**Why:** GymTrack keeps exercise information organized so users can review what they did during previous workouts.

## Wireframes and Design Changes

The original wireframes proposed multiple screens for workout entry, history, and progress.

The implemented version combines exercise entry and history on one screen. Separate screens and progress charts remain future improvements.

The GymTrack WireFrame page contains the original wireframes, a final design update, and a screenshot of the completed application.

## Final Screen Layout

The interface includes:

- A welcome heading and GymTrack logo.
- Exercise name, sets, repetitions, and weight fields.
- Save Exercise and Clear Fields buttons.
- A status label for confirmation and motivational messages.
- A Workout History list.
- An interactive canvas displaying the number of saved entries.

A horizontal arrangement places the two buttons beside each other. The screen supports scrolling.

## Application Behavior

The Save Exercise button checks for missing fields and invalid values before saving an entry.

A successful save updates the history, plays a confirmation sound, clears the input fields, and displays a confirmation message.

Clear Fields resets the inputs without deleting saved history.

Touching the canvas draws a small circle at the touch location. Shaking the phone displays a motivational message.

## Data Storage and Programming

TinyDB stores the workout history locally on the device. The application retrieves the stored list when the screen initializes.

A global workouts variable holds the exercise entries. The RefreshHistory and ClearFields procedures organize reusable actions.

Event handlers respond to button clicks, screen initialization, canvas touches, and phone shaking. The canvas touch handler uses the event's x and y arguments to position the circle.

## Testing and Design Improvements

The application was tested on an iPhone through MIT AI2 Companion.

Testing covered saving exercises, missing-field warnings, invalid-value warnings, clearing inputs, multiple entries, sound feedback, canvas interaction, and the shake message.

After reviewing the app on the phone, the button widths and history text size were adjusted to improve readability.

An Android APK and an editable AIA project were exported after testing. The APK has not been tested as an installed Android application.

## Future Improvements

- Edit and delete individual saved entries.
- Add separate screens for entry and history.
- Display progress charts.
- Explore optional cloud backup.
- Test the installed APK on an Android device.