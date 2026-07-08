PART 2 — INFORMATION ARCHITECTURE & COMPLETE APPLICATION SCREENS
MASTER INSTRUCTION

Never generate disconnected pages.

Every page must belong to one cohesive design system.

Every page must share

spacing
typography
colors
shadows
border radius
interactions

No page should feel designed by another designer.

Everything should feel like one product.

APPLICATION HIERARCHY
ForgeOS

├── Authentication
│
├── Workspace Selection
│
├── Dashboard
│
├── Projects
│      ├── Overview
│      ├── Kanban
│      ├── Timeline
│      ├── Sprint
│      ├── Issues
│      ├── Analytics
│
├── Documentation
│      ├── Page Tree
│      ├── Editor
│      ├── Comments
│      ├── Version History
│
├── GitHub
│      ├── Repositories
│      ├── Pull Requests
│      ├── Commits
│      ├── Releases
│
├── AI Assistant
│
├── Search
│
├── Notifications
│
├── Activity
│
├── Team
│
├── Settings
│
└── Profile
DASHBOARD

This should immediately communicate

"I know exactly what my engineering team is doing."

NOT

"Here's 15 meaningless charts."

Layout

------------------------------------------------

Breadcrumb

Workspace

Quick Search

Notifications

Profile

------------------------------------------------

Welcome

Today's Summary

------------------------------------------------

Widget Grid

------------------------------------------------

Recent Activity

------------------------------------------------

Widgets

Sprint Progress
Sprint 12

████████░░░

80%

12 tasks left

Assigned Issues
Authentication Bug

High Priority

Due Today

Recent Documents
API Docs

Architecture RFC

Meeting Notes

GitHub Activity
5 PRs Open

12 Commits Today

2 Failed Builds

AI Suggestions
Your Authentication docs are outdated.

Generate updated docs?

Online Team
🟢 Sarah

🟢 Ahmed

🟡 John

Deadlines
Sprint Ends

Tomorrow


Widgets should be

Resizable

Draggable

Animated

PROJECTS

Click

Projects

Sidebar

↓

Projects

Layout

Projects

--------------------------------

All Projects

+

Search

--------------------------------

Cards

--------------------------------

Card

Project Icon

Authentication

12 Members

54 Issues

Sprint 14

Progress Bar


Hover

Shows

Last Activity

Open PRs

AI Summary

Project page

Overview

Issues

Sprint

Kanban

Documentation

GitHub

Members

Analytics

Tabs.

Never separate pages.

PROJECT OVERVIEW

Hero section

Authentication

Repository Connected

Sprint 15

Last Updated


Cards

Open Issues

Velocity

Commits

Deployments


Recent

Activity

Timeline

KANBAN

Inspired by

Linear

NOT Trello.

Columns

Todo

In Progress

Review

Done

Cards

Issue Number

Priority

Title

Assignee

Labels

Estimate

Comments


Drag

Drop

Smooth animations.

Issue drawer

Instead of opening new page.

Slide from right.

Contains

Description

Comments

Attachments

History

AI

ISSUES

Professional issue tracker.

Layout

Filters

Search

Sort

--------------------------------

Issue Table

--------------------------------

Issue row

#

Title

Status

Priority

Assignee

Labels

Repository

Updated


Issue details

Description

Checklist

Linked PR

Activity

Comments

Files

History


Issue creation

Modal

Not page.

SPRINTS

Layout

Current Sprint

Goal

Progress

Velocity

Burndown


Task list

Authentication

API

Frontend

Testing

Deployment


Burndown

Minimal line chart.

No giant analytics dashboard.

DOCUMENTATION

This is the heart.

Must rival Notion.

Three column layout

Sidebar

↓

Pages

-------------------

Editor

-------------------

Comments

AI

Activity


Editor

Massive writing space.

Little chrome.

Lots of whitespace.

Toolbar

Minimal.

Appears when needed.

Blocks

Paragraph

Heading

Checklist

Code

Callout

Table

Image

Video

Divider

Quote

Math

Mermaid

Slash Menu

/

↓

Paragraph

Heading

Code

Checklist

Table

Image

Mermaid


Beautiful.

Fast.

Page Tree

Supports

Unlimited nesting.

Drag.

Drop.

Collapse.

Favorite.

Archive.

Search.

Right Panel

Comments

AI

Version History

Activity

Tabs.

COMMENTS

Google Docs.

Highlight

↓

Comment.

Thread

Replies

Mentions

Resolve

Reopen

Emoji

VERSION HISTORY

Timeline

Today

↓

Yesterday

↓

Last Week


Click

Preview.

Restore.

Compare.

GITHUB

Should not copy GitHub.

Summarize GitHub.

Landing page

Repositories

Frontend

Backend

Landing Page


Each repository

Card

Stars

Open PR

Issues

Branch

Last Commit


Repository

Tabs

Overview

Pull Requests

Commits

Issues

Releases

Contributors


Pull Requests

Beautiful cards.

Title

Author

Checks

Reviewers

Merge Status


Commit Timeline

Avatar

Message

Hash

Time


Vertical.

Release Notes

Cards.

AI

One dedicated workspace.

Layout

Conversation

↓

Suggestions

↓

History


Left

History.

Center

Chat.

Right

Quick Actions.

Quick prompts

Explain Code

Generate Docs

Summarize PR

Create Sprint

Meeting Summary


Responses

Beautiful Markdown.

Code highlighting.

Copy.

Insert into document.

GLOBAL SEARCH

CTRL + K

Overlay

Searches

Everything.

Results

Grouped

Projects

Documents

Issues

Repositories

Users

Commands


Keyboard navigation.

ACTIVITY FEED

Timeline

Ahmed created PR

↓

Sarah edited docs

↓

John completed issue

↓

AI generated RFC


Infinite scroll.

NOTIFICATIONS

Dropdown

Grouped

Unread

Mark All Read

Filter

Mentions

Comments

GitHub

AI

Tasks

TEAM PAGE

Members

Cards

Avatar

Role

Projects

GitHub

Activity


Invite

Modal.

PROFILE

Overview

Recent Activity

Assigned Issues

Documents

GitHub

Preferences

SETTINGS

Sections

General

Workspace

Appearance

Notifications

GitHub

AI

Security

Members

API Keys

Danger Zone

COMMAND PALETTE

Inspired by Raycast.

Commands

New Issue

New Project

New Document

Invite Member

Generate Docs

Search

Go To Repository


No lag.

Keyboard only.

MOBILE

Do NOT shrink desktop.

Redesign.

Bottom navigation.

Cards.

Stacked layouts.

Swipe gestures.

TABLET

Adaptive sidebar.

Resizable editor.

Floating panels.

COMPONENTS REQUIRED

Lovable/v0 must build reusable components for:

Button
Icon Button
Input
Search Bar
Select
Multi-select
Avatar
Badge
Status Pill
Tabs
Accordion
Tree View
Kanban Card
Issue Card
Repository Card
Document Card
Notification Item
AI Response
Command Palette
Sidebar Item
Breadcrumb
Skeleton Loader
Empty State
Error State
Modal
Drawer
Toast
Tooltip
Context Menu
Dropdown
Activity Item
Comment Thread
Mention Component
Markdown Renderer
Code Block
Diff Viewer
Timeline
Rich Text Toolbar

Every component must support:

Hover
Focus
Disabled
Loading
Error
Dark mode
Keyboard navigation
Responsive behavior
FINAL INSTRUCTION FOR THIS PART

Design every screen with the mindset that ForgeOS is a product used 8–10 hours a day by professional software engineers. Prioritize density without clutter, fast keyboard workflows, predictable layouts, and an interface that fades into the background so users can focus on their work. Avoid decorative elements that reduce productivity.
