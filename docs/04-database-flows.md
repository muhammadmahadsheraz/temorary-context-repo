PART 4 — DATABASE DESIGN, USER FLOWS & APPLICATION LOGIC
SYSTEM ROLE

Act as a Principal Software Architect and Database Engineer.

Design a scalable, production-ready, MongoDB-based backend that supports thousands of engineering teams.

Never denormalize data unnecessarily.

Avoid deeply nested documents unless required.

Design for maintainability and performance.

MULTI-TENANT ARCHITECTURE

Forge is a multi-tenant SaaS.

One company (Organization) can have many workspaces.

One workspace contains:

Members
Projects
Documents
Repositories
Issues
Sprints

Users may belong to multiple organizations.

Never allow data leakage across organizations.

Every database query must be scoped by:

organizationId

or

workspaceId
DATABASE RELATIONSHIPS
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

GitHub

Workspace

↓

Repository

↓

Pull Requests

↓

Commits

↓

Releases
USER FLOW
Registration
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
Returning User
Login

↓

Workspace Selector

↓

Dashboard
Invite Flow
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
ORGANIZATION MODEL

One user can own multiple organizations.

Example

Mahad

↓

Startup A

↓

Workspace

↓

Projects

--------------------

Freelance Team

↓

Workspace

↓

Projects

Everything isolated.

WORKSPACE MODEL

Each workspace stores

Name

Logo

Description

Timezone

Theme

GitHub Connections

Members

Projects

Documents
PROJECT MODEL

Project

contains

Overview

Repository

Sprint

Issues

Analytics

Members

Documentation

Never separate these into different products.

Everything belongs to one project.

DOCUMENT MODEL

Everything is a page.

Pages can contain pages.

API Docs

↓

Authentication

↓

JWT

↓

Refresh Tokens

Infinite nesting.

BLOCK MODEL

Every document consists of blocks.

Supported blocks

Heading

Paragraph

Checklist

Table

Image

Code

Callout

Divider

Math

Quote

Mermaid Diagram

Embed

Video

Each block has

id

type

content

metadata

createdAt

updatedAt
ISSUE MODEL

Issue

contains

Title

Description

Priority

Labels

Sprint

Assignee

Repository

Linked PR

Comments

Activity
COMMENT MODEL

Supports

Replies

Mentions

Emoji

Resolved

Edited

Deleted

History

VERSION HISTORY

Every save creates

Snapshot

↓

Timestamp

↓

Author

↓

Summary

Users can

Compare

Restore

Preview

GITHUB SYNC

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

Never store source code.

Only metadata.

ACTIVITY SYSTEM

Every important action generates activity.

Examples

Document Created

↓

Issue Assigned

↓

Repository Linked

↓

PR Opened

↓

Comment Added

↓

AI Generated Docs

Timeline grouped by date.

NOTIFICATION SYSTEM

Notification types

Mention

↓

Assignment

↓

Comment

↓

GitHub

↓

System

↓

AI

↓

Workspace

Supports

Read

Unread

Archive

Mark All

Filters

SEARCH SYSTEM

Global search indexes

Projects

Issues

Documents

Comments

Repositories

Members

Commands

Support fuzzy matching.

Highlight matched terms.

Keyboard navigation.

AI SYSTEM

Dedicated AI service.

Capabilities

Generate Documentation

↓

Summarize Pull Requests

↓

Create Issues

↓

Meeting Summaries

↓

Explain Code

↓

Rewrite Text

↓

Generate RFC

↓

Convert Notes to Tasks

All AI requests logged.

Conversation history saved.

COMMAND PALETTE

Ctrl + K

Search

Create

Navigate

Run commands

Examples

New Project

New Document

Invite User

Search Issues

Generate Docs

Open Repository

Go To Dashboard
PERMISSIONS

Owner

Everything

Admin

Everything except delete organization

Manager

Projects

Issues

Sprints

Members

Developer

Documents

Issues

Comments

Repositories

Viewer

Read only

Permission checks happen

Backend

NOT frontend.

AUDIT LOG

Every organization has

Audit Log

Stores

Who

↓

Did What

↓

When

↓

From Which Device

↓

IP (optional)

↓

Entity
SECURITY MODEL

Passwords

Hashed.

JWT

HTTP-only cookies.

Rate limiting.

Request validation.

Role checks.

Input sanitization.

Secure file uploads.

Never expose internal IDs unnecessarily.

OFFLINE STRATEGY

Cache recent documents.

Queue edits.

Reconnect.

Sync.

Resolve conflicts.

Never lose user data.

EXPORTS

Support exporting

Markdown

PDF

JSON

Future

HTML

IMPORTS

Markdown

Text

Future

Notion export

RESPONSIVE EXPERIENCE

Desktop

Primary experience.

Tablet

Fully functional.

Mobile

Focused on reading, commenting, notifications, and quick issue management rather than full-scale document editing.

ANALYTICS (Lightweight)

Per project

Open Issues
Completed Issues
Sprint Velocity
PR Count
Active Members
Recent Documents

Avoid clutter with dozens of charts.

FINAL INSTRUCTION

Generate the application around engineering workflows, not generic business dashboards. Every screen should answer the question:

"What does a software engineer need to do next?"

Avoid unnecessary features that don't improve developer productivity.

