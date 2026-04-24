# Assignment 5: A Simple Flutter App

## Student
GitHub Username: ZionMiller39

## Project Overview
This Flutter app displays a welcome home screen, allows the user to navigate to a profile screen, and supports light/dark theme switching. The app also includes extra features for the 100% category, including editable profile details, saved theme preferences using local storage, a settings page, and a contact information page.

## Features
- Home screen with welcome message
- Button navigation to profile screen
- Profile screen with name, role, contact information, and CircleAvatar
- Light and dark theme toggle
- Theme preference saved using local storage
- Edit profile screen for updating name, role, email, and phone number
- Settings page
- Contact information page
- iPhone Simulator support

## Pseudo-Code Explanation

### 1. Main App Setup
Create a root StatefulWidget called MyApp.

Store a boolean variable called isDarkMode.

Create a function called toggleTheme.

When toggleTheme runs:
- Change isDarkMode to the opposite value.
- Save the new value in local storage.

When the app starts:
- Load the saved theme preference from local storage.
- Apply light mode or dark mode based on the saved value.

Use MaterialApp to control the app theme.

Set HomeScreen as the starting screen.

### 2. Home Screen
Create a HomeScreen widget.

Use Scaffold to structure the screen.

Inside the AppBar:
- Display the title "Welcome".
- Add an IconButton that toggles light/dark mode.

Inside the body:
- Use a Column layout.
- Display a welcome message.
- Add a button that navigates to ProfileScreen.
- Add a button that navigates to SettingsScreen.
- Add a button that navigates to ContactScreen.

### 3. Profile Screen
Create a ProfileScreen widget.

Use Scaffold for layout.

Inside the AppBar:
- Display the title "My Profile".

Inside the body:
- Use a Column layout.
- Display a CircleAvatar as the profile picture area.
- Display the user's name.
- Display the user's role.
- Display email and phone information.
- Add a button that opens EditProfileScreen.
- Add a button that returns to the home screen.

### 4. Edit Profile Screen
Create an EditProfileScreen widget.

Use TextField widgets for:
- Name
- Role
- Email
- Phone number

When the Save Profile button is pressed:
- Create an updated profile object.
- Send the updated profile back to ProfileScreen.
- Update the displayed profile information.

### 5. Settings Screen
Create a SettingsScreen widget.

Display a switch for Dark Mode.

When the switch is changed:
- Call toggleTheme.
- Update the app theme.
- Save the preference locally.

### 6. Contact Screen
Create a ContactScreen widget.

Display the user's name, email, and phone number.

This counts as an additional page improvement.
