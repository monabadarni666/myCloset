# MyCloset - Your Digital Closet

MyCloset is an Android mobile application designed to help users organize their wardrobe, manage clothing items, build outfits from their own closet, share closets and outfits with friends, and receive styling suggestions from stylist users.

The main idea of the project is to turn the physical closet into a digital, organized, and searchable closet that helps users save time, avoid duplicate purchases, and make better clothing decisions based on items they already own.

---

## Project Overview

Many people spend time searching for clothes, trying different combinations, buying items they already own, or not using most of the clothes in their closet. MyCloset solves this by allowing users to:

- Add and manage clothing items digitally.
- Search and filter items by category, tags, season, color, and other details.
- Build complete outfits from existing closet items.
- Share closets and outfits with friends.
- Receive outfit suggestions from friends or stylist users.
- Communicate with stylists through a request and chat flow.

Unlike many shopping or fashion applications, MyCloset focuses on the user's real wardrobe, not on items from online stores.

---

## Main Features

### User Authentication

The application supports two user types:

- Regular user
- Stylist user

Users can register and log in using email or Google authentication.

### Closet Management

Users can manage their closet by adding clothing items with images from the camera or gallery.  
Each item can include details such as:

- Name
- Type
- Color
- Season
- Tags
- Status
- Image
- Favorite indication

Users can search and filter items in order to quickly find the item they need.

### Outfit Builder

Users can create outfits using the clothing items that already exist in their closet.  
Each outfit can be saved and viewed later.

This feature helps users prepare for events and daily use without physically trying many combinations.

### Closet and Outfit Sharing

Users can share closets and outfits with friends.  
The sharing flow includes permissions, such as:

- Allowing a friend to view closet items.
- Allowing a friend to suggest an outfit.
- Sharing an outfit and receiving suggestions for improvement.

### Stylist Requests

The application includes a special flow for stylist users.

Regular users can send styling requests to stylists, track the request status, chat with the stylist, and accept or reject styling suggestions.

The stylist side includes:

- Viewing styling requests.
- Filtering requests by status.
- Accepting requests.
- Chatting with users.
- Updating location.

### Chat and Notifications

The application supports communication between users and stylists through a chat flow.  
Notifications are used to update users about relevant activity and request status.

---

## Technologies Used

### Programming Language and Development Environment

- Kotlin
- Android Studio

### Architecture

- MVVM architecture
- Modular project structure
- Separation between UI, ViewModel, Model, Repositories, and Firebase data sources

### Backend and Database

- Firebase Authentication
- Firebase Firestore
- Firebase Storage
- Firebase Cloud Functions

### Project Management and Design Tools

- GitHub
- Trello
- Canva
- draw.io
- UMLet
- Google Sheets

---

## System Architecture

The application follows the MVVM architecture pattern.

### Model

The Model layer contains the main data classes and business logic.  
It also includes repositories and Firebase data sources that are responsible for communication with Firebase services.

Examples of model entities:

- User
- Closet
- Garment
- Outfit
- Tag
- AccessGrant
- OutfitSuggestion

### ViewModel

The ViewModel layer connects the UI layer with the Model layer.  
It prepares and updates the data shown on the screen without changing the UI components directly.

### View

The View layer includes Android Activities, Fragments, XML layouts, Adapters, and ViewHolders.  
It is responsible for displaying information, handling user actions, and navigating between screens.

---

## Main Data Entities

| Entity | Description |
|---|---|
| User | Represents a regular user or stylist user |
| Closet | Represents a user's closet |
| Garment | Represents a clothing item inside a closet |
| Outfit | Represents a saved outfit made from existing garments |
| Tag | Represents item details such as type, color, or season |
| AccessGrant | Represents sharing permissions between users |
| OutfitSuggestion | Represents an outfit suggestion sent by a friend or stylist |

---

## Main App Flows

### Add Clothing Item

1. User opens the Add Item screen.
2. User captures or selects an image.
3. User fills item details.
4. User adds tags and category information.
5. The item image is uploaded to Firebase Storage.
6. Item details are saved in Firestore.
7. The item appears in the user's closet.

### Create Outfit

1. User opens the outfit creation screen.
2. User selects items from the closet.
3. User saves the outfit.
4. The outfit is stored and can be viewed later.

### Share Closet or Outfit

1. User chooses a friend.
2. User selects the shared resource.
3. User defines permissions.
4. The access request is saved.
5. The friend can view or suggest outfits according to the permissions.

### Stylist Request

1. User chooses a stylist.
2. User sends a styling request.
3. Stylist accepts the request.
4. User and stylist can communicate through chat.
5. Stylist sends a suggestion.
6. User can accept, reject, or save the suggestion.

---

## Non-Functional Requirements

### Usability

The application is designed with a simple and comfortable interface suitable for daily mobile use.

### Privacy and Security

User data and closet content are protected using Firebase Authentication and permission-based access control.

### Maintainability

The MVVM structure and modular code organization make the application easier to maintain, debug, and extend.

### Performance and Synchronization

Firebase services are used to support fast data updates, image storage, and real-time synchronization.

---

## Installation and Setup

### Prerequisites

- Android Studio
- Kotlin support
- Firebase project
- Android device or emulator

### Steps

1. Clone the repository:

```bash
git clone <repository-url>
```

2. Open the project in Android Studio.

3. Connect the project to Firebase.

4. Enable the following Firebase services:

- Authentication
- Firestore Database
- Storage
- Cloud Functions

5. Add the Firebase configuration file:

```text
app/google-services.json
```

6. Sync Gradle and build the project.

7. Run the application on an emulator or Android device.

---

## Suggested Firebase Services

| Firebase Service | Usage |
|---|---|
| Firebase Authentication | User registration, login, and permissions |
| Firestore | Storing users, closets, garments, outfits, requests, and chats |
| Firebase Storage | Storing clothing item images |
| Firebase Cloud Functions | Server-side logic and notifications |

---

## Current Implementation Status

The project implements the main planned flows:

- User registration and login
- Regular user and stylist user roles
- Closet management
- Adding clothing items
- Searching and filtering items
- Creating outfits
- Sharing closets and outfits
- Sending styling requests
- Stylist request management
- Chat between user and stylist
- Firebase-based data management

Some originally planned features were changed during development due to time limitations and implementation priorities.  
The final implementation focuses on the most important flows of the application.

---

## Future Improvements

Possible future improvements include:

- Improving navigation and user experience between screens.
- Adding stylist rating by users.
- Adding comments to shared outfits.
- Improving outfit creation with better scrolling and item selection.
- Adding accessibility options such as larger font, color themes, and language support.
- Adding weather-based outfit suggestions according to user location.
- Adding AI-based outfit suggestions using existing closet items.
- Integrating a user image for outfit preview.
- Creating a web version and iOS version.
- Improving project planning and task prioritization.

---

## Summary

MyCloset is a digital closet application that combines wardrobe management, outfit creation, sharing, and stylist suggestions in one mobile platform.

The project demonstrates Android development using Kotlin, Firebase integration, MVVM architecture, and real-world feature planning based on user needs.
