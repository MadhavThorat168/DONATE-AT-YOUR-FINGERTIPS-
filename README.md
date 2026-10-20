# Donate At Your Fingertips 📱

**Donate At Your Fingertips** is an Android application designed to connect people who want to donate essential items with people who need them. The application helps users donate food, clothes, and books through a simple mobile interface.

Donors can add donation details, while receivers can browse available donations and view their locations on Google Maps. The application aims to encourage reuse, reduce waste, and make community donations more accessible.

## ✨ Features

- **User Registration and Login:** Supports user authentication using Firebase Authentication.
- **Separate User Roles:** Provides different workflows for donors and receivers.
- **Food Donations:** Add food donations with quantity, address, contact details, and images.
- **Clothing Donations:** Submit clothing donations for people in need.
- **Book Donations:** Share books with people who can reuse them.
- **Donation Listings:** Browse available donations by category.
- **Location-Based Donations:** Display donation locations on Google Maps using latitude and longitude.
- **Donation History:** View donation-related history through donor and receiver history screens.
- **Image Uploads:** Store donation images using Firebase Storage.
- **Real-Time Data Backend:** Use Firebase Realtime Database to store and retrieve donation information.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Java | Android application logic |
| Kotlin | Activities and application functionality |
| XML | User interface layouts |
| Android Studio | Development environment |
| Firebase Authentication | User authentication |
| Firebase Realtime Database | Donation data storage and retrieval |
| Firebase Storage | Donation image storage |
| Google Maps API | Display donation locations |
| Google Play Services Location | Retrieve device location |
| Gradle | Build and dependency management |

## 📱 Application Workflow

### 1. Donor

- Register or log in to the application.
- Choose the type of item to donate: food, clothes, or books.
- Enter the donation details and upload an image where supported.
- Provide the relevant address and contact information.
- Submit the donation.
- View donation-related history.

### 2. Receiver

- Register or log in through the receiver workflow.
- Browse available food, clothing, and book donations.
- View donation locations on Google Maps.
- Open donation details and access the relevant information.
- View receiver-related history.

## 🏗️ Project Structure

```text
DONATE AT YOUR FINGERTIPS/
├── app/
│   ├── src/
│   │   └── main/
│   │       ├── java/com/example/donation_app/
│   │       │   ├── MainActivity.kt
│   │       │   ├── Register.kt
│   │       │   ├── Donordash.kt
│   │       │   ├── RecevierDash.kt
│   │       │   ├── Addfood.java
│   │       │   ├── Addcloth.java
│   │       │   ├── Addbook.java
│   │       │   ├── Showfood.kt
│   │       │   ├── ShowCloth.kt
│   │       │   ├── Showbook.kt
│   │       │   ├── Foodlocation.kt
│   │       │   ├── clothlocation.kt
│   │       │   ├── Booklocation.kt
│   │       │   ├── Donorhistory.kt
│   │       │   └── Recevierhistory.kt
│   │       ├── res/
│   │       │   ├── layout/
│   │       │   ├── drawable/
│   │       │   └── values/
│   │       └── AndroidManifest.xml
│   └── build.gradle.kts
├── build.gradle.kts
├── settings.gradle.kts
└── README.md
```

*Note: The structure above highlights important files; additional activities, adapters, layouts, and resources are included in the project.*

## ⚙️ Installation and Setup

### Prerequisites

- Android Studio
- Android SDK
- JDK compatible with your Android Gradle Plugin setup
- A Firebase project
- A Google Maps API key

### Step 1: Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

Open the cloned project folder in Android Studio.

### Step 2: Configure Firebase

1. Create a project in the [Firebase Console](https://console.firebase.google.com/).
2. Register an Android application using the package name `com.example.donation_app`, or update the configuration to match your application ID.
3. Download the `google-services.json` file.
4. Place it inside the `app/` directory.
5. Enable Firebase Authentication and configure the required sign-in method.
6. Set up Firebase Realtime Database and Firebase Storage.
7. Configure the required database and storage security rules.

### Step 3: Configure Google Maps

1. Open the [Google Cloud Console](https://console.cloud.google.com/).
2. Enable the Maps SDK for Android.
3. Create an API key and restrict it to your Android application.
4. Configure the key using a secure local configuration rather than committing secrets to GitHub.

### Step 4: Build and Run

1. Sync the project with Gradle files.
2. Resolve any missing SDK or dependency requirements.
3. Connect an Android device or start an emulator.
4. Click **Run** in Android Studio.

## 🔐 Security Notes

- Do not commit Firebase configuration secrets or unrestricted API keys to a public repository.
- Keep Firebase Authentication enabled and configure appropriate database and storage security rules.
- Request location permissions appropriately and handle cases where location access is denied.
- Avoid storing sensitive user information in publicly readable database paths.

**Important:** If an API key or other credential has already been exposed in a public repository, rotate or replace it and apply appropriate restrictions.

## 🎯 Project Objective

The main objective of this project is to provide a convenient platform for sharing useful resources with people who need them. By connecting donors and receivers and supporting location-based donation discovery, the application encourages responsible resource use and community participation.

## 🚀 Future Enhancements

- Push notifications for new donations and donation status updates.
- Improved search and filtering by category and distance.
- Donation request and acceptance tracking.
- Enhanced donor and receiver profiles.
- Better privacy controls and secure user-specific donation history.
- More robust validation and error handling.

## 👨‍💻 Developed With

**Java | Kotlin | Android Studio | Firebase | Google Maps API**

