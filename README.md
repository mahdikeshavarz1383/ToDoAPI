# 🏋️ Practices API

A simple and clean REST API for managing daily practices,
built with **Node.js** and **Express.js**.

Developed by **Mahdi Keshavarz**

---

## 🚀 Getting Started

### Prerequisites
- Node.js v18+
- npm

### Installation

git clone https://github.com/mahdikeshavarz1383/practices-api.git
cd practices-api
npm install
node app.js

Server runs on: http://localhost:3000

---

## 📡 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /practices | Get all practices |
| GET | /practice/:id | Get a practice by ID |
| POST | /practices | Add a new practice |
| DELETE | /practices/:id | Delete a practice by ID |

---

## 📥 Request Examples

### Add a new practice (POST)
{
  "title": "gym",
  "time": "1h"
}

### Response
{
  "message": [...]
}

---

## ⚙️ Tech Stack

- Node.js
- Express.js

---

## 📄 License

This project is **open source** and available under
the MIT License.
Feel free to use, modify, and distribute it freely.

---

## 👨‍💻 Author

**Mahdi Keshavarz**
Computer Engineering Student
Islamic Azad University of Qazvin

GitHub: github.com/mahdikeshavarz1383
Email: mahdikeshavarz1383m@gmail.com
