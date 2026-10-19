## Introduction

GymTrack uses MIT App Inventor's TinyDB component to save and retrieve workout information locally on the device. This allows the application to display previously saved exercise entries.

## What Does GymTrack Store?

Each saved exercise entry includes:

- Exercise name
- Number of sets
- Number of repetitions
- Weight in pounds
- Date and time

Entries are combined into text and added to a list. The application stores the complete list under the TinyDB tag "workouts".

## Saving Workout Information

When the user taps Save Exercise:

1. The application checks for missing fields.
2. It checks that sets and repetitions are greater than zero and weight is zero or greater.
3. It creates an entry containing the current date and time and the exercise information.
4. It adds the entry to the global workouts list.
5. TinyDB.StoreValue saves the updated list under the tag "workouts".
6. The RefreshHistory procedure updates the displayed history and saved entry count.
7. The confirmation sound plays, the input fields clear, and a confirmation message appears.

## Retrieving Workout Information

When Screen1 initializes, TinyDB.GetValue retrieves the list stored under "workouts". If no list has been saved, the application uses an empty list.

The retrieved list is assigned to the global workouts variable. RefreshHistory then displays the entries in Workout History and updates the count on the canvas.

## Connecting Storage to the Interface

The completed version uses one screen for exercise entry and workout history.

The input fields collect exercise information. The Save Exercise button stores valid entries, and the history list displays them.

Clear Fields only clears the input fields. It does not delete the workout history.

## Example Exercise Entry

A user enters:

**Exercise:** Bench Press  
**Sets:** 3  
**Repetitions:** 10  
**Weight:** 135 pounds  

GymTrack adds the current date and time, saves the entry, and displays it in Workout History.

## Storage Design and Limitations

The final application uses TinyDB rather than directly implementing SQLite. TinyDB provides tag-and-value storage, so this version does not use SQL tables or queries (Massachusetts Institute of Technology, n.d.).

Workout information is stored locally. The current version does not include user accounts, cloud backup, synchronization between devices, or editing and deleting individual entries.

## Reference

Massachusetts Institute of Technology. (n.d.). *Storage*. MIT App Inventor.

https://ai2.appinventor.mit.edu/reference/components/storage.html