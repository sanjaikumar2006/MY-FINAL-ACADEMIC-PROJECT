# 🎓 Academic AI & Student Success Platform 🚀
This is a comprehensive, centralized university management system designed specifically for **VEL TECH HIGH TECH College**, streamlining academic helpdesk operations and administrative workflows.

---

## 🔥 Key Feature Modules
### 🤖 1. AI Academic Chatbot
- **Context-Aware NLP**: Understands student queries about college admissions, courses, and placements.
- **Support AI**: Features a built-in **Emotion Detection** system providing mental health advice and mood tracking.
- **Voice Intelligence**: Full **Voice-to-Text** (input) and **Text-to-Speech** (replies) integration.
- **Time Intelligence**: Dynamic awareness of current calendar dates and session timings.

### 📷 2. Biometric Attendance Matrix
- **Face Recognition**: Supports high-accuracy **Dlib-based** matching or **OpenCV fallback** for legacy systems.
- **Live Monitoring**: Real-time admin dashboard for tracking student logins.
- **Schedule Aware**: Automatically restricts attendance marking to official timetable windows (e.g., 08:15 AM).

### 💼 3. AI Placement & Career Dashboard
- **ATS Resume Analyzer**: Simulated AI tool providing instant formatting scores, keyword detection, and improvement tips for student resumes (PDF).
- **Mock Interview Simulator**: Dynamic, role-specific technical and behavioral question engine with voice-intake practice.

### 📚 4. Study Materials LMS
- **Digital Library**: Centralized hub where students can browse and download Notes, Assignments, and Question Papers.
- **Admin Postings**: Secure file-upload system for faculty members to distribute resources instantly.

### 📣 5. Campus Hub & Notifications
- **Event Scheduling**: Real-time management of workshops, holiday alerts, and college fests.
- **Categorized Notices**: Visual news marquee with priority-coded alerts (General, Alert, Exam, Assignment).

### 🌓 6. Ultimate UI/UX
- **Cyber-Dark Theme**: Premium aesthetic with glassmorphism and subtle micro-animations.
- **Universal Light/Dark Toggle**: User-selectable themes persistence via `localStorage`.

---

## 🔐 Security Architecture
- **Hashed Authentication**: Admin passwords are cryptographically hashed using **PBKDF2 SHA-256** before database storage.
- **Session Layer**: Role-based access control protecting all administrative routes (Registration, Reports, File Uploads).

---

## 🛠️ Setup & Execution

### 1. Install System Dependencies
Make sure you have Python 3.x installed. `face_recognition` requires CMake and Dlib.
```bash
pip install cmake
pip install -r requirements.txt
```

### 2. Start the Application
```bash
python app.py
```

### 3. Login Credentials (Default)
- **Portal URL**: `/login` (Accessible via footer link)
- **Admin Username**: `admin`
- **Admin Password**: `admin`

---

## 🖥️ Page Routing Matrix
| URL | Purpose | Access |
|-----|---------|--------|
| `/` | AI Chatbot Hub | Public |
| `/attendance` | Mark Biometric Attendance | Student |
| `/placement` | Career Tools (Resume/Mock) | Student |
| `/materials` | Study Resources Repository | Student |
| `/support` | AI Wellbeing & Support | Student |
| `/events` | Campus Hub & Holiday Alerts | Student |
| `/register` | Face Registration Dashboard | Admin |
| `/report` | Attendance Stats & Scheduling | Admin |

---

## 🐍 Tech Stack
- **Backend Core**: Python, Flask, SQLite3
- **Computer Vision**: OpenCV, face_recognition, dlib, NumPy
- **Styling Matrix**: HTML5, CSS3, Vanilla ES6 JavaScript
- **Iconography**: FontAwesome 6

© 2026 Academic AI Ecosystem | **Innovating Education through Intelligence.**
