# 💸 FinTrack – Personal Finance Management System

**FinTrack** is a modern full-stack personal finance tracker that helps users **monitor income, expenses, budgets, savings goals, and subscriptions** in one beautiful dashboard.

It replaces messy spreadsheets and manual tracking with a **smart, visual, and data-driven finance management platform** featuring analytics, charts, and an AI assistant.

---

## 🚀 Features

### 📊 Dashboard

* Total balance overview
* Income vs Expense summary
* Savings rate calculation
* Monthly analytics charts
* Expense category pie chart
* Recent transactions list

### 💳 Transactions

* Add / Edit / Delete transactions
* Filters (date, type, category)
* Search + sorting
* Pagination
* Export to CSV
* Real-time updates

### 🎯 Budgets

* Set category-wise budgets
* Progress bars
* Overspending alerts
* Budget tracking insights

### 🏆 Goals

* Create savings goals
* Target amount + deadline
* Progress tracking
* Completion status

### 🔁 Subscriptions

* Track recurring payments
* Monthly cost breakdown
* Next billing reminders
* Subscription management

### 🤖 Assistant

* AI-powered finance assistant
* Ask spending or savings questions
* Smart chatbot responses

### 🎨 UI/UX

* Modern fintech design
* Dark gradient theme
* Glassmorphism cards
* Responsive layout
* Charts & visual analytics
* Toast notifications
* Modal forms

---

## 🛠 Tech Stack

### Frontend

* HTML5
* CSS3
* JavaScript (Vanilla)
* TailwindCSS
* Chart.js

### Backend

* Node.js
* Express.js
* REST APIs

### Database

* Oracle SQL / MySQL (configurable)

### Tools

* Visual Studio Code
* Postman
* GitHub

---

## 📂 Project Structure

```
FinTrack/
│
├── backend/
│   ├── controllers/
│   ├── routes/
│   ├── middleware/
│   ├── config/
│   ├── database/
│   └── server.js
│
├── frontend/
│   ├── css/
│   ├── js/
│   ├── components/
│   ├── pages/
│   └── index.html
│
├── package.json
└── README.md
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone repository

```bash
git clone https://github.com/your-username/fintrack.git
cd fintrack
```

### 2️⃣ Install backend dependencies

```bash
npm install
```

### 3️⃣ Setup environment variables

Create `.env` file in backend:

```
PORT=5000
DB_USER=your_user
DB_PASS=your_password
DB_CONNECTION=your_connection_string
JWT_SECRET=your_secret
```

### 4️⃣ Run backend server

```bash
node server.js
```

Server runs on:

```
http://localhost:5000
```

### 5️⃣ Run frontend

Open:

```
frontend/index.html
```

OR use Live Server extension.

---

## 🔗 API Endpoints (Sample)

### Analytics

```
GET  /api/analytics/dashboard
POST /api/analytics/chatbot
```

### Transactions

```
GET    /api/transactions
POST   /api/transactions
PUT    /api/transactions/:id
DELETE /api/transactions/:id
```

### Budgets / Goals / Subscriptions

```
CRUD operations for each module
```

---

## 📸 Screenshots

* Dashboard with analytics
* Transactions manager
* Budget tracking
* Goal progress
* Subscription planner

(Add images here later)

---

## 🎯 Use Cases

* Students tracking expenses
* Personal budgeting
* Savings planning
* Subscription management
* Financial awareness

---

## 🔮 Future Enhancements

* Mobile app
* Bank API integration
* Expense auto-categorization
* Email alerts
* Multi-user support
* Data export reports
* AI spending predictions

---

## 🤝 Contributing

Pull requests are welcome. For major changes, open an issue first.

---

## 📜 License

MIT License

---

## 👤 Author

**Tanishi Raj**

If you like this project, give it a ⭐ on GitHub!


