# 🏠 PG Booking – Smart PG Accommodation Marketplace

\<p align="center">   \<img src="[https://img.shields.io/badge/Platform-Android-green?style=for-the-badge&logo=android](https://img.shields.io/badge/Platform-Android-green?style=for-the-badge\&logo=android)" />   \<img src="[https://img.shields.io/badge/Language-Kotlin-purple?style=for-the-badge&logo=kotlin](https://img.shields.io/badge/Language-Kotlin-purple?style=for-the-badge\&logo=kotlin)" />   \<img src="[https://img.shields.io/badge/UI-Jetpack%20Compose-blue?style=for-the-badge](https://img.shields.io/badge/UI-Jetpack%20Compose-blue?style=for-the-badge)" />   \<img src="[https://img.shields.io/badge/Backend-Firebase-orange?style=for-the-badge&logo=firebase](https://img.shields.io/badge/Backend-Firebase-orange?style=for-the-badge\&logo=firebase)" /> \</p>

\<p align="center">   \<b>Find Your Space. Book Your Stay. Live Better.\</b> \</p>

\<p align="center">
&#x20; A modern Android application designed to simplify the process of discovering, managing and booking Paying Guest (PG) accommodations.
\</p>

\<p align="center">
&#x20; \<a href="[https://github.com/areenphadtare/PG_booking](https://github.com/areenphadtare/PG_booking)">Repository\</a> •
&#x20; \<a href="#-features">Features\</a> •
&#x20; \<a href="#-installation--setup">Installation\</a> •
&#x20; \<a href="#-architecture">Architecture\</a>
\</p>

---

## 📌 About The Project

**PG Booking** is a native Android marketplace that connects people searching for accommodation with PG property owners through a single platform.

Finding reliable accommodation can be time-consuming, especially for students and working professionals moving to a new city. This application aims to make the process easier through property discovery, transparent booking workflows, inventory management and role-based access.

The platform provides three primary interfaces:

- **Tenant:** Discover properties, explore rooms, reserve beds and manage bookings.
- **Property Owner:** List properties, manage rooms and beds, handle booking requests and track earnings.
- **Administrator:** Verify owners, approve property listings and manage platform operations.

The application is developed using Kotlin, Jetpack Compose, Firebase Authentication and Cloud Firestore.

## ✨ Features

### 👤 1. Tenant Module

- Google Sign-In using Firebase Authentication.
- Explore approved PG accommodations.
- Filter properties by city and accommodation type.
- Browse property details, amenities, photos and reviews.
- Save favourite properties.
- Book beds through instant booking or owner approval.
- Time-limited bed reservations.
- Checkout and payment workflow.
- Booking history and cancellation.
- Rate and review properties.
- In-app notifications.

### 🏢 2. Property Owner Module

- Create and manage owner profiles.
- Submit owner details for verification.
- Add and manage PG properties.
- Create rooms with single, twin and triple-sharing options.
- Automatically generate beds based on room configuration.
- Track bed availability and status.
- Approve or reject booking requests.
- Monitor earnings and platform commissions.
- Request payouts.

### 🛡️ 3. Administrator Module

- Verify property owners.
- Approve, reject or suspend property listings.
- Review bookings and payment records.
- Manage payout requests.
- Configure platform commission percentage.
- Configure reservation hold duration.
- Seed demo property listings for testing.

### 📱 4. User Experience

- Modern Material 3 interface.
- Jetpack Compose UI components.
- Responsive layouts for different screen sizes.
- Bottom navigation on mobile devices.
- Navigation rail on wider screens.
- Role-based navigation and dashboards.

---

## 🛠️ Technology Stack

| Category                | Technologies                       |
| ----------------------- | ---------------------------------- |
| Programming Language    | Kotlin                             |
| UI Framework            | Jetpack Compose                    |
| Design System           | Material 3                         |
| Architecture            | MVVM                               |
| Navigation              | Navigation Compose                 |
| Backend                 | Firebase                           |
| Authentication          | Firebase Authentication            |
| Database                | Cloud Firestore                    |
| Image Loading           | Coil                               |
| Asynchronous Operations | Kotlin Coroutines                  |
| State Management        | StateFlow                          |
| Dependency Management   | Gradle Kotlin DSL, Version Catalog |
| Dependency Processing   | KSP                                |
| Testing                 | JUnit, Robolectric, Espresso       |
| Security Testing        | Firebase Rules Unit Testing        |

---

## 🏗️ Architecture

The application follows the **Model-View-ViewModel (MVVM)** architecture with repository-based data management.

```text
                 PG BOOKING APP
                       |
          +------------+------------+
          |            |            |
        Tenant       Owner         Admin
          |            |            |
          +------------+------------+
                       |
                 UI Layer
              Jetpack Compose
                       |
                 ViewModel
              StateFlow / UiState
                       |
                Repository Layer
                       |
          +------------+------------+
          |                         |
    Firebase Auth              Firestore
          |                         |
          +------------+------------+
                       |
                  Cloud Backend
```

### Project Structure

```text
PG_booking/
│
├── app/
│   └── src/
│       ├── main/
│       │   ├── java/com/example/
│       │   │   ├── MainActivity.kt
│       │   │   │
│       │   │   ├── data/
│       │   │   │   ├── model/
│       │   │   │   └── repository/
│       │   │   │
│       │   │   └── ui/
│       │   │       ├── auth/
│       │   │       ├── tenant/
│       │   │       ├── owner/
│       │   │       ├── admin/
│       │   │       ├── shared/
│       │   │       ├── theme/
│       │   │       └── viewmodel/
│       │   │
│       │   └── res/
│       │
│       ├── test/
│       └── androidTest/
│
├── gradle/
│   └── libs.versions.toml
│
├── firestore.rules
├── firestore.test.js
├── firebase.json
├── firebase-blueprint.json
├── .env.example
├── build.gradle.kts
└── README.md
```

---

## 🔄 Booking Workflow

The application supports two booking approaches:

**1. Instant Booking**

Tenant selects an available bed → Reservation is created → Payment is completed → Booking is confirmed.

**2. Owner Approval Booking**

Tenant submits booking request → Owner reviews request → Owner approves or rejects → Tenant completes payment → Booking is confirmed.

### Booking Status Lifecycle

| Status                      | Description                             |
| --------------------------- | --------------------------------------- |
| `PENDING_APPROVAL`          | Waiting for owner approval              |
| `APPROVED_AWAITING_PAYMENT` | Owner approved the booking              |
| `AWAITING_PAYMENT`          | Payment is pending                      |
| `CONFIRMED`                 | Payment completed and booking confirmed |
| `REJECTED`                  | Booking rejected by owner               |
| `CANCELLED`                 | Booking cancelled                       |
| `EXPIRED`                   | Reservation hold period expired         |

**Default Configuration:**

- Reservation hold time: 15 minutes.
- Platform commission: 10%.

Both settings can be configured through the Admin module.

---

## 🗄️ Database Design

The application uses Firebase Cloud Firestore.

### Main Collections

| Collection          | Purpose                         |
| ------------------- | ------------------------------- |
| `users`             | Tenant and user information     |
| `ownerProfiles`     | Property owner details          |
| `admins`            | Administrator access            |
| `properties`        | PG property information         |
| `rooms`             | Room configurations             |
| `beds`              | Individual bed inventory        |
| `bookings`          | Booking transactions            |
| `payments`          | Payment records                 |
| `commissionRecords` | Platform commission information |
| `payoutRecords`     | Owner payout requests           |
| `notifications`     | Application notifications       |
| `platformConfig`    | Platform settings               |

Additional subcollections include favourites, reviews, rooms and beds.

---

## 🔐 Security Implementation

Security is an important part of the application.

Implemented security features include:

- Firebase Authentication.
- Role-based access control.
- Firestore security rules.
- Default-deny database access.
- Field-level validation.
- Restricted booking state transitions.
- Protection against unauthorized booking modifications.
- Admin-only operations for sensitive platform settings.

### Firestore Rules Testing

The project includes Firebase Rules Unit Testing.

Run the following commands:

```bash
npm install --save-dev @firebase/rules-unit-testing firebase-tools

npx firebase emulators:exec --only firestore "node --test firestore.test.js"
```

---

## 🚀 Installation & Setup

### Prerequisites

Before running the application, install:

- Android Studio.
- Android SDK 36.
- JDK 11 or later.
- Firebase account.
- Node.js (required for Firestore rules testing).

### Step 1: Clone Repository

```bash
git clone https://github.com/areenphadtare/PG_booking.git

cd PG_booking
```

### Step 2: Firebase Configuration

1. Create a Firebase project.
2. Register an Android application.
3. Use the package name:

```text
com.aistudio.pgbooking.vktmrx
```

4. Download `google-services.json`.
5. Place the file inside the `app/` directory.
6. Enable Google Authentication.
7. Create a Cloud Firestore database.
8. Configure SHA-1 and SHA-256 fingerprints for Google Sign-In.

### Step 3: Environment Configuration

Copy the example environment file:

```bash
cp .env.example .env
```

Add your Gemini API key only if you use the corresponding Gemini functionality.

Never commit API keys or Firebase credentials to GitHub.

### Step 4: Deploy Firestore Rules

```bash
firebase deploy --only firestore:rules
```

### Step 5: Build the Application

```bash
./gradlew assembleDebug
```

### Step 6: Run the Application

```bash
./gradlew installDebug
```

Alternatively, open the project in Android Studio and run it using an Android emulator or physical device.

---

## 🧪 Testing

The project supports multiple testing approaches.

```bash
# Unit and Robolectric tests
./gradlew test

# Instrumented Android tests
./gradlew connectedAndroidTest

# Firestore security rules tests
npx firebase emulators:exec --only firestore "node --test firestore.test.js"
```

---

## 📊 GitHub Project Statistics

\<p align="center">   \<img src="[https://img.shields.io/github/stars/areenphadtare/PG_booking?style=for-the-badge&logo=github&label=Stars](https://img.shields.io/github/stars/areenphadtare/PG_booking?style=for-the-badge\&logo=github\&label=Stars)" />   \<img src="[https://img.shields.io/github/forks/areenphadtare/PG_booking?style=for-the-badge&logo=github&label=Forks](https://img.shields.io/github/forks/areenphadtare/PG_booking?style=for-the-badge\&logo=github\&label=Forks)" />   \<img src="[https://img.shields.io/github/issues/areenphadtare/PG_booking?style=for-the-badge&logo=github&label=Issues](https://img.shields.io/github/issues/areenphadtare/PG_booking?style=for-the-badge\&logo=github\&label=Issues)" /> \</p>

\<p align="center">   \<img src="[https://github-readme-stats.vercel.app/api/top-langs/?username=areenphadtare&repo=PG_booking&layout=compact&theme=tokyonight](https://github-readme-stats.vercel.app/api/top-langs/?username=areenphadtare\&repo=PG_booking\&layout=compact\&theme=tokyonight)" alt="Top Languages" /> \</p>

\<p align="center">
&#x20; \<img src="[https://komarev.com/ghpvc/?username=areenphadtare&label=Repository%20Visitors&color=blue&style=flat](https://komarev.com/ghpvc/?username=areenphadtare\&label=Repository%20Visitors\&color=blue\&style=flat)" alt="Profile views" />
\</p>

---

## 🛣️ Future Improvements

The following are potential enhancements for future versions:

- [ ] Integrate a live payment gateway with secure server-side verification.
- [ ] Enable property owners to upload property images.
- [ ] Add location-based property discovery.
- [ ] Integrate Google Maps.
- [ ] Add advanced search and recommendation functionality.
- [ ] Introduce real-time chat between tenants and property owners.
- [ ] Improve booking analytics and reporting.
- [ ] Add push notification support.
- [ ] Enhance automated testing and CI/CD.

---

## ⚠️ Current Limitations

- Payments currently operate in test mode; no live payment gateway is connected.
- Property images currently use bundled preset drawables rather than user uploads.
- Some dependencies listed in the version catalog are not enabled in the application module.

---

## 🤝 Contributing

Contributions, suggestions and improvements are welcome!

1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Run the available tests.
5. Submit a Pull Request.

---

## 👨‍💻 Developer

**Areen Phadtare**

- GitHub: [@areenphadtare](https://github.com/areenphadtare)
- Project: [PG Booking](https://github.com/areenphadtare/PG_booking)

If you find this project useful, consider giving it a ⭐ on GitHub.

---

\<p align="center">
&#x20; \<b>Built with ❤️ using Kotlin, Jetpack Compose and Firebase.\</b>
\</p>
