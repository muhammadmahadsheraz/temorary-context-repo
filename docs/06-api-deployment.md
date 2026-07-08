# PART 6 — API SPECIFICATION, SOCKET CONTRACTS & DEPLOYMENT

## System Role

Act as a Principal Backend Architect and Platform Engineer. Generate a production-ready MERN backend with clear API contracts, WebSocket event definitions, security rules, and deployment configuration.

## Authentication Flow

### `POST /api/auth/login`

- **Request:** `{ email: string, password: string }`
- **Response:** `{ accessToken, user, workspaces }`
- **Behavior:** Set HTTP-only refresh token cookie, return access token, load user workspaces

### `POST /api/auth/refresh`

- Uses refresh cookie
- Returns new access token

### `POST /api/auth/logout`

- Clears refresh cookie

## Workspace APIs

### `GET /api/workspaces`

### `POST /api/workspaces`

### `PATCH /api/workspaces/:id`

### `DELETE /api/workspaces/:id`

### `POST /api/workspaces/:id/invite`

### `PATCH /api/workspaces/:id/members/:memberId`

### `DELETE /api/workspaces/:id/members/:memberId`

## Project APIs

### `GET /api/projects?workspaceId=`

### `POST /api/projects`

### `GET /api/projects/:id`

### `PATCH /api/projects/:id`

### `DELETE /api/projects/:id`

## Issue APIs

### Issue Endpoints

### `GET /api/issues?projectId=&status=&assignee=`

### `POST /api/issues`

### `GET /api/issues/:id`

### `PATCH /api/issues/:id`

### `DELETE /api/issues/:id`

### Comments

### `POST /api/issues/:id/comments`

### `PATCH /api/comments/:id`

### `DELETE /api/comments/:id`

## Documentation APIs

### Document Endpoints

### `GET /api/documents/tree?workspaceId=`

### `POST /api/documents`

### `GET /api/documents/:id`

### `PATCH /api/documents/:id`

### `DELETE /api/documents/:id`

### Version History

### `GET /api/documents/:id/versions`

### `POST /api/documents/:id/restore/:versionId`

## Search API

### `GET /api/search?q=&workspaceId=`

Returns grouped results: projects, documents, issues, repositories, users

## Notification API

### Notification Endpoints

### `GET /api/notifications`

### `POST /api/notifications/:id/read`

### `POST /api/notifications/read-all`

## GitHub Integration

### GitHub Endpoints

### `GET /api/github/connect`

### `GET /api/github/callback`

### `GET /api/github/repositories`

### `GET /api/github/repos/:owner/:repo/pulls`

### `GET /api/github/repos/:owner/:repo/commits`

### `GET /api/github/repos/:owner/:repo/releases`

Store only metadata, not source code.

## AI APIs (Groq)

### AI Endpoints

### `POST /api/ai/summarize`

### `POST /api/ai/generate-docs`

### `POST /api/ai/explain-code`

### `POST /api/ai/create-tasks`

### `POST /api/ai/meeting-notes`

Every request should be logged for history.

## Socket.IO Contract

### Connection

Client emits: `auth:join` — Join workspace room

### Rooms

- `workspace:{id}`
- `project:{id}`
- `document:{id}`
- `issue:{id}`

### Events

| Event | Purpose | Room |
|-------|---------|------|
| `document:update` | Live editing | document:{id} |
| `cursor:move` | Live cursors | document:{id} |
| `user:typing` | Typing indicator | workspace:{id} |
| `comment:created` | New comment | issue:{id} |
| `issue:updated` | Issue changes | project:{id} |
| `notification:new` | Push notification | user |
| `presence:update` | Online users | workspace:{id} |

## Yjs Collaboration

### Real-Time Editing

Use Yjs + Socket.IO provider for real-time document editing.

### Features

- Conflict-free editing
- Live cursors
- Presence
- Offline support
- Automatic merge

## File Uploads

### Uploads

Use Multer + Cloudinary.

### Supported

- Images
- PDFs
- Markdown files

### Limit

20 MB

## Security Rules

- Helmet
- Rate limiting
- JWT auth
- HTTP-only cookies
- CORS whitelist
- Zod validation
- XSS sanitization
- NoSQL injection prevention
- RBAC middleware

## Deployment

### Infrastructure

| Component | Provider |
|-----------|----------|
| Frontend | Vercel |
| Backend | Render |
| Database | MongoDB Atlas |
| CI/CD | GitHub Actions |
| Docker | docker-compose for local development |

## Final Master Instruction

Generate Foundry as a production-grade MERN SaaS platform. Prioritize modular architecture, reusable components, strict typing, clean APIs, real-time collaboration, and enterprise-level UX. Avoid toy implementations, placeholder data, and monolithic files. The result should feel like software built by a professional startup team preparing for a real launch.
