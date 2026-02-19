# Netflix Clone Pro

A full-stack Netflix-style movie streaming web application built with React, Node.js, Express, PostgreSQL, and TMDb API.

## Features

- **Landing Page**: Netflix-style hero banner with trending movie backdrop
- **Authentication**: JWT-based auth with bcrypt password hashing
- **Movie Categories**: Trending, Top Rated, Popular, Upcoming
- **Horizontal Scrolling**: Smooth scrollable movie rows with navigation arrows
- **Responsive Design**: Mobile-friendly Netflix dark theme UI
- **Protected Routes**: Authenticated access to movie content
- **Loading Skeletons**: Smooth loading states while fetching data

## Tech Stack

### Frontend
- React (Vite)
- Tailwind CSS
- React Router DOM
- Axios

### Backend
- Node.js
- Express.js
- PostgreSQL (Aiven.io)
- JWT Authentication
- bcrypt

### External APIs
- TMDb (The Movie Database) API

## Project Structure

```
netflix-clone-pro/
├── client/                 # React Frontend
│   ├── src/
│   │   ├── components/    # React Components
│   │   │   ├── Navbar.jsx
│   │   │   ├── Banner.jsx
│   │   │   ├── Row.jsx
│   │   │   └── MovieCard.jsx
│   │   ├── pages/         # Page Components
│   │   │   ├── Login.jsx
│   │   │   ├── Register.jsx
│   │   │   └── Home.jsx
│   │   ├── services/      # API Services
│   │   │   └── api.js
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   ├── .env.example
│   ├── package.json
│   ├── tailwind.config.js
│   └── postcss.config.js
├── server/                 # Node.js Backend
│   ├── config/
│   │   └── db.js          # Database connection
│   ├── middleware/
│   │   └── authMiddleware.js
│   ├── routes/
│   │   ├── auth.js        # Auth routes
│   │   └── movies.js      # Movie routes
│   ├── server.js
│   ├── database.sql       # Database schema
│   ├── .env.example
│   └── package.json
└── README.md
```

## Prerequisites

- Node.js (v16 or higher)
- PostgreSQL database (Aiven.io recommended)
- TMDb API account

## Setup Instructions

### 1. Clone and Navigate to Project

```bash
cd netflix-clone-pro
```

### 2. Database Setup (Aiven PostgreSQL)

1. Go to [Aiven.io](https://aiven.io) and create a free PostgreSQL database
2. Once created, get your connection details:
   - Host
   - Port
   - Database name
   - Username
   - Password
3. Connect to your database and run the schema:
   ```bash
   # Using psql or any PostgreSQL client
   psql "YOUR_DATABASE_URL" -f server/database.sql
   ```

### 3. TMDb API Setup

1. Go to [TMDb](https://www.themoviedb.org/)
2. Create an account and sign in
3. Go to Settings > API
4. Request an API key (Developer option)
5. Copy your API Read Access Token

### 4. Backend Setup

```bash
cd server

# Install dependencies
npm install

# Create .env file
cp .env.example .env

# Edit .env with your credentials:
# DATABASE_URL=postgres://username:password@host:port/database
# JWT_SECRET=your_super_secret_key
# TMDB_ACCESS_TOKEN=your_tmdb_access_token
# PORT=5000

# Start the server
npm run dev
```

### 5. Frontend Setup

Open a new terminal:

```bash
cd client

# Install dependencies
npm install

# Create .env file
cp .env.example .env

# Edit .env:
# VITE_API_URL=http://localhost:5000/api

# Start the development server
npm run dev
```

### 6. Access the Application

- Frontend: http://localhost:5173
- Backend API: http://localhost:5000

## Environment Variables

### Backend (.env)

```env
# Database Configuration (Aiven PostgreSQL)
DATABASE_URL=postgres://username:password@host:port/database

# JWT Secret (generate a strong random string)
JWT_SECRET=your_super_secret_jwt_key_here

# TMDB API Configuration
TMDB_ACCESS_TOKEN=your_tmdb_access_token_here

# Server Configuration
PORT=5000
```

### Frontend (.env)

```env
VITE_API_URL=http://localhost:5000/api
```

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user

### Movies (Protected)
- `GET /api/movies/trending` - Get trending movies
- `GET /api/movies/top-rated` - Get top rated movies
- `GET /api/movies/popular` - Get popular movies
- `GET /api/movies/upcoming` - Get upcoming movies
- `GET /api/movies/:id` - Get movie details
- `GET /api/movies/search/:query` - Search movies

## Database Schema

### Users Table

| Column | Type | Description |
|--------|------|-------------|
| id | UUID | Primary Key |
| full_name | VARCHAR(255) | User's full name |
| email | VARCHAR(255) | Unique email |
| phone | VARCHAR(20) | Phone number (optional) |
| address | TEXT | Address (optional) |
| password_hash | TEXT | Bcrypt hashed password |
| created_at | TIMESTAMP | Creation timestamp |

## Available Scripts

### Backend
```bash
npm start      # Start production server
npm run dev    # Start development server with nodemon
```

### Frontend
```bash
npm run dev      # Start development server
npm run build    # Build for production
npm run preview  # Preview production build
```

## Features Implemented

- [x] Netflix-style landing page with hero banner
- [x] User registration with full profile
- [x] JWT-based authentication
- [x] bcrypt password hashing
- [x] Protected routes
- [x] Horizontal scrollable movie rows
- [x] Hover effects on movie cards
- [x] Loading skeletons
- [x] Responsive design
- [x] Logout functionality
- [x] Error handling
- [x] PostgreSQL database integration
- [x] TMDb API integration

## Troubleshooting

### Database Connection Issues
- Verify your DATABASE_URL format
- Ensure SSL is enabled for Aiven connections
- Check if IP is whitelisted in Aiven

### TMDb API Issues
- Verify your access token is correct
- Check if you have API access enabled
- Review TMDb rate limits

### CORS Issues
- Ensure backend CORS is configured correctly
- Check if frontend API URL matches backend port

## License

This project is for educational purposes only.

## Credits

- Movie data provided by [TMDb](https://www.themoviedb.org/)
- UI inspired by Netflix
