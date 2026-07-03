# CropNex - Agricultural Job Marketplace

A modern web application connecting farmers with agricultural labourers, featuring crop price predictions and smart farming tools.

## 🚀 Features

### For Farmers:
- **Post Jobs**: Create detailed job postings with location, skills needed, and pay rates.
- **Manage Applications**: Review and accept/reject applications from labourers.
- **Price Predictions**: Access government data and AI-powered crop price forecasts.
- **Smart Tools**: Browse farming equipment and tools catalog.

### For Agricultural Labourers:
- **Find Jobs**: Browse available agricultural jobs with filtering options.
- **Apply for Work**: Send applications with cover messages and negotiate rates.
- **Track Applications**: Monitor application status and responses.
- **Market Insights**: Access crop price data for informed decisions.

### General Features:
- **Bilingual Support**: English and Telugu language options.
- **Real-time Data**: Government price data integration.
- **Responsive Design**: Works on desktop and mobile devices.
- **Secure Authentication**: User registration and login system.

## 🛠️ Tech Stack

- **Frontend**: React 18 + TypeScript + Vite
- **Backend**: Node.js + Express API
- **Database**: MongoDB (via Mongoose)
- **Authentication**: JWT-based secure authentication
- **Icons**: Lucide React
- **Internationalization**: react-i18next

## 📋 Prerequisites

- Node.js 18+ and npm
- MongoDB (local instance via MongoDB Compass or MongoDB Atlas)
- VS Code (recommended)

---

## 🚀 Setup Instructions

### 1. Database Setup

To use the live database functionality:
1. **Start MongoDB**: Ensure your local MongoDB instance is running (via MongoDB Compass or command line) or get a connection string from MongoDB Atlas.
2. **Database name**: The database will automatically be initialized as `cropnex` when the backend connects.

---

### 2. Backend Setup

The backend API server resides in the `backend` directory.

```bash
# Navigate to the backend directory
cd backend

# Install dependencies
npm install

# Create/configure the .env file in the backend directory
# (e.g., MONGODB_URI=mongodb://localhost:27017/cropnex)
```

Create a `.env` file inside the `backend` directory with the following contents:
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/cropnex
JWT_SECRET=your_super_secret_jwt_key
```

Start the backend server:
```bash
# Run in development mode (with nodemon)
npm run dev

# The backend will start on http://localhost:5000
```

---

### 3. Frontend Setup

The React frontend resides in the root directory.

```bash
# Navigate to the root directory (if not already there)
cd ..

# Install frontend dependencies
npm install

# Start development server
npm run dev

# The frontend app will run on http://localhost:5173
```

---

## 🌐 Database Mode vs Mock Mode

### Database Mode (Default):
- Requires an active MongoDB connection.
- Real database operations, persistent user accounts, and real job posting management.
- Secure password hashing (using bcryptjs) and token authentication (JWT).

### Mock Mode (Automatic Fallback):
- If the MongoDB connection is unavailable or fails to connect, the Express backend automatically falls back to **Mock Mode**.
- Uses pre-defined mock data for demonstration.
- Allows full exploration of the application interfaces even without a database.

---

## 🏗️ Project Structure

```
CropNex/
├── backend/                  # Express Backend API
│   ├── db.js                 # MongoDB connection handler
│   ├── models.js             # Mongoose schemas & models
│   ├── server.js             # Server entrypoint and routing
│   ├── routes/               # Express endpoints (auth, crops, jobs, etc.)
│   └── services/             # Backend logic & forecasting services
├── src/                      # React Frontend
│   ├── components/           # React views and modules
│   ├── services/             # API clients for talking to backend
│   ├── lib/                  # Utilities (e.g. mongodb client utility)
│   ├── i18n/                 # Localization configurations
│   └── styles/               # Styling sheets
├── package.json              # Frontend dependency configurations
└── vite.config.js            # Vite configuration
```

## 🔒 Security Features

- Secure password hashing using `bcryptjs` on signup.
- Bearer Token authentication via JSON Web Tokens (JWT) for secure endpoints.
- Authorization middleware to protect routes based on role (Farmer / Labourer).

## 🤝 Contributing

1. Fork the repository.
2. Create your feature branch: `git checkout -b feature/new-feature`.
3. Commit changes: `git commit -am 'Add new feature'`.
4. Push to branch: `git push origin feature/new-feature`.
5. Submit a pull request.

## 📄 License

This project is licensed under the MIT License.

---

**Happy Farming! 🌾**