# TOPA Games

**Developer:** Nazam Topa

A production-ready online multiplayer game platform featuring real-time multiplayer games with a focus on traditional South Asian board games.

## Version 1.0 Features

### 🎲 Ludo Game
- **Modes:** 2-player and 4-player
- **Private Rooms:** Create and join with room codes
- **Real-time Gameplay:** Play with friends online
- **Animations:** Smooth dice roll and token movement
- **Game Logic:** Complete turn system and winner detection

### 🏠 Game Lobby
- Create and join game rooms
- Enter player names
- Share room codes easily
- Waiting room before game starts

### 💬 Chat
- In-game text chat within rooms
- Safe, moderated basic messaging

### 🌍 Multi-language Support
- English
- Urdu
- Punjabi
- Hindi
- Extensible for future languages

### 🎨 Design
- Mobile-first responsive design
- Clean, colorful game UI
- TOPA branding throughout
- Large, readable buttons
- Home screen with TOPA Games logo

### 🎮 Future Games (Coming Soon)
- Chess
- Cards
- Barah Goti
- Carrom

## Technical Stack

- **Frontend:** React + TypeScript
- **Real-time Communication:** Socket.io
- **Backend:** Node.js + Express
- **Database:** MongoDB
- **State Management:** Redux
- **Styling:** Tailwind CSS + Custom CSS
- **PWA:** Workbox for installable web app

## Requirements

- **Real-time Multiplayer:** WebSocket-based gameplay
- **Responsive:** iPhone and Android optimized
- **PWA:** Installable on mobile devices
- **Local Storage:** Basic game history
- **No Gambling:** Completely free-to-play

## Getting Started

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn
- MongoDB (local or cloud instance)

### Installation

```bash
# Clone the repository
git clone https://github.com/nazamtopasaith/Nazam-Hussain-.git
cd Nazam-Hussain-

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env
```

### Development

```bash
# Start development server
npm run dev

# The app will be available at http://localhost:3000
```

### Build

```bash
# Build for production
npm run build

# Start production server
npm start
```

## Project Structure

```
├── public/              # Static assets
├── src/
│   ├── components/     # React components
│   ├── pages/          # Page components
│   ├── services/       # API and socket services
│   ├── store/          # Redux store
│   ├── utils/          # Utility functions
│   ├── styles/         # Global styles
│   ├── i18n/           # Internationalization
│   └── App.tsx         # Main app component
├── server/
│   ├── routes/         # API routes
│   ├── controllers/    # Route controllers
│   ├── models/         # MongoDB models
│   ├── middleware/     # Express middleware
│   ├── socket/         # Socket.io handlers
│   └── server.ts       # Express server
├── .env.example        # Environment variables template
├── package.json        # Dependencies
└── README.md          # This file
```

## Game Rules - Ludo

### Setup
- 2 or 4 players
- Each player has 4 tokens
- 1 die roll per turn

### Objective
- Move all tokens from home to finish
- First to get all tokens to finish wins

### Gameplay
1. Roll die to get turn
2. Move token according to die value
3. Land on opponent's token to send it home
4. Reach finish to win

## Deployment

### Docker
```bash
npm run docker:build
npm run docker:run
```

### Live URL
[Production deployment URL will be added after publishing]

## License

MIT

## Contact

For inquiries about TOPA Games, contact the developer.

---

**TOPA Games** - Play, Connect, Win!
