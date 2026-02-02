# EduEvents: College Event Management System

A complete, responsive, and real-time event management system for colleges. This project allows administrators to manage campus events and students to register for them online.

## 🚀 Features

- **Real-time Updates**: Powered by Firebase Firestore for instantaneous data syncing.
- **Admin Dashboard**: Secure portal to add, edit, and delete events.
- **Student Registration**: Simple form for students to sign up for workshops, seminars, and fests.
- **Responsive Design**: Works perfectly on mobile, tablet, and desktop.
- **Contact System**: Internal messaging for student queries.

## 🛠️ Tech Stack

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Backend/Database**: Firebase (Auth, Firestore)
- **Icons**: Font Awesome
- **Fonts**: Google Fonts (Outfit)

## 📋 Firebase Setup Instructions

1. **Create a Project**: Go to [Firebase Console](https://console.firebase.google.com/) and create a new project.
2. **Enable Authentication**:
   - Go to "Authentication" -> "Sign-in method".
   - Enable "Email/Password".
   - Create an admin user (e.g., `admin@college.edu` with a strong password).
3. **Setup Firestore**:
   - Go to "Firestore Database" -> "Create database".
   - Start in **Test Mode** (or update security rules).
4. **Project Config**:
   - Go to Project Settings -> General -> Your apps.
   - Click the `</>` (web) icon to register your app.
   - Copy the `firebaseConfig` object and paste it into `js/firebase-config.js`.

### Firestore Data Structure (Automatic)
The system will automatically create these collections on first use:
- `events`: Stores event details (name, date, time, location, description).
- `registrations`: Stores student registration data linked to events.
- `messages`: Stores contact form submissions.

## 💻 How to Run Locally

1. Clone or download this project.
2. Open the folder in VS Code.
3. Install the "Live Server" extension (recommended).
4. Right-click on `index.html` and select **"Open with Live Server"**.
5. Log in to the Admin Portal (`login.html`) using the credentials you created in Firebase.

## 🛡️ Security Rules (Recommended)
Once in production, add these to your Firestore rules:
```javascript
service cloud.firestore {
  match /databases/{database}/documents {
    match /events/{event} {
      allow read: if true;
      allow write: if request.auth != null;
    }
    match /registrations/{reg} {
      allow create: if true;
      allow read, delete: if request.auth != null;
    }
    match /messages/{msg} {
      allow create: if true;
      allow read, delete: if request.auth != null;
    }
  }
}
```

## 🤝 Contributing
Feel free to fork this project and submit pull requests for any enhancements!

---
Created with ❤️ for College Communities.
