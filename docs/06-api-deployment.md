PART 6 — API SPECIFICATION, SOCKET CONTRACTS & DEPLOYMENT
SYSTEM ROLE

Act as a Principal Backend Architect and Platform Engineer.

Generate a production-ready MERN backend with clear API contracts, WebSocket event definitions, security rules, and deployment configuration.

AUTHENTICATION FLOW
Login
POST

/api/auth/login

Request

email: string

password: string

Response

accessToken

user

workspaces

Behavior

Set HTTP-only refresh token cookie

Return access token

Load user workspaces

Refresh Token
POST

/api/auth/refresh

Uses refresh cookie.

Returns new access token.

Logout
POST

/api/auth/logout

Clears refresh cookie.

WORKSPACE APIs
Workspaces
GET

/api/workspaces

POST

/api/workspaces

PATCH

/api/workspaces/:id

DELETE

/api/workspaces/:id

Members

POST

/api/workspaces/:id/invite

PATCH

/api/workspaces/:id/members/:memberId

DELETE

/api/workspaces/:id/members/:memberId

PROJECT APIs
GET

/api/projects?workspaceId=

POST

/api/projects

GET

/api/projects/:id

PATCH

/api/projects/:id

DELETE

/api/projects/:id

ISSUE APIs
Issue Endpoints
GET

/api/issues?projectId=&status=&assignee=

POST

/api/issues

GET

/api/issues/:id

PATCH

/api/issues/:id

DELETE

/api/issues/:id

Comments

POST

/api/issues/:id/comments

PATCH

/api/comments/:id

DELETE

/api/comments/:id

DOCUMENTATION APIs
Document Endpoints
GET

/api/documents/tree?workspaceId=

POST

/api/documents

GET

/api/documents/:id

PATCH

/api/documents/:id

DELETE

/api/documents/:id

Version History

GET

/api/documents/:id/versions

POST

/api/documents/:id/restore/:versionId

SEARCH API
GET

/api/search?q=&workspaceId=

Returns grouped results

projects

documents

issues

repositories

users

NOTIFICATION API
Notification Endpoints
GET

/api/notifications

POST

/api/notifications/:id/read

POST

/api/notifications/read-all

GITHUB INTEGRATION
GitHub Endpoints
GET

/api/github/connect

GET

/api/github/callback

GET

/api/github/repositories

GET

/api/github/repos/:owner/:repo/pulls

GET

/api/github/repos/:owner/:repo/commits

GET

/api/github/repos/:owner/:repo/releases

Store only metadata, not source code.

AI APIs (Groq)
AI Endpoints
POST

/api/ai/summarize

POST

/api/ai/generate-docs

POST

/api/ai/explain-code

POST

/api/ai/create-tasks

POST

/api/ai/meeting-notes

Every request should be logged for history.

SOCKET.IO CONTRACT
Connection

Client emits:

auth:join

Join workspace room

Rooms

workspace:{id}

project:{id}

document:{id}

issue:{id}

Events

Event

	

Purpose




document:update

	

Live editing




cursor:move

	

Live cursors




user:typing

	

Typing indicator




comment:created

	

New comment




issue:updated

	

Issue changes




notification:new

	

Push notification




presence:update

	

Online users

YJS COLLABORATION
Real-Time Editing

Use Yjs + Socket.IO provider for real-time document editing.

Features

Conflict-free editing

Live cursors

Presence

Offline support

Automatic merge

FILE UPLOADS
Uploads

Use Multer + Cloudinary.

Supported

Images

PDFs

Markdown files

Limit

20 MB

SECURITY RULES
Security

Helmet

Rate limiting

JWT auth

HTTP-only cookies

CORS whitelist

Zod validation

XSS sanitization

NoSQL injection prevention

RBAC middleware

DEPLOYMENT
Infrastructure

Frontend

Vercel

Backend

Render

Database

MongoDB Atlas

CI/CD

GitHub Actions

Docker

docker-compose for local development

FINAL MASTER INSTRUCTION

Generate Foundry as a production-grade MERN SaaS platform.

Prioritize modular architecture, reusable components, strict typing, clean APIs, real-time collaboration, and enterprise-level UX.

Avoid toy implementations, placeholder data, and monolithic files.

The result should feel like software built by a professional startup team preparing for a real launch.
