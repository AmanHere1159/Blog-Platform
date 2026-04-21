# 🌟 Premium Full-Stack Blog Platform

A state-of-the-art, high-performance blog application featuring a seamless user experience, modern design aesthetics, and robust full-stack architecture. Built with **React 19**, **Node.js**, and **MongoDB**, this platform offers advanced features like JWT-based authentication, dynamic content filtering, and smooth interactive animations.

---

## 🚀 Key Features

- **🔐 Secure Authentication**: Robust Login/Sign-up flow using JSON Web Tokens (JWT) stored in HTTP-only cookies.
- **📝 Dynamic Content Management**: Full CRUD capabilities for blog posts with image upload support.
- **✨ Premium UI/UX**: Stunning interface built with Tailwind CSS v4 and interactive micro-animations powered by Framer Motion.
- **🔍 Advanced Filtering**: Real-time blog search and category-based filtering for effortless navigation.
- **📱 Fully Responsive**: Optimized for all devices, from mobile phones to high-resolution desktops.
- **📧 Interactive Contact**: Integrated contact form for user feedback and inquiries.

---

## 🛠️ Technology Stack

### Frontend
- **Framework**: React 19 (Vite)
- **Styling**: Tailwind CSS v4
- **Animations**: Framer Motion
- **Routing**: React Router Dom v7
- **HTTP Client**: Axios

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB (Mongoose ODM)
- **Authentication**: JWT & Bcrypt
- **File Handling**: Multer (for image uploads)
- **Middleware**: Morgan, Cookie-Parser, CORS

---

## 📂 Project Structure

```text
Blog-Project/
├── Blog-frontend/    # React Application (Vite)
└── Blog-backend/     # Express API (Node.js)
```

---

## ⚙️ Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) (v18+ recommended)
- [MongoDB](https://www.mongodb.com/) (Local or Atlas)
- npm or yarn

### 1. Setup Backend
1. Navigate to the backend directory:
   ```bash
   cd Blog-backend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file and add the following:
   ```env
   PORT=5000
   MONGO_URL=your_mongodb_connection_string
   JWT_SECRET=your_secret_key
   ```
4. Start the server:
   ```bash
   npm run dev
   ```

### 2. Setup Frontend
1. Navigate to the frontend directory:
   ```bash
   cd ../Blog-frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```

---

## 👨‍💻 Author

**Aman Rawat**
- Portfolio: [Visit My Portfolio](https://portfolio-six-zeta-1qt1mx7znf.vercel.app/)
- Instagram: [@amanrawat1159](https://www.instagram.com/amanrawat1159)
- X (Twitter): [@AmanRawat170983](https://x.com/AmanRawat170983)

---

## 📄 License

This project is [ISC](https://opensource.org/licenses/ISC) licensed.
