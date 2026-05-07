# 🔐 Encrypt - Multi Live Video Conferencing Platform

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Node.js](https://img.shields.io/badge/Node.js-v16+-green)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-18+-blue)](https://reactjs.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-13+-336791)](https://www.postgresql.org/)

A full-featured, enterprise-grade video conferencing platform built with modern web technologies. Support for multi-participant meetings, screen sharing, recording, real-time chat, and comprehensive analytics.

## ✨ Features

### Core Video Conferencing
- 🎥 Multi-participant video conferencing (up to 100 participants)
- 🔊 High-quality audio/video streaming with WebRTC
- 📱 Responsive design - works on desktop, tablet, and mobile
- 🌓 Dark mode support
- 🎨 Customizable UI with professional design

### Meeting Controls
- 🔇 Mute/Unmute audio
- 📹 Enable/Disable video camera
- 👥 Participant list with status indicators
- ✋ Hand raise functionality
- 🚪 Host controls (remove participants, end meeting)
- 🔒 Private room with access codes

### Advanced Features
- 🖥️ Screen sharing (full screen or application window)
- 🎬 Meeting recording (MP4, WebM formats)
- 💬 Real-time text chat with emoji support
- 📊 Meeting analytics and statistics
- 📋 Call history and user profiles
- 🔐 End-to-end encryption ready

### Security
- 🔑 JWT-based authentication
- 🔐 bcrypt password hashing
- 🛡️ TLS 1.3 encryption
- 🚫 SQL injection prevention
- 🔒 XSS protection
- ⏱️ Rate limiting

## 🚀 Quick Start

### Prerequisites
- Node.js v16 or higher
- PostgreSQL 13 or higher
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/happygovernor9-starr/encrypt.git
   cd encrypt
   ```

2. **Setup Backend**
   ```bash
   cd backend
   npm install
   cp .env.example .env
   # Edit .env with your configuration
   npm run migrate
   npm start
   ```

3. **Setup Frontend**
   ```bash
   cd frontend
   npm install
   cp .env.example .env
   # Edit .env with backend URL
   npm start
   ```

4. **Access the application**
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:5000

### Using Docker

```bash
docker-compose up -d
```

This will start:
- Frontend on http://localhost:3000
- Backend API on http://localhost:5000
- PostgreSQL on localhost:5432

## 📖 Documentation

- **[API Documentation](./docs/API.md)** - Complete REST API reference
- **[Setup Guide](./docs/SETUP.md)** - Detailed installation and configuration
- **[Security Guide](./docs/SECURITY.md)** - Security policies and best practices
- **[Permissions Guide](./docs/PERMISSIONS.md)** - User roles and access control
- **[Changelog](./CHANGELOG.md)** - Version history and roadmap

## 🏗️ Tech Stack

### Frontend
- React 18+
- Redux for state management
- Tailwind CSS for styling
- Socket.io for real-time communication
- WebRTC for peer-to-peer video
- Axios for HTTP requests

### Backend
- Node.js with Express
- PostgreSQL database
- Socket.io for WebSocket communication
- JWT for authentication
- bcrypt for password hashing

## 📝 Configuration

Create `.env` files in both backend and frontend directories with appropriate settings.

## 🔐 Security

Encrypt implements industry-standard security practices including HTTPS/TLS 1.3, JWT tokens, bcrypt hashing, CORS protection, and rate limiting.

## 📄 License

This project is licensed under the MIT License - see [LICENSE](./LICENSE) file for details.

## 🆘 Support

- 📚 Read the [Documentation](./docs/)
- 🐛 Report bugs via [GitHub Issues](https://github.com/happygovernor9-starr/encrypt/issues)

---

**Made with ❤️ for seamless video conferencing**
