# Real-Time Chat Application

## Project Overview

Build a real-time chat application using **raw WebSockets in Node.js**, enabling users to participate in chat rooms, interact through messages, and highlight popular discussions based on community engagement.

## Core Features

### 1. Chat Room Management (Admin)
- Allow administrators to create new chat sessions/rooms.
- Each chat room should support the following configurable properties:
  - **Name:** Name of the chat room.
  - **Start Time:** Scheduled start time of the chat session.
  - **Open Status (`is_open`):** Indicates whether the chat room is open for users to join and interact.
  - **Cooldown Time (`cool_down_time`):** Configurable cooldown duration for the chat room.

### 2. User Participation
- Allow users to join available chat rooms.
- Enable users to send and receive messages in real time using WebSockets.

### 3. Message Upvoting
- Allow users to upvote chat messages.
- Track the number of upvotes received by each message.

### 4. Popular Messages Section
- Automatically move messages receiving **more than 3 upvotes** to a separate section.
- Keep highly upvoted messages highlighted for better visibility.

### 5. Admin Notifications
- Trigger an alert to the administrator when a chat message receives **more than 10 upvotes**.
- Enable administrators to identify and respond to highly engaging messages.

## Technology Stack

- **Backend:** Node.js
- **Communication Protocol:** Raw WebSockets

