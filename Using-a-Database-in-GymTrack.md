## Introduction

Databases are an important part of mobile application development because they allow applications to store and retrieve information. GymTrack would use a database to save workout information such as exercises, sets, repetitions, weight, and workout dates. This guide explains how a database could be used with GymTrack and how it connects to the application's wireframe design.
## What Would the Database Store?

The GymTrack database could store information entered by the user, including:

- Exercise name
- Number of sets
- Number of repetitions
- Weight used
- Workout date
- Previous workout history

Storing this information would allow GymTrack to retrieve previous workouts and show users their progress over time.
## Connecting the Database to the Wireframe

The GymTrack wireframe helps show how users would interact with information stored in the database. For example, the Workout Tracker screen would allow a user to enter exercise information. The application could save this information in the database. The Progress screen could then retrieve previous workout information and display the user's progress.

Planning the database while designing the wireframe helps determine what information the application needs to collect, store, and display.
## Example Workout Record

For example, a user could enter the following workout:

**Exercise:** Bench Press  
**Sets:** 3  
**Repetitions:** 10  
**Weight:** 135 lbs  
**Date:** September 27, 2026  

GymTrack could save this information in the database. When the user opens the Progress screen later, the application could retrieve the saved workout and use it to show the user's workout history.
## Using SQLite

SQLite can be used by Android applications to store structured data locally on a device. For GymTrack, local storage could be used to save workout information so users can access their workout history. Android also provides tools for developers to work with SQLite databases.

Understanding how the database works is important because the user interface and database must work together. The wireframe determines how users enter and view information, while the database handles storing and retrieving that information.
## Reference

Android Developers. (n.d.). *Save data using SQLite*. Android Developers.

https://developer.android.com/training/data-storage/sqlite