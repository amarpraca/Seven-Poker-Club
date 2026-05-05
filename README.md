# Seven Poker Club - Private Group Web App

Welcome to Seven Poker Club! This is a modern, mobile-first poker game designed for private WhatsApp groups.

## Features
- **Phone Number Login**: Easy registration for friends.
- **Virtual Chips**: Every player starts with $1,000.
- **Elimination Mode**: If a player reaches $0, they are out!
- **Real-time Table**: Live betting and round updates.
- **Host Dashboard**: Administrative controls to start rounds and adjust balances.
- **Leaderboard**: Track who is winning in your group.
- **WhatsApp Integration**: Share and invite friends directly.

## To Run Locally
1. Install dependencies:
   ```bash
   npm install
   ```
2. Start development server:
   ```bash
   npm run dev
   ```

## To Deploy
1. Ensure your Firebase project is set up via the AI Studio Firebase tool.
2. Deploy the Firestore security rules:
   ```bash
   npm run deploy:rules
   ```
3. Build the production app:
   ```bash
   npm run build
   ```

## Note
- This application uses **virtual chips only**.
- There is no real-money gambling or payment integration.
- The app is designed primarily for mobile phone browsers.
