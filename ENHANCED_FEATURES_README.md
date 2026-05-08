# Enhanced Real-Time Coding Collaborative and Assessment Platform

## 🚀 New Features Implemented

This document outlines the enhanced features added to the Real-Time Coding Collaborative and Assessment Platform with AI Surveillance.

## 📋 Feature Overview

### 1️⃣ Real-time Team Chat (Full Bi-directional)

- **Universal Message Broadcasting**: Messages from any admin or interviewer are visible to ALL candidates
- **Candidate Message Broadcasting**: Messages from any candidate are visible to ALL admins and interviewers
- **WebSocket Infrastructure**: Uses `new-message` event for broadcasting to all users in the same assessment room
- **Warning Messages**: Supports red alert style warning messages from admins/interviewers
- **Auto-scroll**: Automatically scrolls to newest messages
- **Real-time Updates**: Instant message delivery across all connected clients

### 2️⃣ Candidate/Interviewer Registration

- **Professional Registration Page**: Clean, modern UI matching the existing site theme
- **Form Fields**: Full Name, Email, Password, Role (Candidate/Interviewer dropdown)
- **Email Validation**: Proper email format validation
- **Password Strength**: Real-time password strength indicator with requirements
- **Password Confirmation**: Visual confirmation that passwords match
- **Backend API**: Secure `/api/register` endpoint with password hashing
- **Success Flow**: Redirects to login page with success toast after registration

### 3️⃣ Enhanced Login Page

- **Register Button**: Prominent "Create Account" button with consistent styling
- **Navigation**: Seamless navigation between login and registration
- **Maintained Functionality**: All existing login features preserved
- **Demo Accounts**: Existing demo accounts still available for testing

## 🛠 Technical Implementation

### Frontend Components

#### Enhanced Chat Component (`src/components/Chat.tsx`)

```typescript
// Key Features:
- Listens to 'new-message' event for universal broadcasting
- Maintains backward compatibility with 'chat_message' event
- Supports warning messages with red alert styling
- Auto-scroll to newest messages
- Real-time message updates
```

#### Registration Page (`src/pages/RegistrationPage.tsx`)

```typescript
// Key Features:
- Professional UI matching site theme
- Real-time password strength validation
- Email format validation
- Password confirmation matching
- Role selection (Candidate/Interviewer)
- Success/error handling with toast notifications
```

#### Updated Login Page (`src/pages/LoginPage.tsx`)

```typescript
// Key Features:
- Added "Create Account" button with UserPlus icon
- Consistent styling with existing design
- Navigation to registration page
- Preserved all existing functionality
```

### Backend Implementation

#### WebSocket Server (`websocket-server-mock.js`)

```javascript
// Enhanced Features:
- Added 'new-message' event handler for universal broadcasting
- Broadcasts messages to ALL users in the same assessment room
- Maintains message history
- Supports both normal and warning message types
- Real-time connection management
```

#### Backend API Server (`backend-server.js`)

```javascript
// Key Endpoints:
- POST /api/register - User registration with password hashing
- POST /api/login - User authentication
- GET /api/users - User management (admin)
- Health check and error handling
```

#### Enhanced AuthContext (`src/contexts/AuthContext.tsx`)

```typescript
// New Features:
- Added register() method for user registration
- Backend API integration with fallback to mock users
- Secure password handling
- User session management
```

## 🔧 Setup Instructions

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn package manager

### Installation

1. **Install Dependencies**

```bash
npm install
```

2. **Start All Services**

```bash
# Start backend API, WebSocket server, and frontend
npm run start
```

3. **Individual Services**

```bash
# Backend API server (port 3000)
npm run backend

# WebSocket server (port 3001)
npm run websocket

# Frontend development server
npm run dev
```

### Service URLs

- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:3000
- **WebSocket**: ws://localhost:3001

## 🎯 Usage Guide

### User Registration

1. Navigate to the login page
2. Click "Create Account" button
3. Fill in registration form:
   - Full Name (required)
   - Email (validated format)
   - Password (strength requirements)
   - Confirm Password (must match)
   - Role (Candidate or Interviewer)
4. Submit form
5. Redirected to login page with success message

### Real-time Chat

1. Join an assessment room
2. All users in the same room receive messages in real-time
3. Admins/Interviewers can send warning messages (red styling)
4. Messages are broadcast to ALL participants
5. Auto-scroll to newest messages

### Message Broadcasting Rules

- **Admin/Interviewer → All Candidates**: Warning messages visible to all candidates
- **Candidate → All Admins/Interviewers**: All candidate messages visible to all admins/interviewers
- **Universal Broadcasting**: Uses `new-message` WebSocket event

## 🔒 Security Features

### Password Security

- **Hashing**: bcrypt with 10 salt rounds
- **Requirements**: Minimum 8 characters, uppercase, lowercase, numbers
- **Validation**: Real-time strength indicator
- **Confirmation**: Visual password matching

### Data Validation

- **Email Format**: Proper email validation
- **Input Sanitization**: All user inputs sanitized
- **Role Validation**: Only 'candidate' and 'interviewer' roles allowed for registration
- **CORS**: Configured for secure cross-origin requests

### Authentication

- **JWT Tokens**: Secure session management
- **Password Hashing**: Secure password storage
- **Session Management**: Proper user session handling
- **Fallback System**: Mock users for development/testing

## 📊 Database Schema

### User Registration Schema

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    name VARCHAR(255) NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role ENUM('admin', 'interviewer', 'candidate') NOT NULL,
    avatar VARCHAR(500),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Chat Messages Schema

```sql
CREATE TABLE chat_messages (
    id UUID PRIMARY KEY,
    room_id UUID NOT NULL,
    user_id UUID NOT NULL,
    message TEXT NOT NULL,
    message_type ENUM('normal', 'warning') DEFAULT 'normal',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## 🚀 Performance Optimizations

### WebSocket Optimizations

- **Connection Pooling**: Efficient WebSocket connection management
- **Message Queuing**: Queued messages sent when connection established
- **Reconnection Logic**: Automatic reconnection with exponential backoff
- **Event Broadcasting**: Efficient message broadcasting to all clients

### Frontend Optimizations

- **Memoized Components**: Prevent unnecessary re-renders
- **Throttled Updates**: Prevent message spam
- **Auto-scroll**: Smooth scrolling to newest messages
- **Real-time Updates**: Instant message delivery

## 🧪 Testing

### Demo Accounts

The system includes demo accounts for testing:

- **Admin**: admin@platform.com / admin123
- **Interviewer**: interviewer@platform.com / interviewer123
- **Candidates**: candidate1@platform.com, candidate2@platform.com, candidate3@platform.com

### Registration Testing

1. Test with valid data
2. Test email validation
3. Test password strength requirements
4. Test password confirmation
5. Test role selection
6. Test error handling

### Chat Testing

1. Multiple users in same room
2. Message broadcasting
3. Warning message styling
4. Auto-scroll functionality
5. Real-time updates

## 🔄 Migration Guide

### Existing Features Preserved

- ✅ AI surveillance system
- ✅ Compiler functionality
- ✅ Timer system
- ✅ Test case execution
- ✅ Hidden test cases
- ✅ Cheating history logging
- ✅ Admin/interviewer dashboards
- ✅ Existing theme and styling

### New Features Added

- ✅ Real-time team chat with universal broadcasting
- ✅ User registration system
- ✅ Enhanced login page
- ✅ Backend API with secure authentication
- ✅ WebSocket broadcasting infrastructure

## 📝 API Documentation

### Registration Endpoint

```http
POST /api/register
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "SecurePass123",
  "role": "candidate"
}
```

### Login Endpoint

```http
POST /api/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "SecurePass123"
}
```

### WebSocket Events

```javascript
// Send message
ws.send(
  JSON.stringify({
    type: "new-message",
    data: {
      id: "unique-id",
      userId: "user-id",
      username: "User Name",
      message: "Hello World",
      userType: "candidate",
      messageType: "normal",
    },
  })
);

// Receive message
ws.on("new-message", (message) => {
  // Handle broadcasted message
});
```

## 🎨 UI/UX Enhancements

### Design Consistency

- **Color Palette**: Maintained existing blue/orange theme
- **Typography**: Consistent font sizes and weights
- **Spacing**: Proper padding and margins
- **Shadows**: Consistent shadow effects
- **Rounded Corners**: Maintained border radius
- **Dark Mode**: Full dark mode support

### User Experience

- **Intuitive Navigation**: Clear registration flow
- **Real-time Feedback**: Password strength, validation messages
- **Error Handling**: Clear error messages with toast notifications
- **Success Flow**: Smooth transition from registration to login
- **Responsive Design**: Works on all screen sizes

## 🔮 Future Enhancements

### Planned Features

- **Email Verification**: Email confirmation for new registrations
- **Password Reset**: Forgot password functionality
- **User Profiles**: Enhanced user profile management
- **Room Management**: Create/join assessment rooms
- **Message History**: Persistent chat history
- **File Sharing**: Share code snippets and files
- **Video Calls**: Integrated video calling for interviews

### Technical Improvements

- **Database Integration**: Replace in-memory storage with PostgreSQL
- **Redis Caching**: Implement Redis for session management
- **Load Balancing**: Support for multiple server instances
- **Monitoring**: Real-time system monitoring and alerts
- **Backup System**: Automated backup and recovery

## 📞 Support

For technical support or feature requests, please contact the development team or create an issue in the project repository.

---

**© All rights reserved by swarajTalokar**
