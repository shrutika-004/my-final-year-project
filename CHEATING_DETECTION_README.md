# Enhanced AI Surveillance/Cheating Detection System

This document describes the comprehensive AI surveillance and cheating detection system integrated into the Assessment platform.

## 🚀 Enhanced Features

### 1. **Advanced Face Detection**

- **Single Face Monitoring**: Ensures only one person is taking the assessment
- **Multiple Face Detection**: Alerts when multiple faces are detected (proxy test-taking)
- **No Face Detection**: Alerts when no face is detected for extended periods
- **Eye Movement Tracking**: Detects if gaze repeatedly moves away for >3 seconds
- **Webcam Access**: Automatically requests webcam permissions

### 2. **Voice Detection & Analysis**

- **Microphone Monitoring**: Detects multiple voices or high speech activity
- **Voice Pattern Analysis**: Identifies suspicious voice patterns
- **Real-time Audio Processing**: Continuous monitoring during assessment

### 3. **Copy/Paste Monitoring**

- **Global Copy/Paste Detection**: Tracks copy/paste operations across the page
- **Editor-Specific Monitoring**: Special monitoring for Monaco code editor
- **High-Severity Alerts**: Code copying/pasting triggers immediate alerts

### 4. **Idle Detection System**

- **Activity Tracking**: Monitors mouse, keyboard, and touch activity
- **60-Second Idle Warning**: Alerts when user is inactive for extended periods
- **Automatic Reset**: Timer resets on any user activity

### 5. **Keyboard Shortcut Detection**

- **Suspicious Shortcuts**: Detects developer tools, console, view source, etc.
- **Comprehensive Coverage**: F12, Ctrl+Shift+I, Ctrl+U, Alt+Tab, Windows+D, etc.
- **Real-time Monitoring**: Instant detection and alerting

### 6. **Session Snapshots**

- **Automatic Capture**: Takes webcam snapshots every 30 seconds
- **Backend Integration**: Sends snapshots to `/api/session-snapshots`
- **Evidence Collection**: Provides visual evidence for cheating incidents

### 7. **Real-Time Admin & Interviewer Notifications**

- **WebSocket Support**: Instant real-time notifications (preferred)
- **Fallback HTTP**: POST requests to admin/interviewer endpoints
- **Multiple Endpoints**:
  - `/api/admin/cheating-alert`
  - `/api/interviewer/cheating-alert`
  - `/api/cheating-alert`

### 8. **Floating Proctor Panel**

- **Real-time Status**: Shows all surveillance system status
- **Live Alerts**: Displays recent cheating alerts
- **Collapsible Interface**: Minimizes to save screen space
- **Admin/Interviewer View**: Visible only to authorized personnel

### 9. **Offline Support & Local Backup**

- **Local Storage**: Stores alerts in localStorage when offline
- **Automatic Sync**: Sends pending alerts when connection restored
- **Data Persistence**: No data loss during network issues

## 🔧 Implementation Details

### Files Created/Modified

1. **`src/utils/cheating-detector.ts`** - Enhanced core detection logic
2. **`src/components/ProctorPanel.tsx`** - Floating proctor panel component
3. **`src/pages/Assessment.tsx`** - Integration with assessment component
4. **`index.html`** - Added face-api.js CDN script

### Configuration Options

```typescript
{
  userId: string,                    // Current user ID
  username?: string,                 // User display name
  faceDetectionEnabled: boolean,     // Enable webcam-based detection
  eyeTrackingEnabled: boolean,       // Enable eye movement tracking
  voiceDetectionEnabled: boolean,    // Enable microphone monitoring
  copyPasteMonitoring: boolean,      // Enable copy/paste detection
  idleDetection: boolean,            // Enable idle activity detection
  keyboardShortcutDetection: boolean, // Enable keyboard shortcut monitoring
  sessionSnapshots: boolean,         // Enable automatic snapshots
  noFaceTimeout: 10000,             // 10 seconds without face detection
  idleTimeout: 60000,               // 60 seconds idle warning
  eyeTrackingTimeout: 3000,         // 3 seconds fixed gaze detection
  snapshotInterval: 30000,          // 30 seconds between snapshots
  alertEndpoint: string,            // Main alert endpoint
  adminAlertEndpoint: string,       // Admin notification endpoint
  interviewerAlertEndpoint: string, // Interviewer notification endpoint
  sessionSnapshotEndpoint: string,  // Snapshot upload endpoint
  websocketUrl?: string            // Real-time WebSocket URL
}
```

## 📡 Backend Integration

### Alert Payload Structure

```json
{
  "userId": "user123",
  "username": "john.doe",
  "timestamp": "2024-01-01T12:00:00.000Z",
  "reason": "Tab switch detected",
  "severity": "high",
  "details": {
    "additionalInfo": "context-specific data"
  },
  "snapshotUrl": "data:image/jpeg;base64,..." // Optional
}
```

### Session Snapshot Payload

```json
{
  "userId": "user123",
  "username": "john.doe",
  "timestamp": "2024-01-01T12:00:00.000Z",
  "snapshotUrl": "data:image/jpeg;base64,..."
}
```

### WebSocket Message Format

```json
{
  "type": "cheating-alert",
  "data": {
    "userId": "user123",
    "username": "john.doe",
    "timestamp": "2024-01-01T12:00:00.000Z",
    "reason": "Multiple faces detected",
    "severity": "high"
  }
}
```

## 🎯 User Experience

### Proctor Panel Features

- **Status Indicators**: Real-time status of all surveillance systems
- **Alert History**: Recent alerts with timestamps and severity levels
- **Network Status**: WebSocket connection indicator
- **System Clock**: Current time display
- **Collapsible Design**: Minimizes to shield icon when collapsed
- **Alert Counter**: Shows number of pending alerts when collapsed

### Alert Notifications

- **Visual Alerts**: Color-coded notifications (Yellow/Orange/Red)
- **Auto-dismiss**: Alerts disappear after 5 seconds
- **Manual Dismiss**: Users can close alerts manually
- **Severity Levels**:
  - **Low (Yellow)**: Minor violations (idle, window focus regained)
  - **Medium (Orange)**: Moderate violations (no face, voice patterns, copy/paste)
  - **High (Red)**: Serious violations (tab switch, multiple faces, keyboard shortcuts)

## 🔒 Privacy & Security

### Data Collection & Processing

- **Local Processing**: All detection happens locally in the browser
- **No Video Storage**: Video data is not stored or transmitted
- **Minimal Metadata**: Only alert information is sent to backend
- **Snapshot Compression**: Images are compressed before transmission
- **Secure Transmission**: All data sent via HTTPS/WebSocket

### Permission Requirements

- **Webcam Access**: Required for face detection and snapshots
- **Microphone Access**: Required for voice detection
- **Browser Permissions**: Standard browser security prompts

## 🛠️ Setup & Configuration

### Dependencies

- **face-api.js**: Automatically loaded via CDN
- **WebRTC APIs**: For webcam and microphone access
- **WebSocket**: For real-time notifications (optional)
- **localStorage**: For offline alert storage

### Browser Compatibility

- **Modern Browsers**: Chrome, Firefox, Safari, Edge (latest versions)
- **HTTPS Required**: For webcam/microphone access in production
- **WebRTC Support**: Required for media device access

### Environment Variables

```env
# WebSocket Configuration
REACT_APP_WEBSOCKET_URL=ws://localhost:3001/ws

# API Endpoints
REACT_APP_ALERT_ENDPOINT=/api/cheating-alert
REACT_APP_ADMIN_ALERT_ENDPOINT=/api/admin/cheating-alert
REACT_APP_INTERVIEWER_ALERT_ENDPOINT=/api/interviewer/cheating-alert
REACT_APP_SESSION_SNAPSHOT_ENDPOINT=/api/session-snapshots
```

## 🔧 Troubleshooting

### Common Issues & Solutions

1. **Webcam Access Denied**

   - System continues without face detection
   - Other detection methods remain active
   - User receives low-severity alert
   - Console logs clear warning message

2. **Microphone Access Denied**

   - Voice detection is disabled
   - All other features continue working
   - No impact on assessment functionality
   - Console logs clear warning message

3. **WebSocket Connection Failed**

   - Falls back to HTTP POST requests
   - Alerts are still sent to backend
   - No data loss occurs
   - Console logs connection status

4. **Face-api.js Not Loading**

   - Check internet connection
   - Verify CDN script accessibility
   - System gracefully degrades
   - Console logs loading status

5. **Performance Issues**
   - Face detection: Every 1 second
   - Eye tracking: Every 1 second
   - Voice analysis: Every 100ms
   - Snapshots: Every 30 seconds
   - Minimal CPU usage with optimizations

### Testing & Debugging

#### Console Logging

All detection events are logged to the browser console for debugging:

- `console.log("Starting AI surveillance system...")`
- `console.log("Multiple faces detected - possible proxy test-taking")`
- `console.log("High speech volume detected for extended period")`
- `console.log("Code paste detected in editor")`

#### Test Script

Use the included test script (`src/utils/test-surveillance.js`) to verify functionality:

```javascript
// In browser console:
testAlert("Test message", "high");
```

#### Manual Testing

1. **Face Detection**: Cover/uncover webcam
2. **Voice Detection**: Speak loudly or have multiple voices
3. **Copy/Paste**: Use Ctrl+C/Ctrl+V in editor
4. **Keyboard Shortcuts**: Press F12, Ctrl+Shift+I
5. **Tab Switch**: Switch to another tab
6. **Idle Detection**: Stop activity for 60 seconds

## 🚀 Performance Optimizations

### Detection Intervals

- **Face Detection**: 1 second intervals
- **Eye Tracking**: 1 second intervals
- **Voice Analysis**: 100ms intervals
- **Session Snapshots**: 30 second intervals
- **Idle Detection**: 60 second timeout
- **Activity Tracking**: Real-time events

### Memory Management

- **Alert History**: Limited to last 10 alerts in proctor panel
- **Local Storage**: Automatic cleanup of old alerts
- **Video Streams**: Proper cleanup on component unmount
- **Audio Context**: Automatic closure when stopping

## 🔮 Future Enhancements

### Planned Features

1. **Machine Learning Integration**

   - Advanced pattern recognition
   - Behavioral analysis
   - Predictive cheating detection

2. **Enhanced Audio Analysis**

   - Speech-to-text monitoring
   - Background noise detection
   - Multiple speaker identification

3. **Advanced Eye Tracking**

   - Gaze path analysis
   - Screen region monitoring
   - Attention span measurement

4. **Network Monitoring**

   - VPN/proxy detection
   - Network traffic analysis
   - Connection quality monitoring

5. **Screen Recording Detection**
   - Software detection
   - Hardware acceleration monitoring
   - Recording indicator detection

## 📊 Monitoring & Analytics

### Metrics Collected

- **Detection Events**: All cheating attempts and violations
- **System Performance**: Detection accuracy and response times
- **User Behavior**: Activity patterns and engagement metrics
- **Technical Issues**: Error rates and system failures

### Dashboard Integration

- **Real-time Monitoring**: Live view of all active assessments
- **Historical Data**: Past cheating incidents and patterns
- **Analytics Reports**: Detailed analysis and insights
- **Alert Management**: Centralized alert handling and response

## 🔧 Maintenance

The enhanced cheating detection system is designed to be:

- **Modular**: Easy to enable/disable individual features
- **Configurable**: Flexible settings for different use cases
- **Maintainable**: Clean, well-documented code
- **Extensible**: Easy to add new detection methods
- **Scalable**: Efficient resource usage
- **Reliable**: Robust error handling and fallbacks
