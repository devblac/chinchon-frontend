# Chinchón Frontend

A modern web implementation of the classic Argentinian card game **Chinchón**, built with React and WebAssembly.

## 🎮 About Chinchón

Chinchón is a turn-based, 1v1 Spanish card game played with the traditional 40-card Spanish deck (without 8s and 9s). Players try to form runs and sets to minimize penalty points, and the game ends when a player reaches or passes a certain point limit (commonly 100).

### Game Rules

#### Setup
- Each player is dealt 7 cards
- The rest of the deck forms the draw pile
- One card is placed face-up to start the discard pile

#### Turns
1. **Draw Phase**: Player must either take the top card from the discard pile OR draw one card from the deck
2. **Discard Phase**: Player must discard one card face-up onto the discard pile
3. **Optional**: After drawing and before discarding, a player may declare "Chinchón" if they can lay down all their cards in valid groups/runs

#### Valid Groups
- **Runs (Escalas)**: 3 or more consecutive cards of the same suit (e.g., 4-5-6 of cups)
- **Sets (Tríos/Cuartetos)**: 3 or 4 cards of the same rank but different suits (e.g., 7 of coins, 7 of cups, 7 of swords)
- **Special case**: A "Chinchón" is a run of 7 consecutive cards of the same suit, which ends the game immediately

#### Scoring
- At the end of a round, cards not used in valid groups count as penalty points
- Face cards count as 10 points, Ace counts as 1
- If a player closes with all cards grouped, the opponent gets 10 extra penalty points
- If a player declares "Chinchón", they win immediately
- Rounds repeat until one player reaches or exceeds 100 points

## 🏗️ Architecture

This project follows the same architecture as the original Truco implementation:

- **Frontend**: React application with modern UI components
- **Backend**: Go game engine compiled to WebAssembly
- **Communication**: JavaScript-WebAssembly bridge for game state management
- **Styling**: CSS with responsive design for mobile and desktop

## 🚀 Getting Started

### Prerequisites
- Node.js 16+
- Go 1.19+ (for backend development)
- TinyGo (for WebAssembly compilation)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/devblac/chinchon-frontend.git
cd chinchon-frontend
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

The game will be available at `http://localhost:3000`

## 🔧 Development

### Building the Backend (Go to WebAssembly)

If you need to modify the game logic:

1. Install TinyGo:
```bash
# macOS
brew install tinygo

# Other platforms: https://tinygo.org/getting-started/install/
```

2. Compile the Go backend:
```bash
make compile_library
```

This will generate the WebAssembly file in `public/wasm/wasm.wasm`

### Project Structure

```
src/
├── components/          # React components
│   ├── ActionButtons.js # Game action buttons
│   ├── App.js          # Main application component
│   ├── Card.js         # Card display component
│   ├── DiscardPile.js  # Discard pile component
│   ├── DrawPile.js     # Draw pile component
│   ├── Hand.js         # Player hand component
│   └── PlayerSection.js # Player info display
├── gameState.js        # Game state management
├── audio.js           # Audio system
└── styles/            # CSS stylesheets

Backend (separate repository):
├── main_wasm.go       # WebAssembly entry point
├── game.go           # Core game logic
└── go.mod            # Go module definition
```

## 🎯 Features

- **Single Player**: Play against an AI bot
- **Real-time Gameplay**: Smooth turn-based interactions
- **Audio Feedback**: Sound effects for game actions
- **Responsive Design**: Works on desktop and mobile
- **WebAssembly Backend**: High-performance game logic
- **Extensible Architecture**: Easy to add new features

## 🤝 Contributing

Contributions are welcome! The project is designed to be easily extensible:

- Add new bot strategies
- Implement multiplayer support
- Create new UI themes
- Add sound effects and animations

## 📄 License

MIT License - see LICENSE file for details.

## 🙏 Acknowledgments

- Based on the original Truco implementation by Mariano Gappa
- Dedicated to preserving traditional Argentinian card games
- Built with modern web technologies for accessibility

## 🎲 Game Variants

This implementation follows the classic Chinchón rules. Common variations include:
- Different point limits (50, 100, 150 points)
- Alternative scoring systems
- Different group formation rules

---

**¡Buena suerte!** (Good luck!) 🎮
