 <div align="center">

# 🚀 PrepMind AI

### AI-Powered Interview Preparation Platform

[![Live Demo](https://img.shields.io/badge/🚀_Live_Demo-00C9A7?style=for-the-badge)](https://prepmind-ai-3.onrender.com/)
[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Gemini API](https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)](https://ai.google.dev/)

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=1000&color=00C9A7&center=true&vCenter=true&width=650&lines=Prepare+Smarter%2C+Interview+Better.;Role-Specific+Interview+Questions.;AI-Powered+Answers+with+Gemini.;Your+Personal+Interview+Preparation+Platform." alt="Typing SVG" />

</div>

---

## 📌 Overview

**PrepMind AI** is an AI-powered interview preparation platform designed to help candidates prepare for technical interviews through role-specific questions and AI-generated answers.

The platform integrates Google's Gemini API to generate contextual interview answers. JWT-based authentication secures user accounts, while MongoDB provides persistent data storage.

Whether you're preparing for your first technical interview or strengthening your knowledge for a specific role, PrepMind AI helps make your preparation more focused and accessible.

## ✨ Key Features

- 🎯 **Role-Specific Interview Questions** – Get interview questions tailored to your selected job role.
- 🤖 **AI-Generated Answers** – Generate contextual interview answers using Google's Gemini API.
- 🔐 **Secure Authentication** – JWT-based authentication to protect user accounts.
- 💾 **Data Persistence** – MongoDB integration for storing user-related data.
- 🌐 **Live Deployment** – Access the application through its deployed web interface.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| AI Integration | Google Gemini API |
| Authentication | JSON Web Tokens (JWT) |
| Deployment | Render |

## 📁 Project Structure

```text
PrepMind-AI/
│
├── frontend/                 # React frontend
│   ├── public/               # Static assets
│   ├── src/
│   │   ├── assets/           # Images and other assets
│   │   ├── components/       # Reusable UI components
│   │   ├── pages/            # Application pages
│   │   ├── App.jsx           # Main application component
│   │   └── main.jsx          # Frontend entry point
│   └── package.json
│
├── backend/                  # Node.js and Express backend
│   ├── config/               # Database configuration
│   ├── controllers/          # Request handling logic
│   ├── models/               # MongoDB schemas
│   ├── routes/               # API routes
│   ├── middleware/           # Authentication middleware
│   ├── .env                  # Environment variables
│   ├── server.js             # Backend entry point
│   └── package.json
│
├── .gitignore
└── README.md
```


## 📸 Screenshots

<div align="center">

<img src="https://private-user-images.githubusercontent.com/206443441/738613229-3df0cad6-847f-4d32-bc1b-a71e5ff0c3be.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTY5OTgwMDMsIm5iZiI6MTc5Njk5NzcwMywicGF0aCI6Ii8yMDY0NDM0NDEvNzM4NjEzMjI5LTNkZjBjYWQ2LTg0N2YtNGQzMi1iYzFiLWE3MWU1ZmYwYzNiZS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYxMjExJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MTIxMVQxNDAxNDNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0xNDdiMzUzMzM4ZDcyYWNmOTkxYWRiZmVkODBjN2IyNGJjYzllNDk4NjlkZTk2ZWY3ZDYwMThlMzc2ZGUxM2Q0JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZwbmcifQ.XJGV4NxL--qU6fBgGHZ8mup8odNsn8rp4QkstiFMHd4" alt="PrepMind AI Screenshot 1" width="90%" />

<br/><br/>



<br/><br/>


<img width="1855" height="1051" alt="Screenshot 2026-12-11 185532" src="https://github.com/user-attachments/assets/181fc49c-aea8-4d45-8a79-2c59623855ab" />




</div>

## 🌐 Live Demo

Experience PrepMind AI here:

<div align="center">

[![Visit PrepMind AI](https://img.shields.io/badge/Visit_PrepMind_AI-Launch_Application-00C9A7?style=for-the-badge&logo=render&logoColor=white)](https://prepmind-ai-3.onrender.com/)

</div>

## ⚙️ Getting Started

### Prerequisites

Make sure you have the following installed:

- Node.js
- npm
- MongoDB
- Google Gemini API key

### Installation

**1. Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd PrepMind-AI
```

**2. Install dependencies**

Install dependencies in both frontend and backend directories:

```bash
cd client
npm install

cd ../server
npm install
```

*Adjust directory names if your repository uses a different structure.*

**3. Configure environment variables**

Create a `.env` file in the backend directory:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
GEMINI_API_KEY=your_gemini_api_key
```

**4. Start the application**

Run the backend and frontend using the npm scripts configured in their respective `package.json` files.

## 🔐 Security

- JWT-based authentication for protected user access.
- Environment variables for sensitive configuration.
- API keys and database credentials should never be committed to version control.

## 👩‍💻 Developer

<div align="center">

### Sangeeta Kundu

**B.Tech Information Technology | Full-Stack Developer**

[![GitHub](https://img.shields.io/badge/GitHub-Sangeeta--20--stack-181717?style=for-the-badge&logo=github)](https://github.com/Sangeeta-20-stack)

</div>

---

<div align="center">

⭐ **If you find PrepMind AI useful, consider giving this repository a star!**

*Built with ❤️ and a passion for AI-powered applications.*

</div>
