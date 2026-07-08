# PART 4 — DATABASE DESIGN, USER FLOWS & APPLICATION LOGIC

## System Role

Act as a Principal Software Architect and Database Engineer.

Design a scalable, production-ready, MongoDB-based backend that supports thousands of engineering teams.

Never denormalize data unnecessarily.

Avoid deeply nested documents unless required.

Design for maintainability and performance.

## Multi-Tenant Architecture

Forge is a multi-tenant SaaS.

- One company (Organization) can have many workspaces.
- One workspace contains:
  - Members
  - Projects
  - Documents
  - Repositories
  - Issues
  - Sprints
- Users may belong to multiple organizations.
- Never allow data leakage across organizations.
- Every database query must be scoped by:
  - `organizationId`
  - or
  - `workspaceId`

## Database Relationships

```
User
 ↓
Organization
 ↓
Workspace
 ↓
Project
 ↓
Issue
 ↓
Comments

Documentation
```

```
Workspace
 ↓
Documents
 ↓
Pages
 ↓
Blocks
 ↓
Comments
 ↓
Version History
```

GitHub

```
Workspace
 ↓
Repository
 ↓
Pull Requests
 ↓
Commits
 ↓
Releases
```

## User Flow

### Registration

```
Landing Page
 ↓
Sign Up
 ↓
Email Verification
 ↓
Create Organization
 ↓
Create Workspace
 ↓
Invite Members
 ↓
Connect GitHub
 ↓
Dashboard
```

### Returning User

```
Login
 ↓
Workspace Selector
 ↓
Dashboard
```

### Invite Flow

```
Owner
 ↓
Invite
 ↓
Email
 ↓
User accepts
 ↓
Workspace
 ↓
Permissions assigned
```

## Organization Model

One user can own multiple organizations.

Example:

```
Mahad
 ↓
Startup A
 ↓
Workspace
 ↓
Projects
```

```
Freelance Team
 ↓
Workspace
 ↓
Projects
```

Everything isolated.

## Workspace Model

Each workspace stores:

- Name
- Logo
- Description
- Timezone
- Theme
- GitHub Connections
- Members
- Projects
- Documents

## Project Model

Project contains:

- Overview
- Repository
- Sprint
- Issues
- Analytics
- Members
- Documentation

Never separate these into different products. Everything belongs to one project.

## Document Model

Everything is a page. Pages can contain pages.

```
API Docs
 ↓
Authentication
 ↓
JWT
 ↓
Refresh Tokens
```

Infinite nesting.

## Block Model

Every document consists of blocks.

Supported blocks:

- Heading
- Paragraph
- Checklist
- Table
- Image
- Code
- Callout
- Divider
- Math
- Quote
- Mermaid Diagram
- Embed
- Video

Each block has:

- `id`
- `type`
- `content`
- `metadata`
- `createdAt`
- `updatedAt`

## Issue Model

Issue contains:

- Title
- Description
- Priority
- Labels
- Sprint
- Assignee
- Repository
- Linked PR
- Comments
- Activity

## Comment Model

Supports:

- Replies
- Mentions
- Emoji
- Resolved
- Edited
- Deleted
- History

## Version History

Every save creates:

```
Snapshot
 ↓
Timestamp
 ↓
Author
 ↓
Summary
```

Users can:

- Compare
- Restore
- Preview

## GitHub Sync

```
Repositories
 ↓
Metadata
 ↓
Pull Requests
 ↓
Commits
 ↓
Releases
 ↓
Branches
```

Never store source code. Only metadata.

## Activity System

Every important action generates activity.

Examples:

- Document Created
- Issue Assigned
- Repository Linked
- PR Opened
- Comment Added
- AI Generated Docs

Timeline grouped by date.

## Notification System

Notification types:

- Mention
- Assignment
- Comment
- GitHub
- System
- AI
- Workspace

Supports:

- Read
- Unread
- Archive
- Mark All
- Filters

## Search System

Global search indexes:

- Projects
- Issues
- Documents
- Comments
- Repositories
- Members
- Commands

Support fuzzy matching. Highlight matched terms. Keyboard navigation.

## AI System

Dedicated AI service.

Capabilities:

- Generate Documentation
- Summarize Pull Requests
- Create Issues
- Meeting Summaries
- Explain Code
- Rewrite Text
- Generate RFC
- Convert Notes to Tasks

All AI requests logged. Conversation history saved.

## Command Palette

Ctrl + K

- Search
- Create
- Navigate
- Run commands

Examples:

- New Project
- New Document
- Invite User
- Search Issues
- Generate Docs
- Open Repository
- Go To Dashboard

## Permissions

| Role | Permissions |
|------|-------------|
| Owner | Everything |
| Admin | Everything except delete organization |
| Manager | Projects, Issues, Sprints, Members |
| Developer | Documents, Issues, Comments, Repositories |
| Viewer | Read only |

Permission checks happen on the backend, NOT frontend.

## Audit Log

Every organization has an Audit Log.

Stores:

- Who
- Did What
- When
- From Which Device
- IP (optional)
- Entity

## Security Model

- Passwords: Hashed.
- JWT: HTTP-only cookies.
- Rate limiting.
- Request validation.
- Role checks.
- Input sanitization.
- Secure file uploads.
- Never expose internal IDs unnecessarily.

## Offline Strategy

- Cache recent documents.
- Queue edits.
- Reconnect.
- Sync.
- Resolve conflicts.
- Never lose user data.

## Exports

Support exporting:

- Markdown
- PDF
- JSON

Future: HTML

## Imports

- Markdown
- Text

Future: Notion export

## Responsive Experience

- Desktop: Primary experience.
- Tablet: Fully functional.
- Mobile: Focused on reading, commenting, notifications, and quick issue management rather than full-scale document editing.

## Analytics (Lightweight)

Per project:

- Open Issues
- Completed Issues
- Sprint Velocity
- PR Count
- Active Members
- Recent Documents

Avoid clutter with dozens of charts.

## Final Instruction

Generate the application around engineering workflows, not generic business dashboards. Every screen should answer the question:

> "What does a software engineer need to do next?"

Avoid unnecessary features that don't improve developer productivity.
