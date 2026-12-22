CodeRank

Prepare smarter. Practice with purpose. Improve every day.

CodeRank is a Flutter-based NEET preparation app designed to help students build consistency, identify weak chapters, practise with intention, and understand their progress. It combines subject-wise question practice, timed mock tests, daily challenges, diagnostic assessments, and personalised study recommendations in one mobile learning experience.

<p align="center">
  <img src="screenshots/screenshot1.png" alt="CodeRank application screenshot" width="280">
</p><p align="center">
  <strong>Built with Flutter and Dart</strong> · Android-focused NEET preparation experience
</p>---

What CodeRank Offers

Focused Question Practice

- Practise Physics, Chemistry, and Biology.
- Configure question count, difficulty, and time limits.
- Choose goal-based presets such as Quick Revision, Exam Drill, and Deep Dive.
- Review explanations and common misconceptions after answering.

Mock Examinations

- Full-Length Mock Test: 180 questions with a 3-hour exam-style duration.
- Quick Mock Test: 45 questions with a 2-hour duration.
- Review session performance and pacing after completing a test.

Daily Challenge and Consistency

- A daily set of 10 questions.
- Timed question flow and a completion reward.
- Practice-based streak tracking rather than simply opening the app.

Diagnostic and Adaptive Practice

- Chapter-coverage diagnostic assessments.
- Chapter- and topic-level question selection.
- Weak-area tracking based on practice performance.
- Recommendation logic that can direct students to daily practice, diagnostics, weak chapters, mistake review, or a momentum-building session.

Performance Insights

- Subject mastery and accuracy trends.
- Weekly focus areas and practice history.
- Time-pacing feedback to help identify questions that take longer than expected.
- Mock-test score projections with visible uncertainty and attempt thresholds.

Progress and Account Experience

- XP and tier progression.
- Profile customisation and avatars.
- Google Sign-In and email/password authentication through Firebase Authentication.
- Light, dark, and system theme options.
- Self-service account deletion flow.

---

Technology Stack

Area| Technology
App framework| Flutter
Language| Dart
Authentication| Firebase Authentication
Server-side account deletion| Firebase Cloud Functions
Local preferences| SharedPreferences
Vector graphics| flutter_svg
Typography| Bundled Nunito and Inter fonts
Testing| flutter_test
Static analysis| flutter_lints
CI| GitHub Actions

The repository also includes the Cloud Firestore package, but a production Firestore-backed cross-user ranking system is not currently enabled. Ranking-related surfaces are gated rather than presenting fabricated live global rankings. Local progress and practice history should not be mistaken for a synchronised cross-device profile.

---

Project Structure

lib/
├── main.dart
├── app/                 # App shell, authentication gate, and theme
├── core/
│   ├── constants/
│   └── design/          # Design tokens, colours, typography, themes
├── data/                # Question data and data access
├── features/
│   ├── splash/
│   ├── onboarding/
│   ├── auth/
│   ├── home/
│   ├── practice/
│   ├── mock_test/
│   ├── daily_challenge/
│   ├── analytics/
│   ├── leaderboard/
│   └── profile/
└── shared/
    ├── services/        # Authentication and user-preference services
    └── widgets/         # Reusable UI components

functions/               # Firebase Cloud Functions
test/                    # Flutter tests
assets/                  # Branding, fonts, illustrations, diagrams, avatars
screenshots/             # Application screenshots
tools/                   # Project utilities

QUESTION_SCHEMA.md       # Question-bank data specification
CODERANK.md              # Product design contract and development checklist
PROGRESS.md              # Implementation notes and known limitations

---

Getting Started

Prerequisites

- Flutter SDK compatible with the Dart SDK constraint in "pubspec.yaml".
- Android Studio or another configured Flutter development environment.
- Android emulator or physical Android device.
- A Firebase project for authentication and callable Cloud Functions.

Check your local setup:

flutter doctor

1. Clone the Repository

git clone https://github.com/zayd90953/coderank.git
cd coderank

2. Install Dependencies

flutter pub get

3. Configure Firebase

CodeRank uses Firebase Authentication and a callable Cloud Function for account deletion.

1. Create or select a Firebase project.
2. Register the Android app using the application ID configured in the Android project.
3. Add the generated "google-services.json" to "android/app/".
4. Configure the required Google Sign-In SHA fingerprints and OAuth credentials in Firebase.
5. Configure the Firebase CLI for the project and deploy the Cloud Functions in "functions/" if you need the account-deletion flow.
6. If building for iOS, add the corresponding iOS Firebase configuration and complete the platform-specific Firebase setup.

Security: Do not commit Firebase service-account credentials, private keys, or other secrets.

4. Run the App

flutter run

---

Useful Development Commands

Run static analysis:

flutter analyze

Run the Flutter test suite:

flutter test

Format Dart files:

dart format .

---

Question-Bank Schema

The question-bank specification is documented in "QUESTION_SCHEMA.md" (QUESTION_SCHEMA.md).

It describes fields such as:

- Subject, NCERT class, chapter, and topic.
- Difficulty and Bloom-style cognitive level.
- Question text, four options, and correct answer.
- Explanations and common wrong reasoning.
- Optional NEET previous-year tags, expected answer time, and diagram references.

Keep question data consistent with this schema when adding or updating content.

---

Project Status

CodeRank is under active development. Core practice, mock-test, daily-challenge, diagnostic, recommendation, analytics, and account flows are implemented in the codebase.

Some capabilities depend on external Firebase configuration. In particular, a genuine cross-user leaderboard and ranking backend requires Firestore provisioning and security rules. The app intentionally gates ranking claims until that infrastructure is available.

For further development information, see:

- "PROGRESS.md" (PROGRESS.md) — Implementation notes and known limitations.
- "CODERANK.md" (CODERANK.md) — Product design contract and development checklist.
- "QUESTION_SCHEMA.md" (QUESTION_SCHEMA.md) — Question-bank specification.

---

Contributing

Issues, bug reports, and focused pull requests are welcome.

Before submitting changes:

1. Keep changes scoped and consistent with the existing feature structure.
2. Run "dart format .".
3. Run "flutter analyze".
4. Run "flutter test".
5. Include clear reproduction steps for bug reports and screenshots for relevant UI changes.

---

Repository

- Source code: https://github.com/zayd90953/coderank
- Issues: https://github.com/zayd90953/coderank/issues

---

<p align="center">
  Made to help NEET aspirants practise consistently and improve with clarity.
</p>