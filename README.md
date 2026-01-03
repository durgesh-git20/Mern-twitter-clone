# Twitter Clone

A full-stack Twitter clone built with the MERN stack (MongoDB, Express.js, React, Node.js). This project replicates core Twitter features including user authentication, posting, following, notifications, and profile management.

## Features

- **User Authentication**: Secure signup, login, and logout with JWT tokens
- **Post Management**: Create, like, comment, and delete posts
- **User Profiles**: View and edit user profiles with avatar uploads
- **Following System**: Follow/unfollow users and see their posts
- **Notifications**: Real-time notifications for likes, comments, and follows
- **Responsive Design**: Mobile-friendly UI built with Tailwind CSS and DaisyUI
- **Image Uploads**: Cloud storage integration with Cloudinary

## Tech Stack

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - ODM for MongoDB
- **JWT** - Authentication tokens
- **bcryptjs** - Password hashing
- **Cloudinary** - Image hosting
- **cookie-parser** - HTTP cookie handling
- **CORS** - Cross-origin resource sharing

### Frontend
- **React** - UI library
- **Vite** - Build tool and dev server
- **React Router** - Client-side routing
- **Tailwind CSS** - Utility-first CSS framework
- **DaisyUI** - Component library for Tailwind
- **React Hot Toast** - Notification library
- **React Icons** - Icon library
- **TanStack Query** - Data fetching and caching

## Prerequisites

- Node.js (v16 or higher)
- MongoDB (local installation or MongoDB Atlas)
- npm or yarn package manager

## Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/twitter-clone.git
   cd twitter-clone
   ```

2. **Install backend dependencies:**
   ```bash
   npm install
   ```

3. **Install frontend dependencies:**
   ```bash
   cd frontend
   npm install
   cd ..
   ```

4. **Set up environment variables:**

   Create a `.env` file in the root directory with the following variables:
   ```env
   MONGO_URI=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret_key
   CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
   CLOUDINARY_API_KEY=your_cloudinary_api_key
   CLOUDINARY_API_SECRET=your_cloudinary_api_secret
   NODE_ENV=development
   PORT=5000
   ```

## Usage

1. **Start the backend server:**
   ```bash
   npm run dev
   ```
   The backend will run on `http://localhost:5000`

2. **Start the frontend development server:**
   ```bash
   cd frontend
   npm run dev
   ```
   The frontend will run on `http://localhost:5173` (default Vite port)

3. **Build for production:**
   ```bash
   cd frontend
   npm run build
   npm run preview
   ```

## API Endpoints

### Authentication
- `POST /api/auth/signup` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout

### Users
- `GET /api/users/profile/:username` - Get user profile
- `POST /api/users/follow/:id` - Follow/unfollow user
- `GET /api/users/suggested` - Get suggested users

### Posts
- `GET /api/posts/all` - Get all posts
- `POST /api/posts/create` - Create new post
- `DELETE /api/posts/:id` - Delete post
- `POST /api/posts/like/:id` - Like/unlike post
- `POST /api/posts/comment/:id` - Comment on post

### Notifications
- `GET /api/notifications` - Get user notifications
- `DELETE /api/notifications/:id` - Delete notification

## Project Structure

```
twitter-clone/
├── backend/
│   ├── controllers/     # Route controllers
│   ├── db/             # Database connection
│   ├── lib/            # Utilities (token generation)
│   ├── middleware/     # Authentication middleware
│   ├── models/         # MongoDB schemas
│   ├── routes/         # API routes
│   └── server.js       # Main server file
├── frontend/
│   ├── public/         # Static assets
│   ├── src/
│   │   ├── components/ # Reusable components
│   │   ├── hooks/      # Custom React hooks
│   │   ├── pages/      # Page components
│   │   ├── utils/      # Utility functions
│   │   └── App.jsx     # Main app component
│   └── package.json
├── package.json        # Backend dependencies and scripts
└── README.md
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the ISC License - see the [LICENSE](LICENSE) file for details.

## Disclaimer

This project is for educational purposes only and is not affiliated with Twitter (now X). It is a demonstration of full-stack development skills using modern web technologies.
