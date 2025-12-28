# Implementation Plan: Real-time Notifications System

## Overview

This implementation plan breaks down the Real-time Notifications System into discrete, incremental tasks. The approach follows a bottom-up strategy: starting with backend infrastructure (WebSocket server, models, services), then adding notification triggers to existing controllers, and finally implementing the frontend components. Each task builds on previous work to ensure continuous integration and early validation.

## Tasks

- [ ] 1. Set up backend infrastructure and models
  - Install Socket.IO and dependencies
  - Create Notification and NotificationPreferences MongoDB models
  - Set up database indexes for efficient queries
  - _Requirements: 6.1, 8.4_

- [ ]* 1.1 Write property test for Notification model
  - **Property 8: Notification Persistence**
  - **Validates: Requirements 2.5, 6.1**

- [ ]* 1.2 Write property test for NotificationPreferences model
  - **Property 24: Default Preferences for New Users**
  - **Validates: Requirements 8.4**

- [ ] 2. Implement WebSocket server and connection management
  - [ ] 2.1 Create SocketServer class with Socket.IO initialization
    - Initialize Socket.IO attached to Express HTTP server
    - Configure CORS for WebSocket connections
    - Set up authentication middleware for JWT validation
    - _Requirements: 1.1, 1.2_

  - [ ]* 2.2 Write property test for connection authentication
    - **Property 1: WebSocket Connection Establishment**
    - **Property 3: Authentication Failure Handling**
    - **Validates: Requirements 1.1, 1.2, 1.4**

  - [ ] 2.3 Create ConnectionManager class
    - Implement user-to-socket mapping with Map data structure
    - Add methods: registerConnection, removeConnection, sendToUser, sendToUsers
    - Implement heartbeat mechanism for connection health
    - _Requirements: 1.3, 1.5, 1.7_

  - [ ]* 2.4 Write property test for connection lifecycle
    - **Property 2: Connection Lifecycle Management**
    - **Property 5: Heartbeat Mechanism**
    - **Validates: Requirements 1.3, 1.5, 1.7, 12.3**

  - [ ] 2.5 Integrate SocketServer with Express app
    - Modify Backend/src/index.js to initialize Socket.IO
    - Set up connection and disconnection event handlers
    - Add error handling and logging
    - _Requirements: 1.1, 1.5_

- [ ] 3. Implement NotificationService layer
  - [ ] 3.1 Create NotificationService with core methods
    - Implement createNotification() for persistence
    - Implement sendNotification() for real-time delivery
    - Implement getNotifications() with pagination and filtering
    - Implement markAsRead() and markAllAsRead()
    - _Requirements: 2.5, 6.2, 6.3, 6.4, 6.5_

  - [ ]* 3.2 Write property test for notification persistence
    - **Property 8: Notification Persistence**
    - **Validates: Requirements 2.5, 6.1**

  - [ ]* 3.3 Write property test for notification history retrieval
    - **Property 16: Notification History Retrieval**
    - **Property 18: Notification Pagination**
    - **Property 19: Notification Filtering**
    - **Validates: Requirements 6.2, 6.4, 6.5**

  - [ ]* 3.4 Write property test for read status updates
    - **Property 17: Notification Read Status Update**
    - **Validates: Requirements 6.3**

  - [ ] 3.5 Implement notification preferences management
    - Add updatePreferences() and getPreferences() methods
    - Add checkPreference() for filtering logic
    - Create default preferences for new users
    - _Requirements: 8.2, 8.4_

  - [ ]* 3.6 Write property test for preference management
    - **Property 23: Preference Persistence**
    - **Property 11: Notification Preference Filtering**
    - **Validates: Requirements 8.2, 8.3, 8.5**

- [ ] 4. Implement offline notification queuing and delivery
  - [ ] 4.1 Add offline detection and pending status logic
    - Modify sendNotification() to check user online status
    - Mark notifications as "pending" for offline users
    - Store pending notifications in database
    - _Requirements: 2.6, 7.2_

  - [ ] 4.2 Implement pending notification delivery on reconnect
    - Add deliverPendingNotifications() to ConnectionManager
    - Fetch and deliver pending notifications in chronological order
    - Update delivery status to "delivered"
    - _Requirements: 7.3_

  - [ ]* 4.3 Write property test for offline queuing
    - **Property 9: Offline Notification Queuing**
    - **Validates: Requirements 2.6, 4.4, 7.2, 7.3**

  - [ ] 4.3 Implement delivery retry mechanism
    - Add retry logic with exponential backoff (1s, 2s, 4s)
    - Track delivery attempts in notification document
    - Mark as "failed" after 3 failed attempts
    - _Requirements: 7.4, 7.5_

  - [ ]* 4.4 Write property test for delivery retry
    - **Property 22: Delivery Retry with Exponential Backoff**
    - **Validates: Requirements 7.4, 7.5**

- [ ] 5. Checkpoint - Test backend notification infrastructure
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 6. Add notification triggers to existing controllers
  - [ ] 6.1 Add application status change notifications
    - Modify ApplicationController.shortlistApplication()
    - Modify ApplicationController.referApplication()
    - Modify ApplicationController.rejectApplication()
    - Call NotificationService.createNotification() with appropriate data
    - _Requirements: 2.1, 2.2, 2.3, 2.4_

  - [ ]* 6.2 Write property test for application status notifications
    - **Property 6: Application Status Change Notifications**
    - **Property 7: Notification Message Structure** (application status)
    - **Validates: Requirements 2.1, 2.2, 2.3, 2.4**

  - [ ] 6.3 Add new opportunity notifications
    - Modify OpportunityController.createOpportunity()
    - Query verified students from same college
    - Create notifications for all verified students
    - Implement batching for multiple simultaneous opportunities
    - _Requirements: 3.1, 3.2, 3.3, 3.5_

  - [ ]* 6.4 Write property test for opportunity notifications
    - **Property 10: Opportunity Notification Targeting**
    - **Property 12: Notification Batching**
    - **Validates: Requirements 3.1, 3.2, 3.5**

  - [ ] 6.5 Add application received notifications
    - Modify ApplicationController.applyToOpportunity()
    - Send notification to opportunity owner (alumni)
    - Implement aggregation for multiple applications
    - _Requirements: 4.1, 4.2, 4.3_

  - [ ]* 6.6 Write property test for application received notifications
    - **Property 13: Application Received Notifications**
    - **Validates: Requirements 4.1**

  - [ ] 6.7 Add resume verification notifications
    - Modify StudentResume.uploadResume() to notify verifiers
    - Modify StudentResume.verifyResume() to notify student
    - Include verification status and comments
    - _Requirements: 5.1, 5.2, 5.3_

  - [ ]* 6.8 Write property test for verification notifications
    - **Property 14: Resume Verification Notifications**
    - **Validates: Requirements 5.1, 5.2**

- [ ] 7. Create REST API endpoints for notifications
  - [ ] 7.1 Create NotificationController with API methods
    - Implement GET /api/v1/notifications (with pagination and filters)
    - Implement GET /api/v1/notifications/unread-count
    - Implement PUT /api/v1/notifications/:id/read
    - Implement PUT /api/v1/notifications/read-all
    - Implement DELETE /api/v1/notifications/:id
    - _Requirements: 6.2, 6.3, 6.4, 6.5_

  - [ ] 7.2 Create notification preference endpoints
    - Implement GET /api/v1/notifications/preferences
    - Implement PUT /api/v1/notifications/preferences
    - Add authentication middleware
    - _Requirements: 8.1, 8.2_

  - [ ] 7.3 Create notification routes and integrate with Express
    - Create Backend/src/routes/NotificationRoutes.js
    - Add authentication middleware to all routes
    - Mount routes in Backend/src/index.js
    - _Requirements: 6.2, 8.1_

  - [ ]* 7.4 Write unit tests for notification API endpoints
    - Test pagination, filtering, and authentication
    - Test preference updates and retrieval
    - Test error handling for invalid requests

- [ ] 8. Implement error handling and resilience
  - [ ] 8.1 Add error isolation and logging
    - Wrap notification operations in try-catch blocks
    - Log errors without affecting other operations
    - Implement error event handlers for WebSocket
    - _Requirements: 12.1_

  - [ ]* 8.2 Write property test for error isolation
    - **Property 37: Error Isolation**
    - **Validates: Requirements 12.1**

  - [ ] 8.3 Implement database failure resilience
    - Add in-memory queue for notifications during DB outage
    - Implement queue persistence when DB recovers
    - Set maximum queue size (1000 notifications)
    - _Requirements: 12.2_

  - [ ]* 8.4 Write property test for database resilience
    - **Property 38: Database Failure Resilience**
    - **Validates: Requirements 12.2**

  - [ ] 8.5 Implement circuit breaker pattern
    - Add circuit breaker for database operations
    - Add circuit breaker for notification delivery
    - Configure thresholds and recovery timeouts
    - _Requirements: 12.4_

  - [ ]* 8.6 Write property test for circuit breaker
    - **Property 39: Circuit Breaker Pattern**
    - **Validates: Requirements 12.4**

- [ ] 9. Add rate limiting and performance optimizations
  - [ ] 9.1 Implement rate limiting
    - Add rate limiter for notification creation per user
    - Add rate limiter for WebSocket message sending
    - Configure limits (e.g., 10 notifications/minute per user)
    - _Requirements: 11.4_

  - [ ]* 9.2 Write property test for rate limiting
    - **Property 34: Rate Limiting**
    - **Validates: Requirements 11.4**

  - [ ] 9.3 Implement priority-based delivery
    - Add priority field to notifications
    - Implement priority queue for high-load scenarios
    - Prioritize verification and referral notifications
    - _Requirements: 5.4, 11.5_

  - [ ]* 9.4 Write property test for priority delivery
    - **Property 15: Verification Notification Priority**
    - **Property 35: Priority-Based Delivery Under Load**
    - **Validates: Requirements 5.4, 11.5**

  - [ ] 9.5 Implement batch processing for broadcasts
    - Optimize sendToUsers() to use batch operations
    - Implement efficient broadcast for same-college students
    - _Requirements: 11.2_

  - [ ]* 9.6 Write property test for batch processing
    - **Property 33: Notification Broadcasting Efficiency**
    - **Validates: Requirements 11.2**

- [ ] 10. Add monitoring and health checks
  - [ ] 10.1 Implement monitoring metrics
    - Track active connection count
    - Track message throughput (messages/second)
    - Track delivery latency (time from create to deliver)
    - Expose metrics via /api/v1/notifications/metrics endpoint
    - _Requirements: 11.6_

  - [ ] 10.2 Create health check endpoint
    - Implement /api/v1/notifications/health
    - Check WebSocket server status
    - Check database connectivity
    - Return overall system health
    - _Requirements: 12.6_

  - [ ]* 10.3 Write unit tests for monitoring endpoints
    - Test metrics accuracy
    - Test health check responses

- [ ] 11. Implement automatic notification cleanup
  - [ ] 11.1 Create cleanup job for old notifications
    - Implement scheduled job to delete notifications >90 days old
    - Use MongoDB TTL index or cron job
    - Log cleanup statistics
    - _Requirements: 6.6_

  - [ ]* 11.2 Write property test for automatic cleanup
    - **Property 20: Automatic Notification Cleanup**
    - **Validates: Requirements 6.6**

- [ ] 12. Checkpoint - Backend complete, verify all functionality
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 13. Set up frontend Socket.IO client
  - [ ] 13.1 Install Socket.IO client and dependencies
    - Install socket.io-client package
    - Create Frontend/src/lib/socket.ts configuration
    - Configure connection URL and authentication
    - _Requirements: 1.1_

  - [ ] 13.2 Create NotificationContext and Provider
    - Create Frontend/src/contexts/NotificationContext.tsx
    - Implement Socket.IO connection with JWT authentication
    - Set up event listeners (connect, disconnect, notification, error)
    - Implement state management for notifications and connection status
    - _Requirements: 1.1, 1.6_

  - [ ]* 13.3 Write property test for client connection
    - **Property 1: WebSocket Connection Establishment**
    - **Property 4: Automatic Reconnection with Backoff**
    - **Validates: Requirements 1.1, 1.6**

  - [ ] 13.4 Implement reconnection logic
    - Add exponential backoff for reconnection attempts
    - Handle connection state transitions
    - Fetch pending notifications on reconnect
    - _Requirements: 1.6_

- [ ] 14. Create notification UI components
  - [ ] 14.1 Create NotificationBell component
    - Display bell icon with unread count badge
    - Implement dropdown with recent notifications
    - Add "Mark all as read" action
    - Handle notification click navigation
    - _Requirements: 10.2, 10.3, 10.5, 10.6_

  - [ ]* 14.2 Write unit tests for NotificationBell
    - Test badge count display
    - Test dropdown open/close
    - Test mark all as read action

  - [ ] 14.3 Create NotificationToast component
    - Integrate with Sonner toast library
    - Display toast on notification received
    - Add action button to navigate to relevant page
    - Configure auto-dismiss timeout
    - _Requirements: 10.1, 10.5_

  - [ ]* 14.4 Write property test for toast display
    - **Property 29: Toast Notification Display**
    - **Validates: Requirements 10.1**

  - [ ] 14.5 Create NotificationList component
    - Display paginated list of all notifications
    - Implement filtering by type, status, and date
    - Show notification icons and timestamps
    - Add actions (mark as read, delete)
    - _Requirements: 6.2, 6.4, 6.5_

  - [ ]* 14.6 Write unit tests for NotificationList
    - Test pagination controls
    - Test filtering functionality
    - Test notification actions

  - [ ] 14.7 Create NotificationSettings component
    - Display notification preference toggles
    - Implement global notification toggle
    - Add browser notification permission request
    - Save preferences to backend
    - _Requirements: 8.1, 8.2, 8.6, 9.1_

  - [ ]* 14.8 Write unit tests for NotificationSettings
    - Test preference toggle updates
    - Test global toggle behavior
    - Test browser permission request

- [ ] 15. Implement notification type visual differentiation
  - [ ] 15.1 Create notification icon mapping
    - Define icons for each notification type
    - Define colors for each notification type
    - Create utility function to get icon/color by type
    - _Requirements: 10.4_

  - [ ]* 15.2 Write property test for visual differentiation
    - **Property 31: Notification Type Visual Differentiation**
    - **Validates: Requirements 10.4**

- [ ] 16. Implement browser notifications
  - [ ] 16.1 Add browser notification permission handling
    - Request permission on first app access
    - Store permission status in local storage
    - Handle permission granted/denied states
    - _Requirements: 9.1, 9.2_

  - [ ] 16.2 Implement browser notification display
    - Show browser notification when tab is inactive
    - Include notification title, message, and icon
    - Handle notification click to focus tab and navigate
    - _Requirements: 9.3, 9.4_

  - [ ]* 16.3 Write property test for browser notifications
    - **Property 26: Browser Notification Enablement**
    - **Property 27: Browser Notification Click Navigation**
    - **Validates: Requirements 9.2, 9.3, 9.4**

  - [ ] 16.4 Implement graceful degradation
    - Detect browser notification support
    - Fall back to in-app notifications only if unsupported
    - Handle errors gracefully
    - _Requirements: 9.5_

  - [ ]* 16.5 Write property test for graceful degradation
    - **Property 28: Graceful Degradation for Browser Notifications**
    - **Validates: Requirements 9.5**

- [ ] 17. Integrate notifications into existing dashboards
  - [ ] 17.1 Add NotificationBell to Navbar
    - Import and render NotificationBell in Navbar component
    - Position bell icon in header
    - Ensure visibility across all pages
    - _Requirements: 10.2_

  - [ ] 17.2 Add NotificationProvider to App root
    - Wrap App component with NotificationProvider
    - Ensure Socket.IO connection is established on login
    - Handle connection cleanup on logout
    - _Requirements: 1.1, 1.5_

  - [ ] 17.3 Create notifications page route
    - Add /notifications route to React Router
    - Render NotificationList component
    - Add navigation link in user menu
    - _Requirements: 6.2_

  - [ ] 17.4 Create notification settings page route
    - Add /settings/notifications route
    - Render NotificationSettings component
    - Add navigation link in settings menu
    - _Requirements: 8.1_

- [ ] 18. Implement notification navigation logic
  - [ ] 18.1 Create navigation utility function
    - Map notification types to routes
    - Extract relevant IDs from notification data
    - Implement navigateToNotification() function
    - _Requirements: 10.5_

  - [ ]* 18.2 Write property test for notification navigation
    - **Property 32: Notification Click Navigation**
    - **Validates: Requirements 10.5**

  - [ ] 18.3 Integrate navigation with all notification components
    - Add click handlers to NotificationBell items
    - Add action buttons to NotificationToast
    - Add click handlers to NotificationList items
    - Add click handlers to browser notifications
    - _Requirements: 10.5_

- [ ] 19. Add notification API service layer
  - [ ] 19.1 Create notification API service
    - Create Frontend/src/services/notifications.ts
    - Implement getNotifications() with filters and pagination
    - Implement getUnreadCount()
    - Implement markAsRead() and markAllAsRead()
    - Implement getPreferences() and updatePreferences()
    - _Requirements: 6.2, 6.3, 8.1, 8.2_

  - [ ]* 19.2 Write unit tests for notification service
    - Test API calls with correct parameters
    - Test error handling
    - Test authentication token inclusion

- [ ] 20. Implement frontend error handling
  - [ ] 20.1 Add connection error handling
    - Display error message on connection failure
    - Show reconnection status to user
    - Provide manual reconnect button
    - _Requirements: 1.6_

  - [ ] 20.2 Add API error handling
    - Handle 401 errors (re-authenticate)
    - Handle 429 errors (rate limit)
    - Handle 500 errors (server error)
    - Display user-friendly error messages
    - _Requirements: 12.1_

  - [ ]* 20.3 Write unit tests for error handling
    - Test error message display
    - Test reconnection UI
    - Test error recovery

- [ ] 21. Checkpoint - Frontend complete, verify all functionality
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 22. Integration testing and end-to-end flows
  - [ ]* 22.1 Write integration tests for notification flows
    - Test complete flow: trigger event → notification created → delivered → read
    - Test offline user flow: trigger → pending → reconnect → delivered
    - Test preference flow: disable type → trigger → not delivered
    - Test browser notification flow: inactive tab → browser notification → click → navigate

  - [ ]* 22.2 Write E2E tests for critical user journeys
    - Student receives application status notification
    - Alumni receives application received notification
    - Verifier receives resume upload notification
    - User updates notification preferences

- [ ] 23. Performance testing and optimization
  - [ ]* 23.1 Load test WebSocket server
    - Test 10,000 concurrent connections
    - Measure connection establishment time
    - Measure message delivery latency
    - Verify memory usage remains stable

  - [ ]* 23.2 Load test notification broadcasting
    - Test broadcasting to 1,000+ users
    - Measure throughput (messages/second)
    - Verify batch processing efficiency
    - Test rate limiting under load

- [ ] 24. Documentation and deployment preparation
  - [ ] 24.1 Update API documentation
    - Document all notification REST endpoints
    - Document WebSocket events and payloads
    - Add examples for common use cases
    - Update Backend/API_REFERENCE.md

  - [ ] 24.2 Create notification system documentation
    - Document architecture and design decisions
    - Create troubleshooting guide
    - Document monitoring and alerting setup
    - Add configuration guide for deployment

  - [ ] 24.3 Update environment variables
    - Add Socket.IO configuration variables
    - Document required environment variables
    - Update .env.example files

  - [ ] 24.4 Create database migration script
    - Create script to add notification indexes
    - Create script to initialize default preferences for existing users
    - Test migration on staging environment

- [ ] 25. Final checkpoint - Complete system verification
  - Ensure all tests pass, ask the user if questions arise.
  - Verify all requirements are met
  - Conduct final code review
  - Prepare for deployment

## Notes

- Tasks marked with `*` are optional and can be skipped for faster MVP
- Each task references specific requirements for traceability
- Checkpoints ensure incremental validation at key milestones
- Property tests validate universal correctness properties
- Unit tests validate specific examples and edge cases
- Integration and E2E tests validate complete user flows
- The implementation follows a backend-first approach to enable early testing
- Frontend components are built incrementally and integrated into existing dashboards
- Performance testing ensures the system meets scalability requirements
