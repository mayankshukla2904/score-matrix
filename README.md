# Score Matrix
**An Intelligent Assistant for the Modern Educator**

![Platform](https://img.shields.io/badge/platform-Android-green)
![Language](https://img.shields.io/badge/language-Kotlin-blue)
![License](https://img.shields.io/badge/license-Custom-lightgrey)
![Status](https://img.shields.io/badge/status-Alpha-orange)

---

## Executive Summary

**Score Matrix** is an AI-powered Android app designed to ease the daily academic workload of teachers. Built with care and real classroom empathy, the app automates key tasks like answer sheet evaluation, assignment creation, lesson planning, and student management—giving teachers more time and mental space to do what they love: teach.

---

## Problem Landscape

Despite technological advances, most teachers are still stuck with:

- Hours spent correcting answer sheets manually
- Repetitive, one-size-fits-all assignment creation
- Lack of structured, week-wise lesson planning
- Student records scattered across spreadsheets or paper
- No automation aligned with Bloom’s Taxonomy or differentiated instruction

These gaps affect teaching quality, time efficiency, and overall consistency.

---

## What Score Matrix Solves

Score Matrix brings everything under one roof:

- AI-based Answer Evaluation using Gemini + custom grading weights
- Assignment Generator based on Bloom’s levels, topic, and difficulty
- Lesson Planner with week-wise breakdown and learning objectives
- Student Directory with offline access and live search
- Document Scanner for multi-page PDF creation (via ML Kit)

---

## Feature Overview

| Module                 | Description                                                                 |
|------------------------|-----------------------------------------------------------------------------|
| Answer Evaluation      | Upload question & answer PDFs, set custom grading weights, get AI feedback. |
| Assignment Creator     | Create assignments by topic, format, Bloom level, difficulty — includes key. |
| Lesson Planner         | Generate weekly lesson structures with pedagogy hints and time allocation.  |
| Student Directory      | Manage names, roll numbers, emails with fast search and persistence.        |
| Doc Scanner            | Use your camera to scan pages into one PDF, seamlessly linked to workflows. |

---

## Technical Architecture

| Layer              | Tech Stack                                          |
|-------------------|-----------------------------------------------------|
| UI Toolkit         | Jetpack Compose (Material 3)                        |
| State Management   | ViewModel, StateFlow, mutableStateOf                |
| AI Engine          | Google Gemini (GenerativeModel API - 1.5 Flash)    |
| Evaluation Logic   | Custom scoring + Gemini-based RAG system           |
| Scanner            | ML Kit Document Scanner                             |
| Architecture       | MVVM (Model-View-ViewModel)                         |
| Language           | Kotlin                                              |

---

## How the App Works

### 1. AI-Powered Evaluation
Upload scanned PDFs of question and answer sheets. Adjust sliders for correctness, coherence, presentation. The AI scores answers and returns feedback in clean markdown.

### 2. Assignment Generation
Choose a topic, number of questions, format, Bloom’s level, and difficulty. Get a ready-to-use assignment with answer key.

### 3. Smart Lesson Planning
Select a subject and topics, define total hours if needed. The app creates a structured weekly teaching roadmap.

### 4. Student Management
Add, edit, or delete student records. Works fully offline. Search in real time by name or roll number.

### 5. Document Capture
Scan physical handwritten/printed pages. Save them into PDFs with high-accuracy OCR using ML Kit.

---

## Design and UX Principles

- Clean, minimal UI using Material 3 design
- Responsive layout with scaffolded top bars and navigation
- Feedback-driven interface (toast alerts, validation, loaders)
- Offline-first student database for privacy and reliability

---

## Limitations

- API key is currently hardcoded — should use secure proxy or encrypted vault
- No login system yet — multi-user support planned
- No cloud sync — all data stored locally
- Test Management feature coming soon

---

## Setup Instructions

### Prerequisites
- Android Studio Giraffe or newer
- Device or emulator running Android API 28+

### Steps
```bash
git clone https://github.com/Pulkit-10-0/Score-Matrix-Mobile-App.git
```
Then open the project in Android Studio and add your Gemini API key in:
- AssignmentViewModel.kt → callGemini()
- LessonPlanScreen.kt → generateLessonPlan()

Build and run the project.

---

## Roadmap

- Secure API key handling with encrypted token storage
- Firebase/Google Sign-In integration
- Cloud-based student data sync
- Data dashboards and grading trend visualization
- Web/iOS support via Kotlin Multiplatform

---

## Achievements

- Selected among Top 105 Global Teams in the Google Solution Challenge 2024 (out of 3,700+ entries and 64,000+ participants)

---

## Demo Video

[![Watch Demo](https://img.youtube.com/vi/ZGU5FUgzceo/0.jpg)](https://www.youtube.com/watch?v=ZGU5FUgzceo)

---

## License

This project is released under a custom license. See `LICENSE` file for details.

---

## Contact
**Pulkit Kapur**  
Lead Developer, Score Matrix  
Email: pulkitkapur100@gmail.com  
