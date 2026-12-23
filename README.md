# CodeRank

**Prepare smarter. Practice with purpose. Improve every day.**

CodeRank is a Flutter-based NEET preparation application designed to help students practise consistently, strengthen weak chapters, and understand their learning progress.

It brings together subject-wise question practice, mock examinations, daily challenges, diagnostic assessments, and performance insights in one mobile learning experience.

Built with **Flutter and Dart**, CodeRank focuses on making NEET preparation more structured, measurable, and accessible.

---

## App Screenshots

Explore the CodeRank interface through screenshots captured directly from a physical Android device.

<p align="center">
  <img src="screenshots/home.png" width="180" alt="CodeRank home dashboard" />
  <img src="screenshots/practice.png" width="180" alt="CodeRank practice configuration" />
  <img src="screenshots/question.png" width="180" alt="CodeRank question interface" />
  <img src="screenshots/biology.png" width="180" alt="CodeRank Biology subject page" />
</p>

<p align="center">
  <sub>Home Dashboard · Practice Setup · Question Interface · Subject-wise Learning</sub>
</p>

---

## Features

### 1. Focused Question Practice

Practise Physics, Chemistry, and Biology with configurable sessions.

- Choose the number of questions in a practice session.
- Switch between mixed and subject-wise practice.
- Select difficulty levels such as Easy, Adaptive, and Hard.
- Practise using general question sets or NEET previous-year questions.
- Configure session timing.
- Review explanations and common misconceptions after answering.

### 2. Mock Examinations

Prepare for the NEET examination with structured test sessions.

| Test Mode | Questions | Duration |
|---|---:|---:|
| Full-Length Mock Test | 180 | 3 hours |
| Quick Mock Test | 45 | 2 hours |

Mock examination flows are designed to help students practise under time constraints and review their performance after completing an assessment.

### 3. Daily Challenge and Consistency

Build a regular practice habit through daily question challenges.

- A daily set of 10 questions.
- Timed question flow.
- Completion rewards.
- Practice-based streak tracking.

### 4. Diagnostic and Adaptive Practice

Identify knowledge gaps and direct practice towards areas that need improvement.

- Chapter-coverage diagnostic assessments.
- Chapter- and topic-level question selection.
- Weak-area tracking based on practice performance.
- Recommendation logic for daily practice, diagnostics, weak chapters, mistake review, and revision sessions.

### 5. Performance Insights

Understand progress beyond simply counting attempted questions.

- Subject-wise mastery and accuracy trends.
- Weekly focus areas.
- Practice history and recent sessions.
- Time-pacing feedback.
- Mock-test score projections with visible uncertainty and attempt thresholds.

### 6. Progress and Account Management

A learning experience with progression and personalisation.

- XP and tier progression.
- Profile customisation and avatars.
- Google Sign-In.
- Email and password authentication.
- Light, dark, and system theme options.
- Account deletion flow.

---

## Technology Stack

CodeRank uses the Flutter ecosystem alongside Firebase services and local device storage.

| Category | Technology |
|---|---|
| Application Framework | Flutter |
| Programming Language | Dart |
| Authentication | Firebase Authentication |
| Google Authentication | Google Sign-In |
| Server-side Account Deletion | Firebase Cloud Functions |
| Local Preferences | SharedPreferences |
| Backend Package | Cloud Firestore |
| Vector Graphics | flutter_svg |
| Typography | Nunito and Inter |
| Unit and Widget Testing | flutter_test |
| Static Analysis | flutter_lints |
| Build Configuration | Flutter and Android Gradle tooling |

### Backend and Data Architecture

CodeRank uses Firebase Authentication for account-related functionality and Firebase Cloud Functions for the account-deletion workflow.

Local preferences and practice-related information should not be assumed to be synchronised across devices.

Although the Cloud Firestore package is included in the project, a production Firestore-backed cross-user ranking system is not currently enabled. Ranking-related interfaces are gated rather than presenting fabricated global rankings.

---

## Project Structure

The project follows a feature-oriented Flutter structure, separating application-level components, shared services, reusable widgets, and individual learning features.

```text
coderank/
│
├── android/
│
├── assets/
│   ├── branding/
│   ├── fonts/
│   ├── onboarding/
│   ├── icons/
│   ├── practice/
│   │   └── diagrams/
│   └── avatars/
│
├── lib/
│   ├── main.dart
│   │
│   ├── app/
│   │   └── # App shell, authentication gate, and theme
│   │
│   ├── core/
│   │   ├── constants/
│   │   └── design/
│   │       └── # Design tokens, colours, typography, and themes
│   │
│   ├── data/
│   │
│   ├── features/
│   │   ├── splash/
│   │   ├── onboarding/
│   │   ├── auth/
│   │   ├── home/
│   │   ├── practice/
│   │   │   └── data/
│   │   │       └── questions.json
│   │   ├── mock_test/
│   │   ├── daily_challenge/
│   │   ├── analytics/
│   │   ├── leaderboard/
│   │   └── profile/
│   │
│   └── shared/
│       ├── services/
│       └── widgets/
│
├── functions/
│   └── # Firebase Cloud Functions
│
├── test/
│   └── # Flutter tests
│
├── tools/
│
├── screenshots/
│   ├── home.png
│   ├── practice.png
│   ├── question.png
│   └── biology.png
│
├── QUESTION_SCHEMA.md
├── CODERANK.md
├── PROGRESS.md
├── pubspec.yaml
└── README.md
```

---

## Getting Started

Follow these steps to set up CodeRank locally.

### Prerequisites

Make sure you have:

- Flutter SDK compatible with the Dart SDK constraint in `pubspec.yaml`.
- Android Studio or another configured Flutter development environment.
- Android SDK and platform tools.
- An Android emulator or physical Android device.
- A Firebase project for authentication and callable Cloud Functions.

Verify your Flutter installation:

```bash
flutter doctor
```

### 1. Clone the Repository

```bash
git clone https://github.com/zayd90953/coderank.git

cd coderank
```

### 2. Install Dependencies

```bash
flutter pub get
```

### 3. Configure Firebase

CodeRank uses Firebase Authentication and a callable Cloud Function for account deletion.

1. Create or select a project in the Firebase Console.
2. Register the Android application using the application ID configured in the Android project (`in.coderank.app`).
3. Download the generated `google-services.json` file.
4. Place it inside `android/app/`.
5. Enable the required Firebase Authentication providers.
6. Configure Google Sign-In SHA fingerprints and OAuth credentials.
7. Configure the Firebase CLI if you intend to deploy the account-deletion Cloud Function.
8. For iOS builds, add the corresponding iOS Firebase configuration and complete the platform-specific setup.

**Security:** Never commit Firebase service-account credentials, private keys, or other sensitive secrets to the repository.

### 4. Run the Application

Connect an Android device or start an emulator, then execute:

```bash
flutter run
```

---

## Development Commands

Useful commands for maintaining and testing the project.

**Run static analysis**

```bash
flutter analyze
```

**Run the Flutter test suite**

```bash
flutter test
```

**Format Dart source files**

```bash
dart format .
```

**Install or refresh dependencies**

```bash
flutter pub get
```

---

## Question-Bank Schema

The question-bank specification is documented in [`QUESTION_SCHEMA.md`](QUESTION_SCHEMA.md).

It defines the structure and expected fields for question-bank entries, including:

- Subject, NCERT class, chapter, and topic.
- Difficulty and Bloom-style cognitive level.
- Question text, four answer options, and correct answer.
- Explanations and common wrong reasoning.
- Optional NEET previous-year tags.
- Expected answer time.
- Diagram references.

All new and updated question-bank entries should follow the documented schema to maintain consistency across the application.

---

## Project Status

CodeRank is under active development.

The codebase includes implementations for core learning and assessment experiences, including question practice, mock-test flows, daily challenges, diagnostics, recommendations, analytics, and account management.

Some capabilities depend on external Firebase configuration or backend infrastructure.

In particular:

- Firebase Authentication requires a correctly configured Firebase project.
- Account deletion requires the corresponding Cloud Function to be deployed.
- A genuine cross-user leaderboard requires Firestore provisioning and appropriate security rules.
- Local practice history should not be interpreted as a synchronised cross-device learning profile.

The project is being developed with an emphasis on reliable functionality, a consistent learning experience, and transparent progress tracking.

---

## Project Documentation

Additional project documentation is available in the repository:

| Document | Description |
|---|---|
| [`CODERANK.md`](CODERANK.md) | Product design contract and development checklist |
| [`PROGRESS.md`](PROGRESS.md) | Implementation notes and known limitations |
| [`QUESTION_SCHEMA.md`](QUESTION_SCHEMA.md) | Question-bank data specification |

---

## Contributing

Contributions, bug reports, suggestions, and focused pull requests are welcome.

Before submitting changes:

1. Keep changes scoped and consistent with the existing feature structure.
2. Format the Dart code using `dart format .`.
3. Run `flutter analyze`.
4. Run `flutter test`.
5. Include clear reproduction steps when reporting bugs.
6. Include screenshots when submitting UI-related changes.

---

## Repository

**GitHub:** [github.com/zayd90953/coderank](https://github.com/zayd90953/coderank)

**Report a Bug or Request a Feature:** [Open an Issue](https://github.com/zayd90953/coderank/issues)

---

<p align="center">
  <strong>CodeRank</strong>
  <br />
  Made to help NEET aspirants practise consistently and improve with clarity.
</p>
