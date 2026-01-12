# 🗳️ Awaaz - Civic Engagement Platform

**Awaaz** (आवाज़ - meaning "Voice" in Hindi) is a civic engagement platform that allows Indian citizens to voice their opinions on bills, policies, and stay informed about news and emergency alerts.

## ✨ Features

- 📋 **Bills & Policies** - Vote Yes (हाँ) / No (नहीं) / Neutral (तटस्थ) on proposed legislation
- 📰 **News Feed** - Stay updated with the latest political and civic news
- 🚨 **Emergency Alerts** - Real-time crisis and emergency notifications
- 👤 **User Profiles** - Manage your profile and track voting history
- 💬 **Comments** - Discuss bills with other citizens
- 📊 **Results** - View real-time voting statistics and trends
- 🔐 **OTP Login** - Secure phone-based authentication
- 🌐 **Multi-language** - Support for Indian languages

## 🚀 Quick Start

### Prerequisites

- Node.js 18+
- MongoDB Atlas account (free tier works)
- npm or yarn

### Frontend Setup

```bash
# Install dependencies
npm install

# Start development server
npm start
```

The app will run at `http://localhost:3000`

### Backend Setup

```bash
# Navigate to backend
cd backend

# Install dependencies
npm install

# Copy environment file
cp .env.example .env

# Update .env with your MongoDB URL
# MONGO_URL=mongodb+srv://username:password@cluster.mongodb.net/awaaz

# Start server
npm run dev
```

The API will run at `http://localhost:5000`

## 🌐 Deployment

### 1. Backend on Render

1. Go to [render.com](https://render.com)
2. Create new Web Service
3. Connect your GitHub repo (backend folder)
4. Settings:
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
5. Add Environment Variables:
   ```
   MONGO_URL=your-mongodb-connection-string
   JWT_SECRET=your-secret-key
   PORT=5000
   FRONTEND_URL=https://your-vercel-url.vercel.app
   ```
6. Deploy!

### 2. Database on MongoDB Atlas

1. Go to [mongodb.com/atlas](https://www.mongodb.com/atlas)
2. Create free cluster
3. Create database user
4. Network Access → Allow `0.0.0.0/0`
5. Get connection string

### 3. Frontend on Vercel

1. Go to [vercel.com](https://vercel.com)
2. Import GitHub repo
3. Add Environment Variable:
   ```
   REACT_APP_API=https://your-backend.onrender.com
   ```
4. Deploy!

## 📱 Mobile App (Flutter)

### Build APK

```bash
flutter clean
flutter pub get
flutter build apk --release
```

APK location: `/build/app/outputs/flutter-apk/app-release.apk`

### Play Store Publishing

1. Create keystore:

   ```bash
   keytool -genkey -v -keystore awaaz-key.jks -keyalg RSA -keysize 2048 -validity 10000 -alias awaaz
   ```

2. Go to [Play Console](https://play.google.com/console)
3. Pay one-time developer fee (~₹2000)
4. Create app listing with:
   - App Name: Awaaz
   - Screenshots (1080×1920)
   - App Icon (512×512)
   - Feature Graphic (1024×500)
   - Privacy Policy URL

## 📁 Project Structure

```
awaaz-app/
├── src/
│   ├── screens/           # React screens
│   │   ├── SplashScreen/
│   │   ├── LoginScreen/
│   │   ├── HomeScreen/
│   │   ├── BillDetailsScreen/
│   │   ├── ResultsScreen/
│   │   ├── CommentsScreen/
│   │   ├── ProfileScreen/
│   │   ├── LandingPage/
│   │   └── AdminPanel/
│   ├── services/
│   │   └── api.js         # API service
│   ├── App.js
│   └── index.js
├── backend/
│   ├── src/
│   │   ├── models/        # MongoDB schemas
│   │   ├── routes/        # API routes
│   │   ├── middleware/    # Auth middleware
│   │   └── server.js      # Express server
│   ├── .env
│   └── package.json
├── vercel.json            # Vercel config
└── README.md
```

## 🛠️ Tech Stack

### Frontend

- React 18
- React Router 6
- Recharts (for pie charts)
- CSS3 with CSS Variables

### Backend

- Node.js
- Express.js
- MongoDB + Mongoose
- JWT Authentication
- bcrypt.js

### Deployment

- Vercel (Frontend)
- Render (Backend)
- MongoDB Atlas (Database)

## 📄 API Endpoints

| Method | Endpoint             | Description    |
| ------ | -------------------- | -------------- |
| POST   | /api/auth/send-otp   | Send OTP       |
| POST   | /api/auth/verify-otp | Verify & Login |
| GET    | /api/bills           | Get all bills  |
| POST   | /api/bills/:id/vote  | Vote on bill   |
| GET    | /api/news            | Get news       |
| GET    | /api/alerts          | Get alerts     |
| GET    | /api/users/profile   | Get profile    |
| PUT    | /api/users/profile   | Update profile |

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing`)
5. Open Pull Request

## 📜 License

MIT License - see [LICENSE](LICENSE) for details

## 👥 Team

Built with ❤️ for Indian democracy

---

**Awaaz📢** - _Your Voice Matters_
