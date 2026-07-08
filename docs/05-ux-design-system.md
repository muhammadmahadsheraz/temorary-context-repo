# PART 5 — UX, MICROINTERACTIONS, DESIGN SYSTEM & FRONTEND ENGINEERING

## SYSTEM ROLE

You are the Lead UX Designer, Design Systems Engineer, Accessibility Specialist, and Senior Frontend Architect.

Every interaction should feel intentional. The user should never wonder:
- where they are
- what they can do
- what changed
- whether something is loading

The interface should feel invisible.

## DESIGN PRINCIPLES

Optimize for:
- speed
- clarity
- confidence
- discoverability
- consistency

Avoid:
- visual clutter
- unnecessary dialogs
- excessive animations
- confusing navigation
- duplicated actions

## USER EXPERIENCE PRINCIPLES

Every page should answer:
- What am I looking at?
- What can I do?
- What changed?
- What happens next?

The user should never need to guess.

## VISUAL HIERARCHY

Every page follows:
```
Header
↓
Primary Action
↓
Main Content
↓
Secondary Content
↓
Supporting Information
```

Never place important actions below the fold.

## PAGE WIDTH

- Maximum content width: 1600px
- Documentation editor: 900px
- Dashboard: Fluid

Never centered tiny cards.

## GRID SYSTEM

- 12-column CSS Grid
- Gap: 24px

Cards align perfectly. No uneven spacing.

## COMPONENT DESIGN RULES

Every component must support:
- Hover
- Focus
- Active
- Disabled
- Loading
- Success
- Error
- Dark Mode
- Keyboard Navigation
- Reduced Motion
- Touch

## BUTTONS

Variants:
- Primary
- Secondary
- Ghost
- Danger
- Outline
- Link
- Icon
- Loading

Buttons never exceed 44px height.

## INPUTS

Support:
- Validation
- Icons
- Search
- Password Toggle
- Character Count
- Loading
- Success
- Error
- Autocomplete

## TABLES

Professional. Not Bootstrap.

Features:
- Sorting
- Filtering
- Column Resize
- Sticky Header
- Pagination
- Selection
- Keyboard Navigation

## DRAWERS

Prefer drawers over new pages.

Examples:
- Issue Details
- Notification Center
- AI Assistant
- Document Info
- Activity

## MODALS

Use sparingly. Only for:
- Delete
- Invite
- Settings
- Confirmation

Never open modals inside modals.

## TOASTS

- Bottom Right
- Success
- Error
- Info
- Undo support

## LOADING STATES

Never show: "Loading..."

Use:
- Skeletons
- Blur placeholders
- Progress indicators
- Optimistic UI

## EMPTY STATES

Every empty state includes:
- Illustration
- Helpful message
- Primary CTA
- Secondary CTA

Examples:
- "No projects yet. Create your first project."
- "Import from GitHub."

## ERROR STATES

Every error explains:
- What happened
- Why
- How to fix
- Retry action

## FORM UX

- Real-time validation
- Inline messages
- Never wait until submit

## SEARCH EXPERIENCE

Results appear within 200ms.

Keyboard:
- Arrow keys
- Enter
- Escape

Supports fuzzy search.

## COMMAND PALETTE

Feels like Raycast. Instant.

Searches:
- Projects
- Issues
- Docs
- People
- Repositories
- Commands
- AI Prompts

Supports:
- Recent
- Favorites
- History

## SIDEBAR

- Expanded width: 280px
- Collapsed width: 72px

Supports:
- Workspace switcher
- Favorites
- Recent pages
- Pinned projects
- Unread badges

## DASHBOARD INTERACTIONS

Widgets:
- Drag
- Resize
- Collapse
- Refresh
- Customize

Layout remembered per user.

## KANBAN UX

- Smooth drag-and-drop
- Animated placeholders
- Keyboard accessible
- Multi-select
- Bulk actions
- Quick edit inline

## DOCUMENT EDITOR UX

- Focus mode
- Distraction-free mode
- Slash commands
- Drag blocks
- Keyboard shortcuts
- Markdown shortcuts
- Floating formatting toolbar
- Block handles
- Table editing
- Code syntax highlighting
- Mermaid rendering
- Live collaboration indicators

## COMMENTS UX

- Inline
- Threaded
- Resolved
- Mentions
- Emoji
- Jump to comment
- Highlight referenced text

## AI UX

Never intrusive. AI suggestions appear as cards. User chooses when to apply.

Support:
- Insert
- Replace
- Copy
- Regenerate
- Explain

## NOTIFICATION UX

Grouped by:
- Today
- Yesterday
- Earlier

Supports:
- Read
- Archive
- Jump to related entity

## PROFILE UX

- Recent activity
- Assigned work
- Preferences
- Keyboard shortcuts
- Theme
- Connected accounts

## SETTINGS UX

Sections:
- Account
- Workspace
- Appearance
- Notifications
- GitHub
- AI
- Security
- Billing (placeholder only)
- API Keys
- Danger Zone

Never place everything on one long page.

## RESPONSIVE DESIGN

Desktop:
- Full experience

Tablet:
- Adaptive panels

Mobile:
- Bottom navigation
- Simplified editor
- Swipe gestures

## ACCESSIBILITY

- WCAG AA
- Minimum contrast
- Keyboard-first
- ARIA labels
- Focus traps
- Skip navigation
- Screen reader support

## ANIMATION SYSTEM

Use Framer Motion.

Rules:
- Duration: 150–250ms
- Easing: easeOut
- Never bounce
- Never spin unnecessarily

Animations:
- Fade
- Slide
- Scale
- Layout transitions
- Page transitions
- Drawer transitions
- Toast transitions
- Hover transitions

Respect prefers-reduced-motion.

## FRONTEND ARCHITECTURE

Use:
- Next.js App Router
- React Server Components where appropriate
- TypeScript
- Tailwind CSS
- shadcn/ui
- Framer Motion
- TanStack Query
- React Hook Form
- Zod
- Socket.IO Client
- Yjs Client
- Zustand

React Context only for truly global concerns.

Folder structure:
```
app/
components/
features/
hooks/
lib/
services/
stores/
types/
styles/
utils/
providers/
```

Feature-first organization.

Example:
```
features/
  projects/
  issues/
  documents/
  github/
  ai/
  notifications/
```

## STATE MANAGEMENT

Use:
- TanStack Query → Server state
- Zustand → Client state
- Local state → UI-only concerns

Never duplicate state.

## API LAYER

Create reusable API clients. No fetch calls scattered across components.

Support:
- Retries
- Authentication refresh
- Error normalization
- Cancellation
- Optimistic updates

## PERFORMANCE

- Code splitting
- Dynamic imports
- Virtualized lists
- Memoized expensive components
- Image optimization
- Lazy loading
- Suspense boundaries
- Avoid unnecessary re-renders

## DESIGN SYSTEM TOKENS

Create reusable design tokens for:
- Colors
- Typography
- Spacing
- Radius
- Shadows
- Animation durations
- Z-index layers
- Breakpoints

Never hardcode repeated values.

## QUALITY BAR

Every screen should look like it belongs in:
- Linear
- Vercel
- GitHub
- Notion
- Figma

Avoid generic admin templates, stock dashboards, and inconsistent spacing.

## FINAL INSTRUCTION

Build a frontend that feels fast, calm, and trustworthy. The interface should disappear behind the user's workflow. Every interaction should reinforce confidence, with smooth feedback, clear hierarchy, and thoughtful defaults. Generate production-quality components, reusable patterns, and a cohesive design system that can scale as the product grows.
