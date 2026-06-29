# Tamil-English Language Learning App — Educational Platform

A comprehensive and gamified language education application built using Flutter as part of the **CodeAlpha Flutter Development Internship (Task 4)**. This app enables English speakers to study Tamil (and vice-versa) through structured lessons, audio voice guides, quizzes, daily login streaks, and cloud synchronization.

---

## 📸 Core Features

1. **Structured Level Curriculum**:
   - **4 Learning Levels**: *Beginner, Elementary, Intermediate, and Advanced*.
   - Topics include Greetings, Numbers, Family, Food, Daily Routines, Verbs, Conversations, and Idioms.
   - Levels unlock progressively: users must achieve an **80%+ completion score** on current level lessons to unlock the next.
2. **Audio-Guided Word Cards**:
   - Displays translations, pronunciation guides (transliterations), and full example sentences in both English and Tamil.
   - **Text-to-Speech (TTS)**: Built-in voice guides using native TTS engines (`flutter_tts`) configured at an educational pace (slow speech rates) for perfect accent learning.
3. **Interactive Quizzing Modules**:
   - Randomized 10-question tests with three distinct question formats:
     - **Multiple-Choice Questions** (MCQs)
     - **Fill-in-the-Blank** exercises
     - **True/False** cards
4. **Gamified Streak & XP System**:
   - **Daily Login Streaks**: Tracks current streaks and longest streaks using local timestamps.
   - **XP points**: Rewards users with experience points (XP) upon completing flashcards and quizzes, displaying indicators on the home screen.
5. **Progress Rings & Badges**:
   - Visual progress gauges representing cards studied vs. learned, alongside earned milestone badges.

---

## 🛠️ Tech Stack & Dependencies

- **Framework**: Flutter (Dart) with `Material 3` aesthetics.
- **State Management**: `Provider` architecture with controllers separating views.
- **Local Relational DB**: `sqflite` (managing multiple tables: lessons, word cards, quiz questions, user progress, streaks).
- **Cloud Backend**: Firebase Firestore for cloud progress backup.
- **Authentication**: Firebase Anonymous Auth to track progress profiles securely per device.
- **Voice System**: `flutter_tts` (configured for regional language engines).
- **Animations**: `flutter_animate` (sleek UI fades, lists slides, and completion effects).

---

## 🗄️ Database Architecture

The SQLite database (`learning.db`) operates with 5 primary tables:

1. **`lessons`**: Core syllabus directory filtered by levels and unlocked flags.
2. **`word_cards`**: Individual vocabulary items tied to lessons containing transliteration guides and example sentences.
3. **`quiz_questions`**: Questions map with options and answer validations.
4. **`user_progress`**: Tracks lesson-specific statistics (cards seen, learned, best scores, completion status).
5. **`daily_streak`**: Tracks login records, streaks, levels, and total XP metrics.

---

## 🔄 Cloud Synchronization Logic

- On launching the application, the app checks connectivity via `connectivity_plus`.
- If connected, it pushes SQLite progress logs to `users/{uid}/progress/{lessonId}` and profile telemetry (streak, XP, current level) to `users/{uid}/profile/data`.
- Pushed records are updated locally to `is_synced = 1`. If offline, the app runs entirely locally from SQLite and updates silently upon the next reconnection.

---

## ⚙️ Setup & Installation Instructions

### 1. Firebase Project Configuration
1. Register a project in the [Firebase Console](https://console.firebase.google.com).
2. Add an Android/iOS app with your bundle ID.
3. Place `google-services.json` inside the `android/app/` folder.
4. Enable **Firestore Database** and **Anonymous Authentication** in the Firebase settings.

### 2. Configure Text-To-Speech (TTS)
Make sure your Android device/emulator has the Google Speech Services engine installed with **Tamil (ta-IN)** voice files downloaded under Settings > Language & Input > Text-to-Speech output.

### 3. Build & Run
```bash
cd language_learning_app
flutter pub get
flutter run
```

---

## 🏷️ Keywords & Tags
`#Flutter` `#Dart` `#SQLite` `#Firebase` `#EdTech` `#TextToSpeech` `#Gamification` `#StateManagement` `#Provider` `#TamilLearning` `#DailyStreaks` `#MobileEducation`
