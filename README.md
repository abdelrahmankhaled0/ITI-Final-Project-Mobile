<div align="center">

<img src="docs/banner.png" alt="Taborq — book your turn and watch the queue move live" width="100%" />

<br />

![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)
![Firebase](https://img.shields.io/badge/Firestore-real--time-FFCA28?logo=firebase&logoColor=black)
![Gemini](https://img.shields.io/badge/AI-Gemini%202.5%20Flash-8E75B2?logo=googlegemini&logoColor=white)
![Node.js](https://img.shields.io/badge/backend-Node.js%20%2B%20Express-339933?logo=nodedotjs&logoColor=white)
![ITI](https://img.shields.io/badge/ITI-final%20project-2F6F6D)

**A real-time queue management app for clinics and beauty centers.**
Book your turn from your phone, see how many people are ahead of you, and get notified when your turn is getting close.

[Case study](https://abdelrahman-khaled-dev.vercel.app/taborq) ·
[Features](#-features) ·
[Screenshots](#-screenshots) ·
[How it works](#-how-it-works) ·
[Getting started](#-getting-started)

</div>

---

## ✨ Features

| | Feature | Details |
|:--:|---|---|
| ⚡ | **Live queue** | Firestore snapshots push every queue change to the app instantly — no refresh. |
| 🔒 | **Safe booking** | Ticket numbers are issued inside a Firestore **transaction**, so two people booking at the same second never get the same number. A second pending ticket for the same service is blocked. |
| ⏱️ | **Wait estimate** | `people ahead = your ticket − now serving` and `wait = people ahead × average service time`, recalculated on every update. |
| 🔔 | **Notifications** | A local notification every time your turn moves, FCM push messages, and an in-app notifications screen. |
| 🤖 | **AI assistant** | Chat by **text, voice note or image**. The backend answers with Gemini 2.5 Flash, grounded on live businesses, services and your own tickets, and remembers the conversation. |
| 👤 | **Accounts** | Email and Google sign-in, email verification, password reset and change, and a profile with your recent bookings. |
| 🌗 | **Themes** | Light and dark mode. |

## 📱 Screenshots

<div align="center">

| Home | Business details | Services |
|:--:|:--:|:--:|
| <img src="docs/screenshots/taborq_0.webp" width="220" alt="Home: search, categories and nearby places with their wait time" /> | <img src="docs/screenshots/taborq_1.webp" width="220" alt="Business details: rating, distance, wait time and services" /> | <img src="docs/screenshots/taborq_2.webp" width="220" alt="Services: each with its own queue and a Book Now button" /> |
| **Service details** | **Booking confirmed** | **Live queue updates** |
| <img src="docs/screenshots/taborq_3.webp" width="220" alt="Service details: average wait and treatments" /> | <img src="docs/screenshots/taborq_4.webp" width="220" alt="Booking confirmation with ticket number and people ahead" /> | <img src="docs/screenshots/taborq_5.webp" width="220" alt="Queue update notifications with the expected time" /> |

</div>

## ⚙️ How it works

```mermaid
sequenceDiagram
    actor U as Visitor
    participant A as Taborq app
    participant F as Cloud Firestore
    participant B as Assistant API (Node.js)
    participant G as Gemini 2.5 Flash

    U->>A: Book a service
    A->>F: transaction: lastGeneratedTicket + 1, create ticket
    F-->>A: ticket #Q-28
    A->>F: listen to the service (currentTicket)
    F-->>A: now serving Q-21
    A-->>U: 7 people ahead · ~1 h 10 m · notification
    U->>A: "Which clinic has the shortest wait?" (text / voice / image)
    A->>B: POST /api/chat
    B->>F: read businesses, services, user's tickets
    B->>G: prompt + live data + chat history
    G-->>B: answer
    B-->>A: reply
```

**Data model (Firestore)**

```text
businesses/{businessId}
  └── services/{serviceId}
Queues/{businessId}/services/{serviceId}        lastGeneratedTicket · currentTicket · avgServiceTime
  └── tickets/{ticketId}                        ticketNumber · status · userId · bookingTime
users/{uid}
```

## 🧱 Tech stack

| Area | Tools |
|---|---|
| App | Flutter, Dart, Cubit (flutter_bloc), go_router |
| Data | Cloud Firestore (snapshots + transactions), Firebase Auth, Google Sign-In |
| Notifications | Firebase Cloud Messaging, flutter_local_notifications |
| AI assistant | Node.js, Express, multer, Gemini 2.5 Flash (`@google/generative-ai`), firebase-admin |
| Media | image_picker, record (voice notes), ImgBB for profile photos |

```text
lib/
├── core/            routes, theme, local + remote services (notifications, location)
└── features/
    ├── welcome/             splash + onboarding
    ├── auth/                login, register, Google sign-in, verify email, reset password
    ├── home/                categories, search, nearby businesses
    ├── business_datails/    business page and its services
    ├── subService_details/  service details
    ├── booking/             transaction booking + live queue listener
    ├── booking_view/        your tickets
    ├── notifications/       in-app notifications
    ├── chatbot/             AI assistant (text, voice, image)
    └── profile/             profile, photo, recent bookings
taborq-backend/      Express API for the assistant
```

## 🚀 Getting started

### 1. App
```bash
git clone https://github.com/abdelrahmankhaled0/ITI-Final-Project-Mobile.git
cd ITI-Final-Project-Mobile
cp .env.example .env        # then put your ImgBB key in .env
flutter pub get
flutter run
```
Firebase is configured through `lib/firebase_options.dart` and `android/app/google-services.json`. To use your own Firebase project, run `flutterfire configure`.

### 2. Assistant backend (optional)
```bash
cd taborq-backend
npm install
# add serviceAccountKey.json (Firebase Admin) and a .env with:
#   GEMINI_API_KEY=your_key
#   PORT=5000
node index.js
```
The app calls `http://10.0.2.2:5000/api/chat`, which reaches your computer from the Android emulator. On a real device, replace it with your machine's IP.

## 🎓 About

Built as the final project of the **ITI Front-End & Cross-Platform Mobile Development** track.

**Abdelrahman Khaled** — Flutter Developer ·
[Portfolio](https://abdelrahman-khaled-dev.vercel.app) ·
[LinkedIn](https://www.linkedin.com/in/3bdelra7man-khaled) ·
[GitHub](https://github.com/abdelrahmankhaled0)
