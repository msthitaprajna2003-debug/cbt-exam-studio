# CBT Exam Studio

**Created by M Sthitaprajna**

**CBT Exam Studio** is an offline-ready web and Android application that turns static MCQ sample papers—either pasted text or multi-page PDFs—into an interactive Computer-Based Test (CBT) experience, complete with per-question time tracking, accuracy analytics, and tiered performance feedback.

---

## Key Features

### Paper Import & Test Setup
* **PDF Upload & Text Paste:** Paste MCQ text directly or upload multi-page PDFs parsed client-side using PDF.js—no files leave the device.
* **Built-in Sample Paper:** Load a 10-question sample paper instantly to test the interface.
* **Preview & Edit Modal:** Inspect and fix parsed questions and answer keys before starting the exam.
* **Configurable Exam Settings:** Set a custom test name, exam duration, and marking scheme (`+1 / 0` or `+4 / -1`).

### CBT Exam Interface
* **Live Timers:** Tracks both the overall exam countdown and elapsed time per question, pausing and resuming accurately when revisiting questions.
* **Standard Exam Controls:** Clickable option cards with `Previous`, `Clear Response`, `Mark for Review & Next`, and `Save & Next` actions.
* **Question Palette:** Color-coded status grid with a collapsible mobile drawer, plus Left/Right arrow keyboard navigation on desktop.

### Detailed Test Report & Feedback
* **KPI Summary Cards:** Displays Percentage Correct, Accuracy, Total Score, Total Time, and Average Time per question.
* **Visual Breakdowns:** Includes a color-coded per-question time bar chart and a stacked attempt-breakdown bar.
* **Expandable Analysis Table:** Review every question alongside your chosen answer, correct answer, status, and exact time spent.
* **Quick Actions:** Jump straight back in with **Retake Test** or start over with **Import New Paper**.

| Performance Tier | Score Threshold |
| :--- | :--- |
| **Topper** | ≥ 90% |
| **Best** | 75% – 89% |
| **Better** | 55% – 74% |
| **Good** | < 55% |

### Offline & Android Support
* **Local Asset Bundling:** Runs offline with no runtime CDN calls—PDF.js and compiled Tailwind CSS v4 are bundled locally inside `www/vendor/`.
* **Native Mobile Polish:** Configured with `viewport-fit=cover` safe-area inset padding (for notches, status bars, and gesture navigation) and a hardware/gesture Back button confirmation prompt via `@capacitor/app`.

---

## How to Use

1. **Import a Paper:** Paste your MCQ questions with answers, upload a PDF sample paper, or load the built-in sample paper.
2. **Configure & Verify:** Choose the test name, timer, and marking scheme, then check parsed questions in the preview modal.
3. **Take the Test:** Answer, skip, or mark questions for review while tracking your time through the question palette.
4. **Analyze Results:** Submit the exam to inspect your performance tier, time chart, accuracy metrics, and question-by-question breakdown.

---

## Tech Stack

* **Frontend:** HTML5, CSS3, Vanilla JavaScript
* **Styling:** Tailwind CSS v4 (`@tailwindcss/cli`, compiled locally)
* **PDF Parsing:** PDF.js (`pdfjs-dist@3.11.174`, client-side Web Worker)
* **Android Packaging:** Capacitor (`@capacitor/cli`, `@capacitor/core`, `@capacitor/android`, `@capacitor/app`) & Android Studio

All PDF extraction, question parsing, exam state, and report generation happen locally inside the browser or Android WebView. No external servers, accounts, or active internet connection are required to take tests.

---

## Author

**Created by M Sthitaprajna**
<img width="591" height="1280" alt="photo_1_2026-12-23_03-29-39" src="https://github.com/user-attachments/assets/e34b02d8-41e6-40b9-8ec2-02b05573ae25" />
<img width="591" height="1280" alt="photo_6_2026-12-23_03-29-39" src="https://github.com/user-attachments/assets/ff3ad77d-71fc-4768-ab36-f42f6e199d4e" />
<img width="591" height="1280" alt="photo_5_2026-12-23_03-29-39" src="https://github.com/user-attachments/assets/21449252-d08d-44a2-81b5-a9dcaf9c56ca" />
<img width="591" height="1280" alt="photo_4_2026-12-23_03-29-39" src="https://github.com/user-attachments/assets/b5ead61e-d1ce-4a24-bbfa-301bbff67ad0" />
<img width="591" height="1280" alt="photo_3_2026-12-23_03-29-39" src="https://github.com/user-attachments/assets/2f5ee95b-e475-4efb-9cc4-f512d5ca9e2d" />
<img width="591" height="1280" alt="photo_2_2026-12-23_03-29-39" src="https://github.com/user-attachments/assets/aef2f57c-1f58-4481-90e9-f45a458add12" />
