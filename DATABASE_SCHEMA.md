# Database Schema for Real-Time Coding Collaborative and Assessment Platform

## Overview
This document outlines the database schema changes required for the enhanced platform with user registration and real-time messaging features.

## Database Tables

### 1. Users Table
Stores user information including registration details and authentication data.

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    name VARCHAR(255) NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role ENUM('admin', 'interviewer', 'candidate') NOT NULL,
    avatar VARCHAR(500),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE,
    last_login TIMESTAMP NULL
);

-- Indexes
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_role ON users(role);
CREATE INDEX idx_users_created_at ON users(created_at);
```

### 2. Assessment Rooms Table
Manages assessment sessions and room information.

```sql
CREATE TABLE assessment_rooms (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    description TEXT,
    created_by UUID NOT NULL REFERENCES users(id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE,
    settings JSON
);

-- Indexes
CREATE INDEX idx_assessment_rooms_created_by ON assessment_rooms(created_by);
CREATE INDEX idx_assessment_rooms_created_at ON assessment_rooms(created_at);
```

### 3. Room Participants Table
Tracks which users are participating in which assessment rooms.

```sql
CREATE TABLE room_participants (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    room_id UUID NOT NULL REFERENCES assessment_rooms(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    joined_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    role ENUM('admin', 'interviewer', 'candidate') NOT NULL,
    is_active BOOLEAN DEFAULT TRUE,
    
    UNIQUE(room_id, user_id)
);

-- Indexes
CREATE INDEX idx_room_participants_room_id ON room_participants(room_id);
CREATE INDEX idx_room_participants_user_id ON room_participants(user_id);
CREATE INDEX idx_room_participants_role ON room_participants(role);
```

### 4. Chat Messages Table
Stores all chat messages for real-time communication.

```sql
CREATE TABLE chat_messages (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    room_id UUID NOT NULL REFERENCES assessment_rooms(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    message TEXT NOT NULL,
    message_type ENUM('normal', 'warning') DEFAULT 'normal',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_deleted BOOLEAN DEFAULT FALSE
);

-- Indexes
CREATE INDEX idx_chat_messages_room_id ON chat_messages(room_id);
CREATE INDEX idx_chat_messages_user_id ON chat_messages(user_id);
CREATE INDEX idx_chat_messages_created_at ON chat_messages(created_at);
CREATE INDEX idx_chat_messages_type ON chat_messages(message_type);
```

### 5. Cheating Alerts Table
Stores surveillance and cheating detection alerts.

```sql
CREATE TABLE cheating_alerts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    room_id UUID NOT NULL REFERENCES assessment_rooms(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    alert_type VARCHAR(100) NOT NULL,
    severity ENUM('low', 'medium', 'high') NOT NULL,
    description TEXT,
    evidence_data JSON,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_resolved BOOLEAN DEFAULT FALSE,
    resolved_by UUID REFERENCES users(id),
    resolved_at TIMESTAMP NULL
);

-- Indexes
CREATE INDEX idx_cheating_alerts_room_id ON cheating_alerts(room_id);
CREATE INDEX idx_cheating_alerts_user_id ON cheating_alerts(user_id);
CREATE INDEX idx_cheating_alerts_severity ON cheating_alerts(severity);
CREATE INDEX idx_cheating_alerts_created_at ON cheating_alerts(created_at);
CREATE INDEX idx_cheating_alerts_resolved ON cheating_alerts(is_resolved);
```

### 6. User Sessions Table
Tracks active user sessions for WebSocket connections.

```sql
CREATE TABLE user_sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    room_id UUID REFERENCES assessment_rooms(id) ON DELETE CASCADE,
    session_token VARCHAR(255) UNIQUE NOT NULL,
    websocket_id VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_activity TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE,
    ip_address VARCHAR(45),
    user_agent TEXT
);

-- Indexes
CREATE INDEX idx_user_sessions_user_id ON user_sessions(user_id);
CREATE INDEX idx_user_sessions_room_id ON user_sessions(room_id);
CREATE INDEX idx_user_sessions_token ON user_sessions(session_token);
CREATE INDEX idx_user_sessions_active ON user_sessions(is_active);
```

## API Endpoints

### Authentication Endpoints
- `POST /api/register` - User registration
- `POST /api/login` - User login
- `POST /api/logout` - User logout
- `GET /api/users` - Get all users (admin only)

### Chat Endpoints
- `GET /api/rooms/:roomId/messages` - Get chat history
- `POST /api/rooms/:roomId/messages` - Send message
- `GET /api/rooms/:roomId/participants` - Get room participants

### Assessment Endpoints
- `GET /api/rooms` - Get assessment rooms
- `POST /api/rooms` - Create assessment room
- `GET /api/rooms/:roomId` - Get room details
- `POST /api/rooms/:roomId/join` - Join room
- `POST /api/rooms/:roomId/leave` - Leave room

### Surveillance Endpoints
- `GET /api/rooms/:roomId/alerts` - Get cheating alerts
- `POST /api/rooms/:roomId/alerts` - Create alert
- `PUT /api/alerts/:alertId/resolve` - Resolve alert

## WebSocket Events

### Client to Server Events
- `auth` - Authenticate user
- `join-room` - Join assessment room
- `leave-room` - Leave assessment room
- `new-message` - Send chat message
- `typing` - User typing indicator
- `cheating-alert` - Report cheating incident

### Server to Client Events
- `new-message` - Broadcast new chat message
- `user-joined` - User joined room
- `user-left` - User left room
- `cheating-alert` - New cheating alert
- `typing` - User typing indicator
- `room-update` - Room information update

## Security Considerations

### Password Security
- Passwords are hashed using bcrypt with salt rounds of 10
- Minimum password requirements: 8 characters, uppercase, lowercase, numbers
- Password reset functionality (to be implemented)

### Data Validation
- Email format validation
- Input sanitization for all text fields
- SQL injection prevention using parameterized queries
- XSS protection for user-generated content

### Access Control
- Role-based access control (RBAC)
- JWT tokens for session management
- Rate limiting on API endpoints
- CORS configuration for frontend access

## Migration Scripts

### Initial Setup
```sql
-- Create database
CREATE DATABASE coding_platform;

-- Create extensions
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- Create enum types
CREATE TYPE user_role AS ENUM ('admin', 'interviewer', 'candidate');
CREATE TYPE message_type AS ENUM ('normal', 'warning');
CREATE TYPE alert_severity AS ENUM ('low', 'medium', 'high');
```

### Sample Data
```sql
-- Insert admin user
INSERT INTO users (email, name, password_hash, role) VALUES 
('admin@platform.com', 'Swaraj Talokar', '$2a$10$92IXUNpkjO0rOQ5byMi.Ye4oKoEa3Ro9llC/.og/at2.uheWG/igi', 'admin');

-- Insert sample assessment room
INSERT INTO assessment_rooms (name, description, created_by) VALUES 
('Sample Assessment', 'Test assessment room', (SELECT id FROM users WHERE email = 'admin@platform.com'));
```

## Performance Optimizations

### Database Indexes
- Composite indexes for common query patterns
- Partial indexes for active records only
- Covering indexes for frequently accessed columns

### Caching Strategy
- Redis for session storage
- In-memory caching for frequently accessed data
- WebSocket connection pooling

### Monitoring
- Query performance monitoring
- Connection pool monitoring
- Real-time metrics for WebSocket connections
- Alert system for system health

## Backup and Recovery

### Backup Strategy
- Daily full database backups
- Incremental backups every 6 hours
- Point-in-time recovery capability
- Cross-region backup replication

### Disaster Recovery
- Automated failover procedures
- Data replication across multiple regions
- Recovery time objective (RTO): 4 hours
- Recovery point objective (RPO): 1 hour
