<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Smart%20Queue%20Management%20System&fontSize=38&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Real-time%20%E2%80%A2%20QR%20Tokens%20%E2%80%A2%20Live%20Dashboards&descAlignY=60&descSize=18" alt="Smart Queue Management System" width="100%" />

<a href="https://github.com/Chintucharan/smart-queue-management-system">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=2F81F7&center=true&vCenter=true&width=720&lines=Digitizing+queues+for+hospitals+%26+government+offices;Real-time+tracking+with+Django+Channels+%2B+WebSockets;Online+booking+%2B+QR+code+tokens;Live+staff+%26+admin+dashboards+with+analytics" alt="Typing animation" />
</a>

<p>
  <img src="https://img.shields.io/badge/Django-5+-092E20?style=for-the-badge&logo=django&logoColor=white" alt="Django" />
  <img src="https://img.shields.io/badge/PostgreSQL-14+-316192?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Redis-7+-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/WebSockets-Channels-0B7285?style=for-the-badge&logo=socketdotio&logoColor=white" alt="WebSockets" />
  <img src="https://img.shields.io/badge/Bootstrap-5-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white" alt="Bootstrap" />
</p>

<p>
  <img src="https://img.shields.io/github/stars/Chintucharan/smart-queue-management-system?style=flat-square&logo=github" alt="Stars" />
  <img src="https://img.shields.io/github/forks/Chintucharan/smart-queue-management-system?style=flat-square&logo=github" alt="Forks" />
  <img src="https://img.shields.io/github/last-commit/Chintucharan/smart-queue-management-system?style=flat-square" alt="Last commit" />
  <img src="https://img.shields.io/github/repo-size/Chintucharan/smart-queue-management-system?style=flat-square" alt="Repo size" />
</p>

<p><strong>I built a production-ready, full-stack web application that digitizes queue management with real-time tracking, online booking, QR tokens, and live dashboards.</strong></p>

<p>
  <a href="#demo">🎥 Demo</a> ·
  <a href="#screenshots">📸 Screenshots</a> ·
  <a href="#features">📋 Features</a> ·
  <a href="#architecture">🧩 Architecture</a> ·
  <a href="#quick-start">⚡ Quick Start</a> ·
  <a href="#skills">🧠 Skills</a> ·
  <a href="#contact">📬 Contact</a>
</p>

</div>

---

<a id="about"></a>
## 💡 Why I Built This

Long waiting lines are a daily problem in hospitals and government offices. People lose hours standing in crowded rooms, and staff have no clear view of the flow.

**SQMS replaces paper tokens and crowded waiting rooms** with a digital system:

- 📱 **Patients** book a spot online, get a QR token, and watch their position update live.
- 👨‍💼 **Staff** call, skip, hold, and complete tokens from a real-time dashboard.
- 🛡️ **Admins** manage branches and services, and export reports with visual analytics.

---

<a id="highlights"></a>
## ✨ Project at a Glance

| 🎭 3 user roles | ⚡ Real-time | 🔐 Secure | 📊 Reporting |
|:---:|:---:|:---:|:---:|
| Patient, Staff, Admin with role-based access control | WebSockets + Redis push live queue updates | JWT authentication (SimpleJWT) | PDF & Excel exports plus Chart.js analytics |

| 🎟️ Tokens | 📧 Alerts | 🌐 API | 🏢 Multi-branch |
|:---:|:---:|:---:|:---:|
| QR code generation with PDF download | Email and WebSocket notifications | Versioned REST API with interactive docs | Branches, departments, and services |

---

<a id="demo"></a>
## 🎥 Cinematic Product Demo

I recorded a fully automated, 60FPS cinematic showcase of SQMS in action. It walks through the entire end-to-end flow, from patient booking to staff queue management.

> 📥 **[▶️ Download & Watch the Cinematic Demo Video (MP4)](./SQMS_Cinematic_Demo_Final.mp4)**

---

<a id="screenshots"></a>
## 📸 Screenshots

<table>
  <tr>
    <td align="center"><img src="./static/img/pic1.png" alt="SQMS Screenshot 1" width="100%" /><br /><sub><b>Screenshot 1</b></sub></td>
    <td align="center"><img src="./static/img/pic2.png" alt="SQMS Screenshot 2" width="100%" /><br /><sub><b>Screenshot 2</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="./static/img/pic3.png" alt="SQMS Screenshot 3" width="100%" /><br /><sub><b>Screenshot 3</b></sub></td>
    <td align="center"><img src="./static/img/pic4.png" alt="SQMS Screenshot 4" width="100%" /><br /><sub><b>Screenshot 4</b></sub></td>
  </tr>
</table>

---

<a id="features"></a>
## 📋 Features

Click a role to expand what it can do.

<details open>
<summary><b>👤 Patient / Client</b> — book, track, and get notified</summary>
<br />

- ✅ **Secure Access:** Register, Login, Forgot Password, Edit Profile
- ✅ **Online Booking:** Book Queue Online & View Current Position
- ✅ **Live Tracking:** Real-time Wait Time Tracking via WebSockets
- ✅ **Digital Tokens:** QR Code Token Generation & PDF Download
- ✅ **Notifications:** Automated Email & WebSocket alerts
- ✅ **History:** Submit Feedback & View Queue History

</details>

<details>
<summary><b>👨‍💼 Staff</b> — run the queue in real time</summary>
<br />

- ✅ **Queue Control:** Call Next, Skip, Hold, or Complete Tokens
- ✅ **Dashboard:** Real-time Staff Dashboard & Queue Processing
- ✅ **Management:** Search Queue & View Today's Queue roster
- ✅ **Analytics:** Live Queue Statistics

</details>

<details>
<summary><b>🛡️ Admin</b> — control, analyze, and report</summary>
<br />

- ✅ **System Control:** Manage Users, Staff, Branches, and Services
- ✅ **Analytics:** Advanced Dashboard with Chart.js visual analytics
- ✅ **Exporting:** Generate detailed Reports (PDF / Excel)
- ✅ **Settings:** Feedback Management & System Settings

</details>

---

<a id="architecture"></a>
## 🧩 Architecture

### System overview

```mermaid
flowchart LR
    P["👤 Patient"] -->|"HTTPS"| D["Django + DRF"]
    S["👨‍💼 Staff"] -->|"HTTPS + WebSocket"| D
    A["🛡️ Admin"] -->|"HTTPS"| D
    D --> DB[("PostgreSQL")]
    D <-->|"Channel layer"| R[("Redis")]
    R --> WS["Django Channels<br/>WebSockets"]
    WS -.->|"Live updates"| P
    WS -.->|"Live updates"| S
    D --> M["📧 Email notifications"]
    D --> RP["📄 PDF / Excel reports"]
    D --> Q["🎟️ QR token generator"]
```

### Token lifecycle

```mermaid
stateDiagram-v2
    [*] --> Waiting: Patient books online
    Waiting --> Called: Staff calls next
    Waiting --> OnHold: Staff holds
    OnHold --> Waiting: Staff resumes
    Called --> Completed: Service finished
    Called --> Skipped: Patient not present
    Completed --> [*]
    Skipped --> [*]
```

### Roles at a glance

| Role | Interface | Core responsibility |
|------|-----------|---------------------|
| 👤 **Patient** | Web app | Book, track position live, download QR token, give feedback |
| 👨‍💼 **Staff** | Real-time dashboard | Call, skip, hold, and complete tokens |
| 🛡️ **Admin** | Analytics dashboard + Django admin | Manage the system, view analytics, export reports |

---

## 🚀 Tech Stack

| Layer | Technology |
|-------|-----------|
| **Backend** | Python 3.13+, Django 5+, Django REST Framework |
| **Database** | PostgreSQL |
| **Real-time** | Django Channels, WebSockets, Redis |
| **Frontend** | HTML5, CSS3, Bootstrap 5, JavaScript, AJAX |
| **Auth** | JWT (SimpleJWT), Role-Based Access Control |
| **Reports** | ReportLab (PDF), openpyxl (Excel), Chart.js |
| **Other** | QR Code generation, Email & WebSocket notifications |

---

<a id="quick-start"></a>
## ⚡ Quick Start

Follow these steps to run my project on your machine.

### Prerequisites

| Requirement | Version | Note |
|-------------|---------|------|
| Python | 3.13+ | |
| PostgreSQL | 14+ | |
| Redis | 7+ | Required for WebSockets |
| Git | any | |

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/Chintucharan/smart-queue-management-system.git
cd smart-queue-management-system

# 2. Create virtual environment
python -m venv venv
venv\Scripts\activate  # Windows
# source venv/bin/activate  # Linux/Mac

# 3. Install dependencies
pip install -r requirements.txt

# 4. Configure environment
cp .env.example .env
# Edit .env with your database and Redis credentials

# 5. Create PostgreSQL database
# psql -U postgres
# CREATE DATABASE smart_queue_db;

# 6. Run migrations
python manage.py makemigrations
python manage.py migrate

# 7. Create superuser
python manage.py createsuperuser

# 8. Collect static files
python manage.py collectstatic --noinput

# 9. Run development server (ASGI server for WebSockets)
python manage.py runserver
```

### Open the app

| Page | URL |
|------|-----|
| 🏠 Homepage | `http://localhost:8000` |
| 🛡️ Admin Panel | `http://localhost:8000/admin/` |
| 📘 API Docs | `http://localhost:8000/api/docs/` |

<details>
<summary><b>🧯 Troubleshooting</b> — common setup issues</summary>
<br />

| Problem | What to check |
|---------|---------------|
| Live queue updates don't appear | Make sure **Redis** is running and the Redis credentials in `.env` are correct. |
| Database connection error | Confirm **PostgreSQL** is running, the `smart_queue_db` database exists, and `.env` has the right user and password. |
| `venv\Scripts\activate` is blocked on Windows | Run PowerShell as administrator and execute `Set-ExecutionPolicy RemoteSigned`, or use Command Prompt instead. |
| Static files missing | Run `python manage.py collectstatic --noinput` again. |
| Install errors | Check that your Python version is 3.13+ and that the virtual environment is activated. |

</details>

---

## 📁 Project Structure

<details>
<summary><b>Click to explore the folder layout</b></summary>

```text
smart-queue-management-system/
├── config/                     # Project configuration & settings (base/dev/prod)
├── apps/                       # Django applications
│   ├── accounts/               # User authentication & profiles
│   ├── branches/               # Branches, departments, services
│   ├── queues/                 # Queue token management & real-time tracking
│   ├── notifications/          # Email/SMS & WebSocket notifications
│   ├── feedback/               # User feedback
│   ├── reports/                # PDF/Excel reports
│   ├── dashboard/              # Admin & staff dashboards
│   ├── api/                    # REST API (versioned)
│   └── core/                   # Shared utilities
├── templates/                  # Global HTML templates
├── static/                     # Static files (CSS, JS, images)
├── media/                      # User uploads
└── docs/                       # Documentation
```

</details>

---

<a id="skills"></a>
## 🧠 Skills Demonstrated

| Area | What this project shows |
|------|-------------------------|
| **Backend architecture** | Modular Django apps with a versioned REST API and split dev/prod settings |
| **Real-time systems** | WebSockets with Django Channels and a Redis channel layer for live queue updates |
| **Security** | JWT authentication and role-based access control across three user roles |
| **Data & reporting** | PostgreSQL, PDF and Excel export, and Chart.js analytics dashboards |
| **Product thinking** | End-to-end flow designed around real users: patients, staff, and administrators |
| **Full-stack delivery** | Responsive Bootstrap 5 frontend, AJAX interactions, QR tokens, and email notifications |

---

## 🗺️ Roadmap

Ideas I'm considering for future versions:

- [ ] 📲 SMS notifications through a gateway
- [ ] 🐳 Docker setup for one-command deployment
- [ ] 🤖 Smarter wait-time prediction from historical data
- [ ] 📱 Installable mobile experience (PWA)

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome. Please read [CONTRIBUTING.md](./CONTRIBUTING.md) and the [Code of Conduct](./CODE_OF_CONDUCT.md) first.

⭐ **If this project helped or impressed you, please give it a star. It means a lot!**

---

<a id="contact"></a>
## 📬 Contact

<div align="center">

Hi, I'm **Gowni Venkat Charan**, the developer behind this project. I designed, built, and tested SQMS from the database to the live dashboards. I'm open to opportunities and happy to talk about the project.

<a href="https://github.com/Chintucharan"><img src="https://img.shields.io/badge/GitHub-Chintucharan-181717?style=for-the-badge&logo=github" alt="GitHub" /></a>
<a href="mailto:gownivenkatcharan07@gmail.com"><img src="https://img.shields.io/badge/Email-gownivenkatcharan07%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://www.linkedin.com/in/gowni-venkat-charan-1b06562a8/"><img src="https://img.shields.io/badge/LinkedIn-gowni--venkat--charan-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>

<br /><br />

<i>I built this to help solve real-world queue problems. 🏥</i>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=100&section=footer" alt="" width="100%" />

</div>
