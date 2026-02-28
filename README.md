# 🛡️ Women Safety AI App — User Guide & Documentation

Welcome to the documentation for the **Women Safety AI Application**. This guide explains how the system works and how to set it up without technical code details.

---

## 🚀 1. System Overview
The Women Safety AI App is an automated protection system. It monitors for danger, records evidence, and notifies emergency contacts instantly across multiple channels (Email, SMS, and WhatsApp).

---

## ✨ 2. Key Features
- **Hands-Free SOS**: The app listens for specific words like "Help Help", "Bachao Bachao", or "I am unsafe".
- **Automated Evidence**: It automatically records 15 seconds of audio proof during an emergency.
- **Instant Broadcast**: All emergency contacts in your list receive a danger alert at the same time.
- **Secure Monitoring**: A professional dashboard allows authorized personnel to track all active emergencies live on a map.
- **Audio Saboot**: The recorded audio is automatically emailed to your contacts so they have proof of the situation.

---

## 🛠️ 3. Setup Instructions

### Master Account Configuration
The system uses a "Master Account" to send all alerts. You must provide your authorized email and messaging credentials in the settings file located in the backend folder.

### Google Security Requirements
To allow the app to send emails through your account:
1. Enable **2-step Verification** in your Google Account security settings.
2. Generate an **App Password** for the app.
3. Use this 16-character security code in your app's configuration instead of your normal password.

---

## 👮 4. Admin Dashboard & Security

### Secure Access
The Admin Panel is separated from the regular user app to ensure privacy and security. 
- Only accounts with verified **Admin Status** can open the dashboard.
- Admin status can be granted by running the maintenance script for a specific email address.

---

## 🚨 5. How Emergency Triggers Work

### Step-by-Step Response:
1. **Trigger Phase**: An alert starts when a user taps the SOS button or screams a help keyword.
2. **Recording Phase**: The app immediately captures 15 seconds of audio from the background.
3. **Alerting Phase**: All saved contacts receive an urgent message saying "I AM IN DANGER" along with a live location link.
4. **Evidence Phase**: The system automatically uploads the audio and sends a follow-up link to contacts to listen to what happened.

---

## 📂 6. Folder Knowledge
- **Backend Folder**: Handles the logic, emails, and database.
- **Frontend Folder**: Contains the user screens and wait-for-trigger engine.
- **Uploads Folder**: Stores the audio evidence files.
