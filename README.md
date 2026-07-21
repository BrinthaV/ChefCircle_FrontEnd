# 🍽️ Chef's Circle – Recipe Sharing Application

Chef's Circle is a full-stack MERN Recipe Sharing Application that enables users to discover, explore, and manage recipes. 
The application features 
secure JWT authentication, 
role-based authorization, 
subscription-based premium access, 
AI-powered recipe assistance using Gemini API, and 
voice search functionality.

-------------------------------------------------------------------------------

## 🚀 Features

### 👨‍💼 Admin

- Secure Login
- Add New Recipes
- Manage Complete Recipe Catalogue
- View User Contact Messages
- Full Administrative Privileges

### 👤 User

- User Registration & Login
- JWT Authentication
- Update Profile
- Browse Special Recipes
- Submit Recipe Reviews
- Contact Administrator
- Submit Feedback

### ⭐ Premium (Subscribed Users)

Subscribed users can:

- Browse All Recipes
- View Complete Recipe Details
- Add Recipes to Favorites
- Remove Favorite Recipes
- Print Recipes
- Download Recipes
- Share Recipes
- Voice Search Recipes
- Gemini AI Powered Recipe Assistance

### 🤖 AI Features

- Gemini API Integration
- Voice Search using Web Speech API

-------------------------------------------------------------------------------

## 🛠️ Tech Stack

### Frontend

- React.js
- Redux Toolkit
- React Router DOM
- Tailwind CSS
- Axios
- Vite

### Backend

- Node.js
- Express.js
- JWT Authentication
- Multer
- Bcrypt.js

### Database

- MongoDB Atlas
- Mongoose

-------------------------------------------------------------------------------

## 📂 Project Structure

```
src/
│
├── assets/
├── components/
├── pages/
├── redux/
│   ├── slices/
│   └── store.js
├── services/
├── utils/
├── App.jsx
└── main.jsx
```

-------------------------------------------------------------------------------

## 🔐 Authentication

- JWT Authentication
- Protected Routes
- Role-Based Authorization
- Subscription-Based Access Control

-------------------------------------------------------------------------------

## 👥 User Roles

### Admin

- Manage Recipes
- Add Recipes
- Update Recipes
- Delete Recipes
- Access All Features

### User

- Update Profile
- Submit Reviews
- Contact Admin
- Submit Feedback

### Subscribed User

- Access Premium Recipes
- Favorite Recipes
- Print Recipes
- Download Recipes
- Share Recipes
- Voice Search
- Gemini AI

-------------------------------------------------------------------------------

## 📦 Installation

Clone the repository

```bash
git clone https://github.com/your-username/chef-circle-frontend.git
```

Navigate to the project folder

```bash
cd chef-circle-frontend
```

Install dependencies

```bash
npm install
```

Install the required libraries & dependencies

Create a `.env` file

```env
VITE_API_URL=your_backend_url
VITE_GEMINI_API_KEY=your_gemini_api_key
VITE_GEMINI_MODEL=your_gemini_model
VITE_GEMINI_API_URL=your_gemini_api_url
```

Run the project

```bash
npm run dev
```

-------------------------------------------------------------------------------

## 🌐 Environment Variables

```env
VITE_API_URL=
VITE_GEMINI_API_KEY=
VITE_GEMINI_MODEL=
VITE_GEMINI_API_URL=
```

> Never commit your `.env` file to GitHub.

-------------------------------------------------------------------------------

## 📱 Screens

- Home
- Login
- Register
- Recipe Details
- Favorites
- Subscription
- Profile
- Reviews
- Contact Us
- Feedback

-------------------------------------------------------------------------------

## 🔮 Future Enhancements

- Email Verification
- Update / Ddelete Recipe by admin
- Password Reset through User Profile
- Nutrition Calculator
- Shopping List Generator
- Recipe Recommendations
- Dark Mode
- Multi-language Support

-------------------------------------------------------------------------------

## 👩‍💻 Developed By

**Brintha Devi Vallinayagam**

Full Stack MERN Developer

-------------------------------------------------------------------------------

## 📄 License

This project is developed for educational and portfolio purposes.
