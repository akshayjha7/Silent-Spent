<h1 align="center">💧 SilentSpend</h1>

<p align="center">
  <strong>Track the Money You Don't Notice.</strong>
</p>

<p align="center">
  A subscription tracker that shows what your recurring payments really cost, and which ones you are paying for but not using.
</p>

<!--
Live demo: uncomment this line and add your Cloudflare Pages link
<p align="center"><a href="YOUR_CLOUDFLARE_URL"><strong>🌐 Open the live app</strong></a></p>
-->

---

## 🎯 The Problem

Subscriptions are designed to be forgotten. Each one is small and renews automatically, so it never feels like a decision. Over time, a person ends up with streaming, music, cloud storage, app and gym plans spread across different apps, cards and billing dates.

- Nobody sees the **total** in one place
- Free trials quietly turn into paid plans
- Plans stay active long after the person stopped using them
- Renewals arrive without a warning

These unnoticed charges are **silent leaks**: small amounts that add up to a large yearly cost.

---

## 💡 The Solution

SilentSpend puts every subscription in one dashboard, shows the yearly cost behind each monthly price, and flags the subscriptions that are not being used, along with the exact amount that could be saved.

| Problem | How SilentSpend solves it |
|---|---|
| No single view of subscriptions | The **Dashboard** shows monthly spending, yearly expenses and all active subscriptions |
| Small monthly amounts feel harmless | Spending is shown as a **yearly cost**, so the real number is visible |
| Unused plans keep charging | The **Silent Leak Detector** flags unused subscriptions and calculates potential yearly savings |
| Surprise renewals | **Payment Tracking** lists upcoming subscription payments |
| Unclear where the money goes | **Analytics** charts break down subscription expenses |
| Need to look up a service | **Discover** searches a service and lists relevant websites using SerpAPI |

---

## 📉 Example: What a Silent Leak Looks Like

*Illustrative numbers.*

| Subscription | Monthly cost | Used? | Yearly cost |
|---|---|---|---|
| Video streaming | ₹649 | ❌ No | ₹7,788 |
| Music app | ₹119 | ✅ Yes | ₹1,428 |
| Cloud storage | ₹130 | ❌ No | ₹1,560 |
| Fitness app | ₹499 | ❌ No | ₹5,988 |

Each unused plan looks small on its own. Together, the three unused subscriptions cost **₹1,278 per month**, which is **₹15,336 per year**. SilentSpend surfaces exactly this number, so the user can decide what to cancel.

---

## 🔄 How It Works

1. **Add** your subscriptions with their price and billing details
2. **Update usage** to mark which ones you actually use
3. **Review insights**: monthly spend, yearly spend and potential savings
4. **Act**: cancel what you do not use, and keep an eye on upcoming payments

```mermaid
flowchart LR
    U[User] --> F[React and Vite frontend<br/>Cloudflare Pages]
    F -->|REST API| B[Flask backend<br/>Render]
    B --> D[(SQLite database)]
    B -->|search queries| S[SerpAPI]
```

---

## 🛠️ Tech Stack

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=html,css,js,react,vite,python,flask,sqlite,cloudflare,git,github,vscode&perline=6" />
  </a>
</p>

| Technology | Role in SilentSpend |
|---|---|
| <img src="https://skillicons.dev/icons?i=html" width="20" /> **HTML5** | Page structure |
| <img src="https://skillicons.dev/icons?i=css" width="20" /> **CSS3** | Styling and layout |
| <img src="https://skillicons.dev/icons?i=js" width="20" /> **JavaScript** | Application logic |
| <img src="https://skillicons.dev/icons?i=react" width="20" /> **React.js** | Component-based user interface |
| <img src="https://skillicons.dev/icons?i=vite" width="20" /> **Vite** | Fast development server and build tool |
| <img src="https://skillicons.dev/icons?i=python" width="20" /> **Python** | Backend language |
| <img src="https://skillicons.dev/icons?i=flask" width="20" /> **Flask** | REST API for subscriptions and insights |
| <img src="https://skillicons.dev/icons?i=sqlite" width="20" /> **SQLite** | Lightweight database with zero setup |
| <img src="https://skillicons.dev/icons?i=cloudflare" width="20" /> **Cloudflare Pages** | Frontend deployment |
| <img src="https://skillicons.dev/icons?i=git" width="20" /> **Git** | Version control |
| <img src="https://skillicons.dev/icons?i=github" width="20" /> **GitHub** | Code hosting |
| <img src="https://skillicons.dev/icons?i=vscode" width="20" /> **VS Code** | Code editor |
| 📊 **Recharts** | Analytics charts |
| 🔍 **SerpAPI** | Google search results for the Discover feature (up to 8 results) |
| 🔗 **Flask-CORS** | Lets the frontend call the backend from another domain |
| 🚀 **Render** | Backend deployment |

---

## 🏆 Built at a Hackathon

SilentSpend was built during **BEYOND 9TO5 – Buildathon (Mumbai Edition)**, an 8-hour offline buildathon for working professionals, organized by **EtriqAI**.

| Detail | Info |
|---|---|
| 📅 **Date** | 22 November 2026 |
| 🛠️ **Build time** | 4 hours |
| 🤝 **Team** | 2 members |

We picked a problem that almost everyone has and built a working prototype of it within the time limit.

---

## 🚀 Future Improvements

- [ ] Renewal reminders by email or notification
- [ ] User accounts and login
- [ ] Import subscriptions from a bank statement
- [ ] Multiple currencies
- [ ] Export reports as CSV

---

## ⚙️ Getting Started

### 1️⃣ Clone the repository

```bash
git clone https://github.com/akshayjha7/Silent-Spent.git
cd Silent-Spent
```

### 2️⃣ Install frontend dependencies

```bash
npm install
```

### 3️⃣ Install backend dependencies

```bash
cd backend
pip install -r requirements.txt
```

### 4️⃣ Configure environment variables

Create a `.env` file inside the `backend` folder:

```env
SERPAPI_KEY=your_serpapi_api_key
```

### 5️⃣ Start the backend

```bash
python app.py
```

### 6️⃣ Start the frontend

Open another terminal in the main project folder:

```bash
npm run dev
```

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Backend status |
| `GET` | `/api/subscriptions` | Get subscriptions |
| `POST` | `/api/subscriptions` | Add subscription |
| `DELETE` | `/api/subscriptions/:id` | Delete subscription |
| `PATCH` | `/api/subscriptions/:id/usage` | Update usage |
| `GET` | `/api/insights` | Get financial insights |
| `GET` | `/api/discover?q=Netflix` | Search subscriptions |

---

## 🏗️ Project Structure

```
Silent-Spent/
│
├── backend/
│   ├── app.py
│   ├── database.py
│   ├── requirements.txt
│   └── .env
│
├── src/
│   ├── App.jsx
│   ├── App.css
│   ├── api.js
│   └── main.jsx
│
├── public/
├── package.json
├── index.html
└── README.md
```

---

## 👨‍💻 Contributors

| Contributor | Role |
|---|---|
| [@akshayjha7](https://github.com/akshayjha7) | Repo Creator |
| [@PrashUpdates](https://github.com/PrashUpdates) | Contributor |

<!--
Screenshots: add images to a docs/screenshots folder, then uncomment this section and place it after "The Solution"

## 📸 Screenshots

| Dashboard | Silent Leak Detector |
|---|---|
| ![Dashboard](docs/screenshots/dashboard.png) | ![Silent Leak Detector](docs/screenshots/leak-detector.png) |
-->