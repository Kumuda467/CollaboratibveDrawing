# Real-Time Collaborative Drawing Canvas

A premium, multi-user drawing application built with Node.js, Socket.io, and HTML5 Canvas.

## Features
- **Real-Time Sync**: Every stroke is immediately visible to all connected users.
- **Ghost Cursors**: See where others are drawing in real-time with named indicators.
- **Smart Undo**: Users can undo their own strokes without affecting others' work.
- **Coordinate Normalization**: Works across different screen sizes and resolutions.
- **Premium UI**: Glassmorphism toolbar, dark theme, and smooth animations.

## Setup Instructions

1. **Install Dependencies**:
   ```bash
   npm install
   ```

2. **Start the Server**:
   ```bash
   npm start
   ```
   Or for development with auto-reload:
   ```bash
   npm run dev
   ```

3. **Open in Browser**:
   Open `http://localhost:3000` in multiple tabs or windows to test the collaboration.

## Implementation Details
- **Backend**: Node.js + Express + Socket.io
- **Frontend**: Vanilla JS (ES Modules) + HTML5 Canvas
- **State Management**: Server-authoritative stroke history.
