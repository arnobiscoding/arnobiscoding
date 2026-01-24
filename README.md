# Hi there, I'm Sadman Biazid Arnob! 👋

**Automation Engineer | Problem Solver | Student Tool Builder**

I'm a developer who believes in working smarter, not harder. I build automation tools that do my chores for me, and I create practical SaaS products that solve real student problems. My philosophy: if you have to do something repetitive more than twice, automate it!

## 🚀 About Me

- 🎓 Student at United International University (UIU)
- 🤖 Automation enthusiast - I've automated almost everything from course evaluations to result notifications
- 💰 Built and run [CourseCraft.xyz](https://coursecraft.xyz) - a profitable SaaS with 200+ users and 20+ paid users per trimester
- 🛠️ Python + Selenium wizard for web automation
- 📫 Reach me at: **sadmanbarnob@gmail.com**

## 💻 Tech Stack

### Frontend Development
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Material--UI](https://img.shields.io/badge/Material--UI-0081CB?style=for-the-badge&logo=material-ui&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)

### Backend & Database
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)

### Automation & Web Scraping
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white)
![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-3776AB?style=for-the-badge&logo=python&logoColor=white)

### Tools & Platforms
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=google-cloud&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

---

## 🏆 Flagship Product

### 🎯 [CourseCraft](https://coursecraft.xyz) - Class Scheduler App *(My Inverted Spear of Heaven)*

**A production SaaS that generates conflict-free course schedules for university students**

**📊 Real Impact:**
- 🎓 **200+ active users** each trimester
- 💰 **20+ paid subscribers** generating real revenue
- 🚀 Running in production since June 2025
- ⭐ Students' go-to tool for course registration

**🔥 Technical Achievements:**
- **CSP Solver**: Implemented Constraint Satisfaction Problem algorithm in JavaScript
- **Hard & Soft Constraints**: Support for mandatory rules (no time conflicts) and preferences (early classes, specific faculty)
- **Real-time Validation**: Client-side constraint checking for instant feedback
- **Banana Economy**: Custom virtual currency system for freemium/premium tiers
- **Custom Payment Integration**: Built my own bKash payment system when I couldn't get their official API
- **Smart Caching**: IndexedDB-based versioned cache system for optimal performance
- **Scalable Backend**: Python Flask on Google Cloud Run + Supabase PostgreSQL

**🛠️ Tech Stack:**
- Frontend: React 19, Material-UI, Vite
- Backend: Python Flask (Google Cloud Run)
- Database: Supabase (PostgreSQL)
- Caching: IndexedDB via idb-keyval
- Auth: Supabase Authentication
- Deployment: Vercel (Frontend) + Google Cloud (Backend)

**💡 Why It's Special:**
- Solves a real pain point for students during course registration
- Generates schedules in seconds that would take hours to manually figure out
- Freemium model with premium features (my first profitable side project!)
- Built a complete payment system without official API access

[🔗 Repository](https://github.com/arnobiscoding/Class-Scheduler-App) (Private - for obvious reasons 😉)

---

## 🤖 Automation Projects - Because I'm Lazy (Efficiently!)

### 📢 [UCAM Results Notifier Bot](https://github.com/arnobiscoding/UCAM-Results-Notifier)
**Never manually check for exam results again!**

Automated bot that monitors the UCAM portal and sends personalized Telegram notifications when results are published.

**Features:**
- 🔐 Secure automated login with retry logic
- 📊 Tracks running courses and detects new results
- 🎭 **Personalized messages** based on grades (from "ABSOLUTE LEGEND 🗿🗿🗿" for A's to brutally honest messages for lower grades)
- 📱 Real-time Telegram notifications
- ⏰ Designed for Windows Task Scheduler automation
- 📝 Comprehensive logging system

**Tech:** Python, Selenium, Telegram Bot API, BeautifulSoup

---

### 🎓 [UIU Course Evaluation Automation Bot](https://github.com/arnobiscoding/UIU-Course-Evaluation-Automation-Bot)
**Automate the most tedious task of every trimester!**

Automatically fills out all UIU course evaluations in minutes instead of hours.

**Features:**
- 🔄 Processes all courses automatically in sequence
- ⚡ Sets Expected Grade to "A" and selects "Strongly Agree" for all questions
- 🛡️ Handles ASP.NET UpdatePanel postbacks gracefully
- 📋 Creates audit log (`completed_courses.json`)
- 👁️ Headless and visible modes for debugging
- 🔁 Built-in retry mechanisms for flaky elements

**Tech:** Python, Selenium, ASP.NET handling

---

### 📧 [UIU eLMS Email Scraper](https://github.com/arnobiscoding/UIU-eLMS-email-scraper)
**Extract student and faculty data in bulk from UIU's LMS**

**Features:**
- ⚡ **5x faster** than sequential processing (batch tab opening)
- 👥 Extracts Student ID, Name, Email, Role, and Courses
- 🔍 Automatic teacher detection and faculty initial storage
- 🎯 Adaptive waits (no fixed delays!)
- 📤 JSON export with course metadata
- 🔄 Multi-course support in one session

**Performance:** ~30 seconds to process 50 participants!

**Tech:** Python, Selenium, JSON

---

### 📅 [Exam Routine Extractor](https://github.com/arnobiscoding/Exam-Routine-Extractor)
**Parse complex Google Sheets exam routines into machine-readable JSON**

Extracts exam schedules for EEE, CSE, BBA/BSECO, and BA English from messy HTML exports.

**Features:**
- 🎯 Robustly parses complex merged headers and rowspans
- 📊 Outputs flat JSON with time intervals and course info
- 🔧 Handles edge cases and table structure changes
- 📁 Supports multiple departments (easily extensible)

**Tech:** Python, BeautifulSoup, Requests, LXML

---

### 💯 [BUP UCAM Marks Notifier Bot](https://github.com/arnobiscoding/BUP-UCAM-Marks-Notifier-Bot)
**Get notified the instant marks are published!**

Checks BUP UCAM portal for newly published marks and sends personalized Telegram notifications.

**Features:**
- 🔐 Automated login and scraping
- 📊 Detects new marks compared to previous runs
- 💬 Personalized notifications with emojis and encouragement
- ⏰ Runs headlessly and can be scheduled
- 📝 State tracking via `context.json`

**Tech:** Python, Selenium, Telegram Bot API, BeautifulSoup

---

## 🎯 What I Do Best

### 🤖 **Web Automation & Scraping**
Expert in Selenium WebDriver for complex automation tasks:
- Handling ASP.NET UpdatePanels and AJAX requests
- Batch processing with parallel tab opening
- Adaptive waiting strategies
- Stale element prevention
- Authentication flow automation

### 💰 **Building Profitable SaaS**
From idea to revenue:
- Market research (identifying real student pain points)
- MVP development and rapid iteration
- Custom payment integration without official APIs
- Freemium to premium conversion strategies
- User acquisition and retention

### 🧠 **Algorithm Implementation**
- Constraint Satisfaction Problems (CSP)
- Backtracking with pruning
- Hard and soft constraint handling
- Optimization algorithms

### 🎨 **Full-Stack Development**
- Modern React applications with Material-UI
- RESTful API design and implementation
- Database schema design
- Authentication and authorization
- Caching strategies for performance

---

## 📈 Philosophy

> **"If I have to do something more than twice, I automate it."**

I believe in:
- ✅ Building tools that solve **real problems** for **real people**
- ✅ Writing code that **saves time** (mine and others')
- ✅ Creating products that people **actually pay for**
- ✅ Automation as a way of life, not just a programming technique

---

## 💡 Why These Projects Matter

All my automation tools were born from personal need:
- 😫 Tired of manually checking for results? → Built a notifier bot
- 😴 Course evaluations taking forever? → Automated them
- 🤔 Hate creating conflict-free schedules? → Built CourseCraft
- 📧 Need bulk email data? → Scraped it efficiently
- 📅 Can't parse messy exam routines? → Extracted them programmatically

**Every tool I build solves a problem I actually have. That's why they work.**

---

## 📊 GitHub Stats

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=arnobiscoding&layout=compact&theme=radical)

---

## 🤝 Let's Connect!

- 💼 **Portfolio**: https://arnobiscoding.github.io/portfolio
- 🌐 **CourseCraft**: [coursecraft.xyz](https://coursecraft.xyz)
- 📧 **Email**: sadmanbarnob@gmail.com
- 💻 **GitHub**: [@arnobiscoding](https://github.com/arnobiscoding)

---

### 🎓 Current Status
- Building more automation tools to make student life easier
- Scaling CourseCraft for the next trimester
- Exploring new SaaS opportunities in the education tech space

---

⭐️ *"Working smarter, not harder - one automation at a time"* - Arnob

---

*P.S. If you're a fellow student drowning in repetitive tasks, check out my repos. Your future self will thank you!*
