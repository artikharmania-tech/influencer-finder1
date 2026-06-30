# Influencer Finder Platform

Connect brands with influencers. A full-stack MERN-like application for discovering, collaborating, and managing influencer partnerships.

## Features

- **Influencer Profiles** — Detailed profiles with follower stats, engagement metrics, and social links
- **Search by Niche** — Filter influencers by niche, follower count, name, or bio keywords
- **Engagement Calculator** — Auto-calculated engagement rate based on avg likes/comments vs followers
- **Collaboration Requests** — Send, accept, or reject partnership requests with budgets
- **Real-time Chat** — In-app messaging with Socket.io for instant communication
- **Reviews & Ratings** — Rate and review collaborators after completed projects

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, React Router 6, Vite |
| Backend | Node.js, Express, SQL.js (SQLite) |
| Realtime | Socket.io |
| Auth | JWT (jsonwebtoken) + bcryptjs |

## Project Structure

```
influencer-finder/
├── server/                  # Backend
│   ├── src/
│   │   ├── index.js         # Express + Socket.io server
│   │   ├── database.js      # SQLite setup and helpers
│   │   ├── middleware/
│   │   │   └── auth.js      # JWT verification middleware
│   │   ├── routes/
│   │   │   ├── auth.js           # Register, login, profile
│   │   │   ├── influencers.js    # List, search, detail
│   │   │   ├── collaborations.js # CRUD collaboration requests
│   │   │   ├── chat.js           # Message endpoints
│   │   │   └── reviews.js        # Review CRUD
│   │   └── seed.js          # Database seed script
│   └── package.json
├── client/                  # Frontend
│   ├── src/
│   │   ├── App.jsx          # Router + route definitions
│   │   ├── main.jsx         # Entry point
│   │   ├── context/
│   │   │   └── AuthContext.jsx  # Auth state management
│   │   ├── components/
│   │   │   └── Navbar.jsx       # Navigation
│   │   └── pages/
│   │       ├── Home.jsx         # Landing page
│   │       ├── Login.jsx        # Sign in
│   │       ├── Register.jsx     # Sign up
│   │       ├── Dashboard.jsx    # User dashboard
│   │       ├── EditProfile.jsx  # Profile editor
│   │       ├── Influencers.jsx  # Browse all influencers
│   │       ├── InfluencerDetail.jsx # Single profile view
│   │       ├── Profile.jsx      # Public profile
│   │       ├── Collaborations.jsx # Request management
│   │       └── Chat.jsx         # Real-time messaging
│   ├── index.html
│   └── vite.config.js
└── README.md
```

## Getting Started

### Prerequisites

- Node.js 18+

### Installation

```bash
# Clone and enter the project
cd influencer-finder

# Install server dependencies
cd server
npm install

# Install client dependencies
cd ../client
npm install
```

### Running the Application

Start both the server and client in separate terminals:

```bash
# Terminal 1 — Backend (port 3001)
cd server
npm start

# Terminal 2 — Frontend (port 5173)
cd client
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

### Seed Database with Demo Data

With the server running, run:

```bash
cd server
node src/seed.js
```

This creates sample brands and influencers with realistic stats.

## API Endpoints

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/api/auth/register` | No | Create account |
| POST | `/api/auth/login` | No | Sign in |
| GET | `/api/auth/me` | Yes | Current user |
| PUT | `/api/auth/profile` | Yes | Update profile |
| GET | `/api/influencers` | No | List influencers |
| GET | `/api/influencers/niches` | No | Get all niches |
| GET | `/api/influencers/:id` | No | Influencer detail + reviews |
| POST | `/api/collaborations` | Yes | Send request |
| GET | `/api/collaborations` | Yes | List sent/received |
| PUT | `/api/collaborations/:id/status` | Yes | Accept/reject |
| GET | `/api/chat/conversations` | Yes | List chats |
| GET | `/api/chat/:userId` | Yes | Get messages |
| POST | `/api/chat/:userId` | Yes | Send message |
| POST | `/api/reviews` | Yes | Submit review |
| GET | `/api/reviews/user/:userId` | No | Get user reviews |

## License

MIT
