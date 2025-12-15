This repository contains a secure, real-time chat application built to showcase practical full-stack engineering skills with a strong focus on authentication, encryption, and real-time communication.

The application enables authenticated users to communicate instantly through private and group chats, while ensuring that sensitive data such as messages and tokens are handled securely using industry-standard practices.

This project reflects how modern production chat systems are architected, deployed, and secured.

🎯 Core Objectives
Implement secure user authentication without third-party auth providers

Enable real-time messaging using WebSockets

Encrypt chat messages before database storage

Manage sessions using Access & Refresh Tokens

Design a scalable backend and clean frontend architecture

🛠️ Technology Stack
🎨 Frontend
React (Vite)

JavaScript (ES6+)

Native WebSocket API

Custom CSS with Light & Dark themes

Deployed on Vercel

⚙️ Backend
Django

Django REST Framework

Django Channels (WebSockets)

JWT-based authentication

AES-256 encryption for messages

Deployed on Render

🗄️ Database
PostgreSQL (Production)

SQLite (Local development)

✨ Application Features
🔑 Authentication & Session Management
Custom-built authentication flow

JWT-based Access & Refresh Tokens

Access Token

Short validity (15 minutes)

Required for all protected APIs & WebSockets

Refresh Token

Valid for 7 days

Stored securely as HTTP-only cookie

Rotation mechanism implemented

Logout revokes active sessions

💬 Messaging Capabilities
👤 Private Chats
Users can start one-to-one conversations

Existing private chats are reused

Messages delivered instantly via WebSockets

👥 Group Chats
Create and manage group conversations

Join available public groups

Persistent group message history

Real-time updates for all members

🔒 Security & Data Protection
All messages are encrypted using AES-256 before saving to the database

No plaintext messages are ever stored

Messages are decrypted only when sent to authorized clients

Passwords are hashed using bcrypt

Token validation enforced across APIs and WebSockets

🧱 System Architecture
🔷 High-Level Design
pgsql
Copy code
React Client (Vite)
        │
        │ HTTPS (JWT)
        ▼
Django REST API Layer
(Authentication & Chat APIs)
        │
        │ WebSocket (JWT-secured)
        ▼
Django Channels
(Real-Time Messaging)
        │
        ▼
Encrypted Database
🔁 Authentication Workflow
1️⃣ User Login
User submits credentials

Backend validates user

Issues:

Access Token (JWT)

Refresh Token (JWT)

Access token stored in sessionStorage

Refresh token stored as HTTP-only cookie

2️⃣ Authorized API Requests
Each protected request requires:

makefile
Copy code
Authorization: Bearer <access_token>
3️⃣ Token Renewal
Access token expires

Client requests /refresh/

Backend:

Verifies refresh token

Revokes old token

Issues a new access token

4️⃣ Logout
Client clears session

Tokens are invalidated

User state is reset

⚡ Real-Time Communication
WebSocket connection is created after authentication

JWT access token is validated during WebSocket handshake

Each chat operates within its own WebSocket room

Messages are broadcast instantly to all active members

WebSocket URL Pattern

php-template
Copy code
wss://backend-domain/ws/chat/<chat_id>/?token=<access_token>
🔐 Message Encryption Pipeline
Stage	Action
Message creation	Encrypted on backend
Database storage	Stored as encrypted text
Message delivery	Decrypted before sending

Why server-side encryption?

Prevents sensitive data leaks

Protects against database compromise

Centralizes cryptographic logic

🗃️ Database Schema (Simplified)
User
id

username

email

password (hashed)

Chat
id

is_group

name

created_by

created_at

ChatMember
chat

user

Message
id

chat

sender

encrypted_text

created_at

RefreshToken
user

token_hash

expires_at

is_revoked

🔌 API Summary
Authentication
POST /login/

POST /refresh/

POST /reg_user/

Chat
POST /chat/create/

POST /chat/private/

GET /chat/list/

GET /chat/explore/

POST /chat/<chat_id>/add/

GET /chat/<chat_id>/history/

🚀 Deployment Details
Backend
Hosted on Render

HTTPS enabled

CORS configured for frontend access

Frontend
Hosted on Vercel

Uses environment variables for backend URLs

SPA routing configured

⚖️ Design Decisions & Trade-offs
JWT Authentication

✔ Stateless and scalable

✖ Requires careful token lifecycle handling

WebSockets

✔ Real-time user experience

✖ Requires persistent connections

Server-Side Encryption

✔ Strong data security

✖ Slight computational overhead

🔮 Planned Enhancements
Typing indicators

Online/offline presence

Message read receipts

Role-based group permissions

Media and file sharing

