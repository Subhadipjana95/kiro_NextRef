# Design Document: Real-time Notifications System

## Overview

The Real-time Notifications System will be implemented using WebSocket technology (Socket.IO) to provide bidirectional, event-driven communication between the Node.js/Express backend and Nextjs with TypeScript frontend. The system will integrate seamlessly with the existing JWT authentication, MongoDB database, and role-based access control.

The architecture follows a pub-sub pattern where the backend publishes notification events, and connected clients subscribe to receive relevant notifications based on their user ID and role. All notifications will be persisted to MongoDB for historical tracking and offline delivery.

Key design principles:
- **Reliability**: Guaranteed delivery with retry mechanisms and persistent storage
- **Scalability**: Support for thousands of concurrent connections with efficient resource management
- **Security**: JWT-based authentication for WebSocket connections with role-based filtering
- **Performance**: Optimized message routing and batching to minimize latency
- **Resilience**: Graceful degradation and error handling to ensure core application stability

## Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     Frontend (React + TypeScript)                │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │         NotificationProvider (React Context)              │  │
│  │  - Socket.IO Client Connection                            │  │
│  │  - Event Listeners & Handlers                             │  │
│  │  - Notification State Management                          │  │
│  └────────────────────┬─────────────────────────────────────┘  │
│                       │                                          │
│  ┌────────────────────▼─────────────────────────────────────┐  │
│  │         UI Components                                     │  │
│  │  - NotificationBell (Badge + Dropdown)                    │  │
│  │  - NotificationToast (Real-time Alerts)                   │  │
│  │  - NotificationList (History View)                        │  │
│  │  - NotificationSettings (Preferences)                     │  │
│  └──────────────────────────────────────────────────────────┘  │
└────────────────────────┬────────────────────────────────────────┘
                         │ WebSocket (Socket.IO)
                         │ + JWT Authentication
┌────────────────────────▼────────────────────────────────────────┐
│              Backend (Node.js + Express + Socket.IO)             │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │         WebSocket Server (Socket.IO)                      │  │
│  │  - Connection Authentication Middleware                   │  │
│  │  - Connection Manager (User → Socket Mapping)             │  │
│  │  - Event Emitters & Broadcasters                          │  │
│  └────────────────────┬─────────────────────────────────────┘  │
│                       │                                          │
│  ┌────────────────────▼─────────────────────────────────────┐  │
│  │         Notification Service Layer                        │  │
│  │  - createNotification()                                   │  │
│  │  - sendNotification()                                     │  │
│  │  - getNotifications()                                     │  │
│  │  - markAsRead()                                           │  │
│  │  - updatePreferences()                                    │  │
│  └────────────────────┬─────────────────────────────────────┘  │
│                       │                                          │
│  ┌────────────────────▼─────────────────────────────────────┐  │
│  │         Notification Triggers (Event Hooks)               │  │
│  │  - Application Status Change Hook                         │  │
│  │  - New Opportunity Hook                                   │  │
│  │  - Resume Verification Hook                               │  │
│  │  - Application Received Hook                              │  │
│  └────────────────────┬─────────────────────────────────────┘  │
│                       │                                          │
│  ┌────────────────────▼─────────────────────────────────────┐  │
│  │         MongoDB Collections                               │  │
│  │  - notifications (history & delivery status)              │  │
│  │  - notificationPreferences (user settings)                │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### Component Interaction Flow

**Example: Application Status Change Notification**

```
1. Alumni updates application status (shortlist/refer/reject)
   ↓
2. ApplicationController calls NotificationService.createNotification()
   ↓
3. NotificationService:
   - Creates notification document in MongoDB
   - Checks user's notification preferences
   - Calls ConnectionManager.sendToUser(studentId, notification)
   ↓
4. ConnectionManager:
   - Looks up active socket connection for studentId
   - If online: Emits 'notification' event to socket
   - If offline: Marks as 'pending' for later delivery
   ↓
5. Frontend NotificationProvider:
   - Receives 'notification' event
   - Updates notification state
   - Displays toast notification
   - Updates notification bell badge count
   ↓
6. User clicks notification:
   - Calls API to mark as read
   - Navigates to application details page
```

## Components and Interfaces

### Backend Components

#### 1. WebSocket Server (Socket.IO)

**File**: `Backend/src/socket/socketServer.js`

**Responsibilities**:
- Initialize Socket.IO server attached to Express HTTP server
- Handle connection authentication using JWT middleware
- Manage connection lifecycle (connect, disconnect, reconnect)
- Provide event emitters for broadcasting notifications

**Interface**:
```javascript
class SocketServer {
  constructor(httpServer)
  initialize()
  authenticateConnection(socket, next)
  handleConnection(socket)
  handleDisconnect(socket)
  getIO() // Returns Socket.IO instance
}
```

**Key Methods**:
- `initialize()`: Sets up Socket.IO with CORS and authentication middleware
- `authenticateConnection(socket, next)`: Validates JWT token from handshake auth
- `handleConnection(socket)`: Registers user connection in ConnectionManager
- `handleDisconnect(socket)`: Cleans up user connection from ConnectionManager

#### 2. Connection Manager

**File**: `Backend/src/socket/connectionManager.js`

**Responsibilities**:
- Maintain mapping of userId → socketId for active connections
- Provide methods to send notifications to specific users or broadcast to groups
- Handle connection cleanup and resource management
- Track connection health with heartbeat mechanism

**Interface**:
```javascript
class ConnectionManager {
  constructor(io)
  registerConnection(userId, socketId, role)
  removeConnection(socketId)
  sendToUser(userId, event, data)
  sendToUsers(userIds, event, data)
  broadcastToRole(role, event, data)
  isUserOnline(userId)
  getActiveConnections()
  deliverPendingNotifications(userId)
}
```

**Data Structure**:
```javascript
// In-memory map: userId → { socketId, role, connectedAt }
connections = new Map()
```

#### 3. Notification Service

**File**: `Backend/src/services/NotificationService.js`

**Responsibilities**:
- Create and persist notifications to MongoDB
- Send real-time notifications via ConnectionManager
- Retrieve notification history with pagination and filtering
- Mark notifications as read/delivered
- Manage notification preferences

**Interface**:
```javascript
class NotificationService {
  static async createNotification(userId, type, data)
  static async sendNotification(userId, notification)
  static async getNotifications(userId, filters, pagination)
  static async markAsRead(notificationId, userId)
  static async markAllAsRead(userId)
  static async deleteOldNotifications(daysOld)
  static async getUnreadCount(userId)
  static async updatePreferences(userId, preferences)
  static async getPreferences(userId)
  static async checkPreference(userId, notificationType)
}
```

#### 4. Notification Model

**File**: `Backend/src/models/NotificationModel.js`

**Schema**:
```javascript
{
  userId: { type: ObjectId, ref: 'Student' | 'Alumni' | 'Verifier', required: true, index: true },
  type: { 
    type: String, 
    enum: ['APPLICATION_STATUS', 'NEW_OPPORTUNITY', 'APPLICATION_RECEIVED', 
           'RESUME_VERIFICATION', 'SYSTEM'],
    required: true 
  },
  title: { type: String, required: true },
  message: { type: String, required: true },
  data: { type: Object }, // Additional context (opportunityId, applicationId, etc.)
  status: { 
    type: String, 
    enum: ['pending', 'delivered', 'read', 'failed'],
    default: 'pending',
    index: true
  },
  deliveryAttempts: { type: Number, default: 0 },
  createdAt: { type: Date, default: Date.now, index: true },
  readAt: { type: Date },
  expiresAt: { type: Date, index: true } // Auto-delete after 90 days
}
```

**Indexes**:
- `{ userId: 1, createdAt: -1 }` - For efficient user notification queries
- `{ userId: 1, status: 1 }` - For unread count queries
- `{ expiresAt: 1 }` - TTL index for automatic deletion

#### 5. Notification Preferences Model

**File**: `Backend/src/models/NotificationPreferencesModel.js`

**Schema**:
```javascript
{
  userId: { type: ObjectId, required: true, unique: true },
  preferences: {
    applicationStatus: { type: Boolean, default: true },
    newOpportunity: { type: Boolean, default: true },
    applicationReceived: { type: Boolean, default: true },
    resumeVerification: { type: Boolean, default: true },
    system: { type: Boolean, default: true }
  },
  globalEnabled: { type: Boolean, default: true },
  browserNotifications: { type: Boolean, default: false },
  updatedAt: { type: Date, default: Date.now }
}
```

#### 6. Notification Triggers (Event Hooks)

**Files**: Integrated into existing controllers

**Application Status Change Hook** (`Backend/src/controllers/ApplicationController.js`):
```javascript
// In shortlistApplication, referApplication, rejectApplication methods
await NotificationService.createNotification(
  application.studentId,
  'APPLICATION_STATUS',
  {
    title: `Application ${newStatus}`,
    message: `Your application for ${opportunity.title} at ${opportunity.company} has been ${newStatus}`,
    data: { applicationId, opportunityId, status: newStatus }
  }
);
```

**New Opportunity Hook** (`Backend/src/controllers/OpportunityController.js`):
```javascript
// In createOpportunity method
const verifiedStudents = await Student.find({ 
  college: alumni.college, 
  isVerified: true 
}).select('_id');

await NotificationService.createNotification(
  verifiedStudents.map(s => s._id),
  'NEW_OPPORTUNITY',
  {
    title: 'New Job Opportunity',
    message: `${alumni.name} posted a new opportunity: ${opportunity.title} at ${opportunity.company}`,
    data: { opportunityId, alumniId }
  }
);
```

**Resume Verification Hook** (`Backend/src/controllers/StudentResume.js`):
```javascript
// In verifyResume method
await NotificationService.createNotification(
  studentId,
  'RESUME_VERIFICATION',
  {
    title: `Resume ${isApproved ? 'Approved' : 'Rejected'}`,
    message: `Your resume has been ${isApproved ? 'approved' : 'rejected'} by the verifier`,
    data: { resumeId, isApproved, comments }
  }
);
```

**Application Received Hook** (`Backend/src/controllers/ApplicationController.js`):
```javascript
// In applyToOpportunity method
await NotificationService.createNotification(
  opportunity.postedBy,
  'APPLICATION_RECEIVED',
  {
    title: 'New Application',
    message: `${student.name} applied to your job posting: ${opportunity.title}`,
    data: { applicationId, opportunityId, studentId }
  }
);
```

### Frontend Components

#### 1. NotificationProvider (React Context)

**File**: `Frontend/src/contexts/NotificationContext.tsx`

**Responsibilities**:
- Establish and manage Socket.IO client connection
- Handle authentication with JWT token
- Listen for notification events and update state
- Provide notification state and actions to child components
- Handle reconnection logic with exponential backoff

**Interface**:
```typescript
interface NotificationContextType {
  notifications: Notification[];
  unreadCount: number;
  isConnected: boolean;
  markAsRead: (notificationId: string) => Promise<void>;
  markAllAsRead: () => Promise<void>;
  fetchNotifications: (filters?: NotificationFilters) => Promise<void>;
  clearNotifications: () => void;
}

const NotificationProvider: React.FC<{ children: React.ReactNode }>;
const useNotifications: () => NotificationContextType;
```

**Socket Event Listeners**:
- `connect`: Update connection status, deliver pending notifications
- `disconnect`: Update connection status, start reconnection timer
- `notification`: Add new notification to state, show toast, update badge
- `notification:read`: Update notification status in state
- `error`: Handle and log errors

#### 2. NotificationBell Component

**File**: `Frontend/src/components/NotificationBell.tsx`

**Responsibilities**:
- Display notification icon with unread count badge
- Show dropdown with recent notifications on click
- Provide "Mark all as read" action
- Navigate to notification details on click

**Props**:
```typescript
interface NotificationBellProps {
  className?: string;
  maxDisplay?: number; // Default: 5
}
```

**UI Structure**:
```
┌─────────────────────────────────┐
│  🔔 (5)  ← Badge with count     │
└─────────────────────────────────┘
         │ (on click)
         ▼
┌─────────────────────────────────┐
│  Notifications                   │
│  [Mark all as read]              │
├─────────────────────────────────┤
│  ● New Application               │
│    John applied to your job...   │
│    2 minutes ago                 │
├─────────────────────────────────┤
│  ● Application Shortlisted       │
│    Your application for...       │
│    1 hour ago                    │
├─────────────────────────────────┤
│  [View All Notifications]        │
└─────────────────────────────────┘
```

#### 3. NotificationToast Component

**File**: `Frontend/src/components/NotificationToast.tsx`

**Responsibilities**:
- Display real-time toast notifications using Sonner library
- Show notification icon, title, and message
- Provide action button to navigate to relevant page
- Auto-dismiss after configurable timeout

**Interface**:
```typescript
const showNotificationToast = (notification: Notification) => {
  toast(notification.title, {
    description: notification.message,
    action: {
      label: 'View',
      onClick: () => navigateToNotification(notification)
    },
    duration: 5000
  });
};
```

#### 4. NotificationList Component

**File**: `Frontend/src/components/NotificationList.tsx`

**Responsibilities**:
- Display paginated list of all notifications
- Support filtering by type, status, and date range
- Show notification details with icons and timestamps
- Provide actions to mark as read or delete

**Props**:
```typescript
interface NotificationListProps {
  filters?: NotificationFilters;
  pageSize?: number;
}

interface NotificationFilters {
  type?: NotificationType[];
  status?: NotificationStatus[];
  dateFrom?: Date;
  dateTo?: Date;
}
```

#### 5. NotificationSettings Component

**File**: `Frontend/src/components/NotificationSettings.tsx`

**Responsibilities**:
- Display notification preference toggles
- Allow users to enable/disable notification types
- Provide global notification toggle
- Request browser notification permission

**UI Structure**:
```
┌─────────────────────────────────────────┐
│  Notification Settings                   │
├─────────────────────────────────────────┤
│  Enable Notifications        [ON/OFF]   │
├─────────────────────────────────────────┤
│  Application Status Updates  [ON/OFF]   │
│  New Job Opportunities       [ON/OFF]   │
│  Application Received        [ON/OFF]   │
│  Resume Verification         [ON/OFF]   │
│  System Notifications        [ON/OFF]   │
├─────────────────────────────────────────┤
│  Browser Notifications       [ON/OFF]   │
│  (Requires permission)                   │
└─────────────────────────────────────────┘
```

#### 6. Socket.IO Client Configuration

**File**: `Frontend/src/lib/socket.ts`

**Configuration**:
```typescript
import { io, Socket } from 'socket.io-client';

const SOCKET_URL = import.meta.env.VITE_API_BASE_URL.replace('/api/v1', '');

export const createSocketConnection = (token: string): Socket => {
  return io(SOCKET_URL, {
    auth: { token },
    reconnection: true,
    reconnectionDelay: 1000,
    reconnectionDelayMax: 5000,
    reconnectionAttempts: 5,
    transports: ['websocket', 'polling']
  });
};
```

## Data Models

### Notification Document

```typescript
interface Notification {
  _id: string;
  userId: string;
  type: NotificationType;
  title: string;
  message: string;
  data?: {
    opportunityId?: string;
    applicationId?: string;
    studentId?: string;
    alumniId?: string;
    resumeId?: string;
    status?: string;
    comments?: string;
  };
  status: 'pending' | 'delivered' | 'read' | 'failed';
  deliveryAttempts: number;
  createdAt: Date;
  readAt?: Date;
  expiresAt: Date;
}

type NotificationType = 
  | 'APPLICATION_STATUS'
  | 'NEW_OPPORTUNITY'
  | 'APPLICATION_RECEIVED'
  | 'RESUME_VERIFICATION'
  | 'SYSTEM';
```

### Notification Preferences Document

```typescript
interface NotificationPreferences {
  _id: string;
  userId: string;
  preferences: {
    applicationStatus: boolean;
    newOpportunity: boolean;
    applicationReceived: boolean;
    resumeVerification: boolean;
    system: boolean;
  };
  globalEnabled: boolean;
  browserNotifications: boolean;
  updatedAt: Date;
}
```

### WebSocket Message Format

**Server → Client Events**:

```typescript
// New notification event
{
  event: 'notification',
  data: {
    notification: Notification,
    timestamp: Date
  }
}

// Notification marked as read
{
  event: 'notification:read',
  data: {
    notificationId: string,
    readAt: Date
  }
}

// Connection acknowledgment
{
  event: 'connect',
  data: {
    userId: string,
    pendingCount: number
  }
}

// Error event
{
  event: 'error',
  data: {
    message: string,
    code: string
  }
}
```

**Client → Server Events**:

```typescript
// Mark notification as read
{
  event: 'notification:markRead',
  data: {
    notificationId: string
  }
}

// Request pending notifications
{
  event: 'notification:getPending',
  data: {}
}

// Heartbeat/ping
{
  event: 'ping',
  data: { timestamp: Date }
}
```

## API Endpoints

### REST API Endpoints (for notification history and preferences)

**Base URL**: `/api/v1/notifications`

#### Get Notifications
```
GET /api/v1/notifications
Auth: Required (JWT)
Query Parameters:
  - page: number (default: 1)
  - limit: number (default: 20, max: 100)
  - type: NotificationType[] (optional)
  - status: NotificationStatus[] (optional)
  - dateFrom: ISO date string (optional)
  - dateTo: ISO date string (optional)

Response: {
  success: true,
  notifications: Notification[],
  pagination: {
    page: number,
    limit: number,
    total: number,
    pages: number
  }
}
```

#### Get Unread Count
```
GET /api/v1/notifications/unread-count
Auth: Required (JWT)

Response: {
  success: true,
  count: number
}
```

#### Mark Notification as Read
```
PUT /api/v1/notifications/:notificationId/read
Auth: Required (JWT)

Response: {
  success: true,
  notification: Notification
}
```

#### Mark All as Read
```
PUT /api/v1/notifications/read-all
Auth: Required (JWT)

Response: {
  success: true,
  updatedCount: number
}
```

#### Get Notification Preferences
```
GET /api/v1/notifications/preferences
Auth: Required (JWT)

Response: {
  success: true,
  preferences: NotificationPreferences
}
```

#### Update Notification Preferences
```
PUT /api/v1/notifications/preferences
Auth: Required (JWT)
Body: {
  preferences?: {
    applicationStatus?: boolean,
    newOpportunity?: boolean,
    applicationReceived?: boolean,
    resumeVerification?: boolean,
    system?: boolean
  },
  globalEnabled?: boolean,
  browserNotifications?: boolean
}

Response: {
  success: true,
  preferences: NotificationPreferences
}
```

#### Delete Notification
```
DELETE /api/v1/notifications/:notificationId
Auth: Required (JWT)

Response: {
  success: true,
  message: 'Notification deleted'
}
```


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: WebSocket Connection Establishment

*For any* authenticated user who logs in successfully, establishing a WebSocket connection should result in an active, authenticated connection registered in the Connection Manager.

**Validates: Requirements 1.1, 1.2**

### Property 2: Connection Lifecycle Management

*For any* user connection, when the connection is established with valid authentication, it should be registered with the user's ID and role, and when the connection is closed (logout, expiry, or failure), it should be removed from tracking and all resources cleaned up.

**Validates: Requirements 1.3, 1.5, 12.3**

### Property 3: Authentication Failure Handling

*For any* WebSocket connection attempt with invalid or missing JWT token, the connection should be rejected and closed with an authentication error.

**Validates: Requirements 1.4**

### Property 4: Automatic Reconnection with Backoff

*For any* connection that is lost unexpectedly, the client should attempt reconnection with exponentially increasing delays between attempts (e.g., 1s, 2s, 4s, 8s, 16s).

**Validates: Requirements 1.6**

### Property 5: Heartbeat Mechanism

*For any* active WebSocket connection, the server should send periodic heartbeat messages at regular intervals (e.g., every 30 seconds) to detect connection health.

**Validates: Requirements 1.7**

### Property 6: Application Status Change Notifications

*For any* application status change (shortlist, refer, or reject), a real-time notification should be sent to the student with the opportunity details, new status, and timestamp.

**Validates: Requirements 2.1, 2.2, 2.3**

### Property 7: Notification Message Structure

*For any* notification of a given type, the notification message should contain all required fields for that type: application status notifications should include opportunity title, company name, status, and timestamp; opportunity notifications should include job title, company name, alumni name, and timestamp; application received notifications should include student name, timestamp, and resume link; verification notifications should include status and comments.

**Validates: Requirements 2.4, 3.3, 4.2, 5.3**

### Property 8: Notification Persistence

*For any* notification created by the system, it should be persisted to the Notification_Store with user ID, type, message content, timestamp, and delivery status.

**Validates: Requirements 2.5, 6.1**

### Property 9: Offline Notification Queuing

*For any* notification sent to an offline user (student, alumni, or verifier), the notification should be marked as "pending" and queued for delivery, and when the user reconnects, all pending notifications should be delivered in chronological order.

**Validates: Requirements 2.6, 4.4, 7.2, 7.3**

### Property 10: Opportunity Notification Targeting

*For any* new job opportunity created by an alumni, the system should identify all verified students from the same college and send notifications to all connected students from that set.

**Validates: Requirements 3.1, 3.2**

### Property 11: Notification Preference Filtering

*For any* notification triggered by the system, if the recipient has disabled that notification type in their preferences or has globally disabled notifications, the notification should not be sent to them.

**Validates: Requirements 3.4, 8.3, 8.5**

### Property 12: Notification Batching

*For any* set of similar notifications (e.g., multiple job postings or applications) occurring within a short time window (e.g., 5 minutes), the system should batch them into a single summary notification to avoid overwhelming the recipient.

**Validates: Requirements 3.5, 4.3**

### Property 13: Application Received Notifications

*For any* student application to an opportunity, a real-time notification should be sent to the opportunity owner (alumni) with the student's details.

**Validates: Requirements 4.1**

### Property 14: Resume Verification Notifications

*For any* resume upload by a student, notifications should be sent to all active verifiers, and for any verification decision (approve/reject), a notification should be sent to the student.

**Validates: Requirements 5.1, 5.2**

### Property 15: Verification Notification Priority

*For any* mix of notification types in the queue, verification-related notifications should be processed and delivered before non-critical notifications.

**Validates: Requirements 5.4**

### Property 16: Notification History Retrieval

*For any* user requesting their notification history, the system should return all their notifications ordered by timestamp in descending order (newest first).

**Validates: Requirements 6.2**

### Property 17: Notification Read Status Update

*For any* notification viewed by a user, the delivery status should be updated from "delivered" to "read" and the readAt timestamp should be set.

**Validates: Requirements 6.3**

### Property 18: Notification Pagination

*For any* notification history request, the system should support pagination with a configurable page size (default 20) and return the correct subset of notifications for the requested page.

**Validates: Requirements 6.4**

### Property 19: Notification Filtering

*For any* notification history request with filters (type, status, date range), the system should return only notifications matching all specified filter criteria.

**Validates: Requirements 6.5**

### Property 20: Automatic Notification Cleanup

*For any* notification older than 90 days, the system should automatically delete it from the Notification_Store to manage storage.

**Validates: Requirements 6.6**

### Property 21: Delivery Status Lifecycle

*For any* notification, its delivery status should follow the valid lifecycle: created as "pending" → "delivered" when sent to online user → "read" when viewed by user, or remain "pending" for offline users, or become "failed" after exhausted retries.

**Validates: Requirements 7.1, 7.2, 7.6**

### Property 22: Delivery Retry with Exponential Backoff

*For any* notification delivery that fails, the system should retry up to 3 times with exponentially increasing delays (e.g., 1s, 2s, 4s), and if all retries fail, mark the notification as "failed" and log the error.

**Validates: Requirements 7.4, 7.5**

### Property 23: Preference Persistence

*For any* user preference update (toggling notification types or global settings), the changes should be persisted to the database and immediately reflected in notification filtering.

**Validates: Requirements 8.2**

### Property 24: Default Preferences for New Users

*For any* newly created user account, default notification preferences should be created with all notification types enabled and global notifications enabled.

**Validates: Requirements 8.4**

### Property 25: Global Notification Toggle

*For any* user who disables notifications globally, no notifications of any type should be sent to them regardless of individual type preferences.

**Validates: Requirements 8.6**

### Property 26: Browser Notification Enablement

*For any* user who grants browser notification permission, browser notifications should be enabled and displayed when the application tab is not active.

**Validates: Requirements 9.2, 9.3**

### Property 27: Browser Notification Click Navigation

*For any* browser notification clicked by a user, the application tab should be focused and the user should be navigated to the relevant page for that notification.

**Validates: Requirements 9.4**

### Property 28: Graceful Degradation for Browser Notifications

*For any* browser that does not support the Notification API, the system should gracefully degrade to in-app notifications only without errors.

**Validates: Requirements 9.5**

### Property 29: Toast Notification Display

*For any* real-time notification received while the application is active, a toast notification should be displayed in the UI with the notification title and message.

**Validates: Requirements 10.1**

### Property 30: Notification Dropdown Read Marking

*For any* notification displayed in the dropdown, when the dropdown is opened and the notification is visible, it should be marked as read and the unread count should be updated.

**Validates: Requirements 10.3**

### Property 31: Notification Type Visual Differentiation

*For any* two notifications of different types, they should be displayed with different icons and/or colors to provide visual differentiation.

**Validates: Requirements 10.4**

### Property 32: Notification Click Navigation

*For any* notification clicked by a user (in toast, dropdown, or list), the user should be navigated to the relevant page based on the notification data (e.g., application details, opportunity details).

**Validates: Requirements 10.5**

### Property 33: Notification Broadcasting Efficiency

*For any* notification that needs to be sent to multiple users (e.g., new opportunity to all verified students), the system should use batch processing rather than individual sends to improve efficiency.

**Validates: Requirements 11.2**

### Property 34: Rate Limiting

*For any* user or system component generating notifications, if the rate exceeds a threshold (e.g., 10 notifications per minute), the system should apply rate limiting to prevent spam.

**Validates: Requirements 11.4**

### Property 35: Priority-Based Delivery Under Load

*For any* high-load scenario where the notification queue is backed up, critical notifications (verification, referrals) should be delivered before informational notifications (new opportunities).

**Validates: Requirements 11.5**

### Property 36: Monitoring Metrics Availability

*For any* time the notification system is running, it should expose metrics for connection count, message throughput, and delivery latency that can be queried.

**Validates: Requirements 11.6**

### Property 37: Error Isolation

*For any* error encountered while processing a notification or handling a connection, the error should be logged and isolated such that other connections and notifications continue to be processed normally.

**Validates: Requirements 12.1**

### Property 38: Database Failure Resilience

*For any* temporary database unavailability, notifications should be queued in memory, and when the database becomes available again, all queued notifications should be persisted.

**Validates: Requirements 12.2**

### Property 39: Circuit Breaker Pattern

*For any* downstream dependency (database, external service) that experiences repeated failures, a circuit breaker should activate to prevent cascading failures and allow the system to recover.

**Validates: Requirements 12.4**

### Property 40: Core Application Independence

*For any* scenario where the notification system is unavailable or disabled, the core application functionality (authentication, job posting, applications) should continue to work normally.

**Validates: Requirements 12.5**

## Error Handling

### WebSocket Connection Errors

**Authentication Failures**:
- Invalid JWT token → Close connection with 401 error
- Expired JWT token → Close connection with 401 error and prompt re-login
- Missing JWT token → Close connection with 400 error

**Connection Failures**:
- Network interruption → Client attempts automatic reconnection with exponential backoff
- Server restart → All clients reconnect automatically when server is available
- Maximum reconnection attempts exceeded → Display error message and prompt manual refresh

### Notification Delivery Errors

**Delivery Failures**:
- User socket not found → Mark notification as "pending" for later delivery
- Socket send error → Retry up to 3 times with exponential backoff
- All retries exhausted → Mark as "failed" and log error for investigation

**Database Errors**:
- MongoDB connection lost → Queue notifications in memory (max 1000)
- Write failure → Retry write operation up to 3 times
- Persistent write failure → Log critical error and alert administrators

### Validation Errors

**Invalid Notification Data**:
- Missing required fields → Log error and skip notification creation
- Invalid user ID → Log error and skip notification
- Invalid notification type → Log error and use "SYSTEM" type as fallback

### Rate Limiting

**Spam Prevention**:
- User exceeds rate limit → Return 429 error and delay subsequent notifications
- System-wide rate limit exceeded → Activate backpressure and queue notifications
- Queue overflow → Drop lowest priority notifications and log warning

### Circuit Breaker States

**Database Circuit Breaker**:
- Closed (normal) → All operations proceed normally
- Open (failing) → Queue operations in memory, return cached data
- Half-Open (testing) → Allow limited operations to test recovery

**Notification Service Circuit Breaker**:
- Closed → All notifications sent normally
- Open → Core app continues, notifications queued
- Half-Open → Test notification delivery before full recovery

### Error Logging and Monitoring

**Log Levels**:
- ERROR: Authentication failures, delivery failures after retries, database errors
- WARN: Rate limiting activated, circuit breaker opened, queue approaching capacity
- INFO: Connection established/closed, notification sent, preferences updated
- DEBUG: Heartbeat messages, retry attempts, detailed connection info

**Monitoring Alerts**:
- Critical: Database unavailable, circuit breaker open for >5 minutes
- Warning: Failed notification rate >5%, connection count >8000
- Info: New deployment, configuration change

## Testing Strategy

The Real-time Notifications System will be tested using a comprehensive dual approach combining unit tests for specific scenarios and property-based tests for universal correctness properties.

### Testing Framework Selection

**Backend Testing**:
- **Unit Tests**: Jest (already used in the project)
- **Property-Based Tests**: fast-check (JavaScript/TypeScript PBT library)
- **Integration Tests**: Supertest for API endpoints, Socket.IO client for WebSocket testing

**Frontend Testing**:
- **Unit Tests**: Vitest (Vite-native testing framework)
- **Property-Based Tests**: fast-check
- **Component Tests**: React Testing Library
- **E2E Tests**: Playwright for full user flows

### Property-Based Testing Configuration

All property-based tests will be configured with:
- **Minimum 100 iterations** per test to ensure comprehensive input coverage
- **Seed-based reproducibility** for debugging failed test cases
- **Shrinking enabled** to find minimal failing examples
- **Timeout**: 30 seconds per property test

Each property test will include a comment tag referencing the design document:
```javascript
// Feature: real-time-notifications, Property 1: WebSocket Connection Establishment
```

### Unit Testing Approach

Unit tests will focus on:
- **Specific examples**: Testing concrete scenarios with known inputs/outputs
- **Edge cases**: Empty notifications, maximum connection limits, boundary values
- **Error conditions**: Invalid tokens, network failures, database errors
- **Integration points**: Controller hooks, database operations, Socket.IO events

Unit tests should be concise and focused—avoid over-testing scenarios already covered by property tests.

### Property-Based Testing Approach

Property tests will focus on:
- **Universal properties**: Behaviors that must hold for all valid inputs
- **Invariants**: Conditions that remain true throughout execution
- **Round-trip properties**: Operations that should be reversible (e.g., serialize/deserialize)
- **Metamorphic properties**: Relationships between different operations

### Test Organization

**Backend Tests**:
```
Backend/src/
├── socket/
│   ├── socketServer.test.js (unit tests)
│   ├── socketServer.property.test.js (property tests)
│   ├── connectionManager.test.js
│   └── connectionManager.property.test.js
├── services/
│   ├── NotificationService.test.js
│   └── NotificationService.property.test.js
├── models/
│   ├── NotificationModel.test.js
│   └── NotificationPreferencesModel.test.js
└── controllers/
    └── NotificationController.test.js
```

**Frontend Tests**:
```
Frontend/src/
├── contexts/
│   ├── NotificationContext.test.tsx
│   └── NotificationContext.property.test.tsx
├── components/
│   ├── NotificationBell.test.tsx
│   ├── NotificationToast.test.tsx
│   ├── NotificationList.test.tsx
│   └── NotificationSettings.test.tsx
└── lib/
    └── socket.test.ts
```

### Key Test Scenarios

**Connection Management Tests**:
- Property: Connection lifecycle (establish, register, cleanup)
- Property: Authentication with valid/invalid tokens
- Property: Automatic reconnection with exponential backoff
- Unit: Specific authentication error messages
- Unit: Connection cleanup on logout

**Notification Delivery Tests**:
- Property: All notification types contain required fields
- Property: Offline users receive pending notifications on reconnect
- Property: Delivery status lifecycle (pending → delivered → read)
- Property: Retry mechanism with exponential backoff
- Unit: Specific notification content for each event type
- Unit: Error handling for delivery failures

**Preference Management Tests**:
- Property: Preference updates are persisted and respected
- Property: Global toggle overrides individual preferences
- Property: New users get default preferences
- Unit: Specific preference combinations
- Unit: Preference validation

**Performance and Scalability Tests**:
- Property: System handles concurrent connections efficiently
- Property: Batch processing for multiple recipients
- Property: Rate limiting prevents spam
- Load: 10,000 concurrent connections
- Load: 1,000 notifications per second throughput

### Integration Testing

**WebSocket Integration**:
- Full connection flow: authenticate → connect → receive notification → disconnect
- Reconnection after server restart
- Multiple clients receiving broadcast notifications
- Notification delivery across different user roles

**API Integration**:
- REST endpoints for notification history, preferences, and actions
- Authentication middleware integration
- Database operations and error handling

**End-to-End Testing**:
- Complete user flows: login → receive notification → view → mark as read
- Cross-browser testing for browser notifications
- Mobile responsiveness testing

### Test Data Generation

**Property Test Generators**:
```javascript
// User generator
const userArb = fc.record({
  _id: fc.hexaString({ minLength: 24, maxLength: 24 }),
  role: fc.constantFrom('student', 'alumni', 'verifier'),
  college: fc.string()
});

// Notification generator
const notificationArb = fc.record({
  userId: fc.hexaString({ minLength: 24, maxLength: 24 }),
  type: fc.constantFrom('APPLICATION_STATUS', 'NEW_OPPORTUNITY', 'APPLICATION_RECEIVED', 'RESUME_VERIFICATION', 'SYSTEM'),
  title: fc.string({ minLength: 1, maxLength: 100 }),
  message: fc.string({ minLength: 1, maxLength: 500 }),
  data: fc.object(),
  status: fc.constantFrom('pending', 'delivered', 'read', 'failed')
});

// JWT token generator (valid and invalid)
const jwtTokenArb = fc.oneof(
  fc.constant(generateValidToken()),
  fc.string(), // Invalid tokens
  fc.constant(''), // Empty token
  fc.constant(generateExpiredToken())
);
```

### Continuous Integration

All tests will run automatically on:
- Every pull request
- Every commit to main branch
- Nightly builds for extended property test runs (1000+ iterations)

**CI Pipeline**:
1. Lint and type checking
2. Unit tests (fast feedback)
3. Property tests (comprehensive coverage)
4. Integration tests
5. E2E tests (critical paths only)

**Test Coverage Goals**:
- Unit test coverage: >80% for all new code
- Property test coverage: All correctness properties implemented
- Integration test coverage: All API endpoints and WebSocket events
- E2E test coverage: All critical user flows

### Testing Best Practices

1. **Write tests alongside implementation**: Don't defer testing to the end
2. **Test behavior, not implementation**: Focus on what the system does, not how
3. **Use descriptive test names**: Clearly state what is being tested
4. **Keep tests independent**: Each test should run in isolation
5. **Mock external dependencies**: Database, external APIs, time-dependent operations
6. **Test error paths**: Don't just test the happy path
7. **Use property tests for general rules**: Let the framework find edge cases
8. **Use unit tests for specific examples**: Document expected behavior with concrete cases
