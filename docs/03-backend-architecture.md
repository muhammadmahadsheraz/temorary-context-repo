# PART 3 — FULL STACK BACKEND & MERN ARCHITECTURE

## SYSTEM ROLE

You are now acting as a Principal MERN Architect.

You are responsible for building a production-grade backend for ForgeOS.

Never build a demo backend. Never place all logic inside one file. Never use monolithic controllers.

Every module must be independent. Architecture must be scalable.

## STACK

**Generate**

- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT
- Socket.IO
- Redis (optional abstraction)
- Cloudinary
- Groq API
- GitHub OAuth
- Google OAuth
- Docker
- Multer
- Morgan
- Helmet
- Cors
- Compression
- Express Rate Limit
- Zod
- bcrypt
- jsonwebtoken

**Never use**

- Firebase
- Supabase
- Prisma
- SQL
- NestJS

## PROJECT STRUCTURE

```
forgeos/
├── client/
├── server/
│   └── src/
│       ├── config/
│       ├── controllers/
│       ├── middlewares/
│       ├── models/
│       ├── routes/
│       ├── services/
│       ├── repositories/
│       ├── validators/
│       ├── sockets/
│       ├── events/
│       ├── utils/
│       ├── types/
│       ├── jobs/
│       ├── cron/
│       ├── constants/
│       └── uploads/
├── shared/
├── docs/
├── docker/
├── .github/
└── README.md
```

Everything separated.

## MODULES

Generate the backend as modules.

- Authentication
- Users
- Workspace
- Projects
- Issues
- Documentation
- Comments
- Notifications
- GitHub
- AI
- Search
- Activity
- Files
- Version History
- Sockets

Never mix responsibilities.

## EXPRESS STRUCTURE

Each module contains:

- controller
- service
- repository
- validator
- routes
- model
- types

Example:

```
projects/
├── project.controller.ts
├── project.service.ts
├── project.repository.ts
├── project.routes.ts
├── project.model.ts
└── project.validation.ts
```

## API STYLE

REST. Consistent. Plural resources.

Example:

```
GET    /api/projects
POST   /api/projects
PATCH  /api/projects/:id
DELETE /api/projects/:id
```

Never:

```
/createProject
/getProjects
/updateProject
```

## RESPONSE FORMAT

Every API returns:

```json
{
  "success": true,
  "message": "",
  "data": {}
}
```

Errors:

```json
{
  "success": false,
  "message": "",
  "errors": []
}
```

## AUTHENTICATION

- JWT
- Access Token
- Refresh Token
- HTTP Only Cookies
- Bcrypt passwords
- Email verification
- Password reset
- Google OAuth
- GitHub OAuth

### RBAC

**Roles**

- Owner
- Admin
- Manager
- Developer
- Viewer

Each Workspace controls permissions. Never global roles.

**Permissions**

- Projects
- Issues
- Documents
- Members
- Settings
- Repositories

Each permission checked by middleware.

## DATABASE MODELS

Generate Mongoose models.

### User

- id
- name
- email
- password
- avatar
- bio
- role
- createdAt
- updatedAt

### Workspace

- id
- name
- slug
- logo
- owner
- members
- settings

### Project

- id
- workspace
- name
- description
- status
- repository
- createdBy
- members

### Issue

- id
- project
- title
- description
- priority
- status
- assignee
- labels
- comments
- attachments
- activity

### Document

- id
- workspace
- title
- icon
- cover
- blocks
- parent
- version

### Comment

- id
- document
- issue
- author
- content
- mentions
- resolved

### Notification

- id
- user
- title
- message
- type
- read

### GitHub Repository

- id
- installation
- repoId
- owner
- branch
- url

### Activity

- id
- user
- action
- entity
- entityId
- timestamp

### AI History

- id
- user
- prompt
- response
- tokens
- model

## SOCKET.IO

Create Socket.IO namespace.

**Rooms**

- Workspace
- Project
- Document
- Issue

**Events**

- User Joined
- User Left
- Typing
- Document Updated
- Issue Updated
- Notification
- Comment Added
- Cursor Position
- Presence Changed
- Project Updated

Never broadcast everything. Broadcast only to room.

## REAL TIME DOCUMENTS

Integrate:

- Yjs
- Socket.IO provider
- Document rooms
- Live cursors
- Typing indicators
- Conflict resolution

Never overwrite edits.

## NOTIFICATIONS

- Store in Database
- Push via Socket.IO
- Mark Read
- Mark All
- Filter
- Pagination

## SEARCH

Use Mongo Text Index.

Search:

- Projects
- Documents
- Issues
- Comments
- Members

One endpoint:

```
GET /search?q=
```

Grouped results.

## FILE UPLOADS

Use Multer with Cloudinary storage.

Support:

- Images
- PDF
- Markdown

Maximum size: 20MB.

Virus scan abstraction.

## GITHUB INTEGRATION

OAuth. Connect account.

Fetch:

- Repositories
- Pull Requests
- Commits
- Releases
- Branches
- Issues

Store metadata. Do NOT clone repositories. Only metadata.

## AI

Groq API. Create AI Service.

Functions:

- Summarize
- Generate Docs
- Explain Code
- Meeting Notes
- Generate Tasks
- Rewrite
- Improve Writing

One service. Multiple endpoints.

## ACTIVITY

Every mutation creates Activity.

Examples:

- Issue Created
- Document Edited
- PR Linked
- Comment Added
- Notification Sent

## VERSION HISTORY

Every document save creates a snapshot.

- Can restore
- Can compare
- Store diff metadata

## ERROR HANDLING

Global middleware. Never try/catch every controller. Centralized.

## LOGGING

Morgan. Custom logger.

- Development: Verbose
- Production: Minimal

## VALIDATION

Zod. Never trust frontend. Validate every request.

## SECURITY

- Helmet
- Rate Limit
- Sanitize
- JWT
- CORS
- Cookie Security
- XSS protection
- NoSQL Injection prevention
- CSRF strategy for cookie-based auth

## PERFORMANCE

- Pagination
- Lazy Loading
- Indexes
- Aggregation Pipelines
- Debouncing
- Caching abstraction
- Virtualization support

## DEPLOYMENT

- Dockerfile
- docker-compose
- Environment variables
- Health check endpoint
- GitHub Actions CI
- Production-ready scripts

## API DOCUMENTATION

Generate OpenAPI (Swagger). Every route documented.

- Request examples
- Response examples
- Error examples

## TESTING

- Unit
- Integration
- API
- Socket

Generate testing structure.

## FINAL GOAL

Generate a backend that feels like it was designed by a senior backend engineer at Stripe or GitHub—not a tutorial project. Prioritize modularity, maintainability, security, and extensibility over speed of implementation. Use clean architecture principles, keep business logic out of controllers, and ensure every feature can scale independently.

> ⚠️ One thing I'd change before you continue
>
> I would rename the product again.
>
> "ForgeOS" is good, but the OS suffix makes it sound like an operating system.
>
> I'd use something that sounds like a real SaaS platform:
>
> - Forge
> - Nexa
> - Atlas
> - Circuit
> - Relay
> - Foundry
> - StackPilot
> - Pulse
> - Anchor
>
> My favorite is Foundry.
>
> Foundry — The engineering workspace where software is planned, built, and shipped.
>
> It sounds like a company that could genuinely exist, it's memorable, and it doesn't immediately pigeonhole the product as "another Notion clone." If you end up turning this into a portfolio centerpiece—or even a real startup—that kind of branding helps.
>
> At this point, you're no longer writing a "prompt." You're writing a Software Requirements Specification (SRS) that Lovable/v0 will use as context. That's actually a good thing. The more structured and detailed it is, the better the generated application.
