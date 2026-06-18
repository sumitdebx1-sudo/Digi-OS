# DigiOS — Complete Business Operating System

DigiOS is a premium, macOS-inspired Business Operating System designed for solo builders, freelancers, developers, designers, agencies, and startups. It consolidates task tracking, team chat, CRM client lists, meeting calendars, file vaults, and AI-powered templates into a unified glassmorphic console.

---

## 🎨 Design Philosophy & Aesthetics

DigiOS is built with **dark glassmorphism** as a core visual theme, evoking the clean lines and frosted transparency of modern Apple interfaces:
- **Luminous Gradients**: Accent lines using Violet (`#7C3AED`) and Cyan (`#06B6D4`) gradients.
- **Glass Surfaces**: Micro-bordered containers (`rgba(255,255,255,0.04)`) with high-blur backdrops.
- **Micro-Animations**: Hover translation lifts, glowing keyframe pulses, and typewriter content streams.
- **Responsive Layout**: Native flex and grid queries tailoring dashboard viewports down to tablet and mobile widths.
- **Dual Themes**: Supports instant global switching between Apple dark-mode glass and soft-gray light-mode canvas.

---

## 🚀 Key Modules & Capabilities

1. **Dashboard Console (`/dashboard`)**
   - 6 dynamic KPI stat cards (Revenue, Projects, Active Tasks, Hours Logged, Client Value, Invoice Status).
   - High-fidelity canvas-drawn revenue charts (smooth Bezier curve grids).
   - Real-time activity tickers and upcoming calendar scheduler alerts.

2. **Project Center (`/projects` & `/projects/[id]`)**
   - Toggleable grid and list cards showing deadlines, progress percentages, and task counts.
   - Comprehensive project detail tabs: Overview, Tasks list, Member lists, File attachments, and Project logs.

3. **Task Planner (`/tasks`)**
   - Native HTML5 draggable Kanban Board columns (Todo, In Progress, Review, Done).
   - Custom checklists with dynamic completion trackers.

4. **Team Matrix (`/team`)**
   - Profile badge registers detailing active channels.
   - Interactive Role Permissions Matrix (view, edit, delete configs per role).

5. **Slack-like Chat (`/chat`)**
   - Threaded channels and direct messaging menus.
   - Live simulated message dispatch feeds with keybind controls.

6. **CRM Portal (`/crm`)**
   - Client value records, invoice statuses, and sliding details drawer panels.

7. **File Vault (`/files`)**
   - Responsive folders and upload zone drag-drops filtering specific file lists.

8. **AI Assistant (`/ai-assistant`)**
   - Quick-select prompt templates for copywriters, consultants, and developers.
   - Typewriter animation simulating AI content compilation streaming.

9. **Global Shortcuts**
   - **`Ctrl + B`**: Collapses/expands the navigation sidebar instantly.
   - **`Ctrl + K`**: Launches the global Command Search Palette for keyboard navigation.

10. **Programmatic SEO Suite**
    - High-performance `SEOPageTemplate` driving customized audience endpoints for:
      - Freelancers (`/project-management-for-freelancers`)
      - Designers (`/project-management-for-designers`)
      - Developers (`/project-management-for-developers`)
      - Startups (`/project-management-for-startups`)
      - Agencies (`/project-management-for-agencies`)
      - Consultants (`/project-management-for-consultants`)
      - Creators (`/project-management-for-creators`)

---

## 📂 Project Structure

```
soloprenure/
├── app/
│   ├── layout.js              # Fonts, Metadata, Schema.org LD-JSON
│   ├── page.js                # Core landing page
│   ├── globals.css            # Global CSS tokens, custom scrollbars, animations, light theme
│   ├── dashboard/page.js      # Control Center
│   ├── projects/              # Projects list & subtabs
│   ├── tasks/page.js          # Draggable Kanban
│   ├── team/page.js           # Roles Matrix
│   ├── chat/page.js           # Messages thread
│   ├── meetings/page.js       # Schedulers
│   ├── crm/page.js            # CRM client tabs
│   ├── files/page.js          # Vault folders
│   ├── ai-assistant/page.js   # Typewriter AI Chat
│   ├── pricing/page.js        # Matrix tables
│   ├── contact/page.js        # Contact forms
│   └── [seo programmatic directories]/
├── components/
│   ├── layout/
│   │   ├── Sidebar.js         # Navigation panel
│   │   ├── Topbar.js          # Shortcuts, theme toggle, search box
│   │   ├── CommandPalette.js  # Ctrl+K modal
│   │   └── NotificationPanel.js
│   └── SEOPageTemplate.js     # Programmatic template wrapper
├── lib/
│   ├── data.js                # Integrated mock data
│   └── utils.js               # Formatting helper functions
└── public/
    ├── robots.txt             # Crawler policies
    └── sitemap.xml            # Sitemap indexes
```

---

## 🛠️ Installation & Setup

1. **Clone and Navigate**:
   ```bash
   cd soloprenure
   ```

2. **Install Dependencies**:
   ```bash
   npm install
   ```

3. **Start Development Preview**:
   ```bash
   npm run dev
   ```
   Open **[http://localhost:3000](http://localhost:3000)** in your browser.

4. **Production Build**:
   ```bash
   npm run build
   npm run start
   ```
