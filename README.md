# BugTrack Central

> The command center for your side-projects.

BugTrack Central is a multi-tenant issue management dashboard built for developers who maintain multiple applications. It provides a unified interface to track bugs, manage priorities, and organize workflows across distinct projects without the overhead of enterprise tools.

## Tech Stack

*   **Framework:** TanStack Start (React Server Components + SSR)
*   **Routing:** TanStack Router
*   **Database:** SQLite (via Better-SQLite3)
*   **ORM:** Drizzle ORM
*   **Styling:** Tailwind CSS
*   **Validation:** Zod

## Features

*   **Multi-Project Support:** Create isolated workspaces for every app you build.
*   **Global Dashboard:** See high-priority issues from all projects in one view.
*   **Real-time Updates:** Server Functions ensure data is always fresh.
*   **Priority Management:** Color-coded priority levels to focus on what matters.
*   **Instant Filtering:** URL-based state management for shareable views.

## Getting Started

1.  **Clone the repository**
    ```bash
    git clone <repo-url>
    cd bugtrack-central
    ```

2.  **Install dependencies**
    ```bash
    npm install
    ```

3.  **Setup Database**
    ```bash
    npm run db:push
    ```

4.  **Run the development server**
    ```bash
    npm run dev
    ```

## Documentation

*   [TASKLIST.md](./TASKLIST.md) - Detailed breakdown of development tasks.
*   [LEARNINGS.md](./LEARNINGS.md) - Context and architectural decisions recorded during development.
*   [.dev0/RULES.md](./.dev0/RULES.md) - AI coding agent rules and guidelines.