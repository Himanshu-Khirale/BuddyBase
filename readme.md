# BuddyBase

BuddyBase is a secure real-time chat application with end-to-end message encryption.

## Key Features

- **Secure Authentication:** User registration and login with JWT
- **Real-Time Messaging:** Powered by Socket.IO
- **End-to-End Encryption:** Messages encrypted using CryptoJS
- **Profile Management:** Custom avatars via Cloudinary
- **Responsive Design:** Works on desktop and mobile

## Tech Stack

### Backend
- Node.js & Express
- MongoDB & Mongoose
- Socket.IO for real-time communications
- CryptoJS for message encryption
- JWT for authentication
- Cloudinary for image storage

### Frontend
- React 18
- Vite
- TailwindCSS
- DaisyUI
- Socket.IO Client
- Zustand for state management

## Screenshots

### Authentication Flow
![Signup Page](screenshots/signup.png)
*User registration with secure form validation*

![Login Page](screenshots/login.png)
*Clean and simple login interface*

### Real-Time Chat Interface
![Chat Interface](screenshots/chatInterface1.png)
*Main chat window with conversation history*

![Live Messaging](screenshots/chatInterface2.png)
*Real-time message exchange demonstration*

### User Settings & Profile
![Settings Page](screenshots/settings.png)
*Customizable user settings and preferences*

![Profile Management](screenshots/profile.png)
*Profile customization with avatar upload*


## Project Structure
```
BuddyBase/
├── Backend/
│   ├── src/
│   │   ├── controllers/
│   │   ├── lib/
│   │   ├── middleware/
│   │   ├── models/
│   │   ├── routes/
│   │   └── index.js
│   ├── .env
│   └── package.json
└── Frontend/
    ├── src/
    │   ├── components/
    │   ├── pages/
    │   ├── store/
    │   └── utils/
    ├── .env
    └── package.json
```

## Getting Started

### Prerequisites
- Node.js (v16 or higher)
- MongoDB
- npm or yarn

### Backend Setup
1. Navigate to Backend folder:
```bash
cd Backend
```

2. Install dependencies:
```bash
npm install
```

3. Create `.env` file:
```
MONGODB_URI=your_mongodb_uri
JWT_SECRET=your_jwt_secret
CLOUDINARY_URL=your_cloudinary_url
```

4. Start the server:
```bash
node src/index.js
```

### Frontend Setup
1. Navigate to Frontend folder:
```bash
cd Frontend
```

2. Install dependencies:
```bash
npm install
```

3. Create `.env` file:
```
VITE_API_URL=http://localhost:5000
VITE_SOCKET_URL=http://localhost:5000
```

4. Start development server:
```bash
npm run dev
```

## Security Features

### Message Encryption
- All messages are encrypted using CryptoJS
- End-to-end encryption ensures message privacy
- Secure key exchange protocol

### Authentication
- JWT-based authentication
- Secure password hashing with bcrypt
- Protected API routes

## API Documentation

### Auth Endpoints
- POST `/api/auth/signup` - Register new user
- POST `/api/auth/login` - User login
- GET `/api/auth/logout` - User logout

### Message Endpoints
- GET `/api/messages/:chatId` - Get chat messages
- POST `/api/messages` - Send new message

### User Endpoints
- GET `/api/users` - Get all users
- PUT `/api/users/profile` - Update profile

## Contributing

1. Fork the repository
2. Create feature branch
3. Commit changes
4. Push to branch
5. Open pull request

## License

ISC

## Contact

Create an issue in the repository for any questions