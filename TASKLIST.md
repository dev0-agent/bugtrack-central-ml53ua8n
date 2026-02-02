# Task List

This file shows the current progress of all tasks in this project.
It is automatically updated by dev0 as tasks are completed.

---

## Phase 1

- [ ] ⏳ **Project Initialization & Configuration**
  Initialize a new TanStack Start application. Configure Tailwind CSS for styling. Set up the basic directory structure for routes, components, and server functions. Ensure the dev server runs correctly.

- [ ] ⏳ **Database Schema & ORM Setup**
  Install Drizzle ORM and Better-SQLite3. Define the database schema with two main tables: 'projects' (id, name, description, color) and 'tickets' (id, projectId, title, description, status, priority, createdAt). Run the initial migration to create the local SQLite database.

- [ ] ⏳ **App Layout & Navigation**
  Create the main application shell using TanStack Router's root layout. Implement a Sidebar navigation that lists 'Dashboard' and dynamically lists available 'Projects'. Include a responsive mobile toggle.

## Phase 2

- [ ] ⏳ **Project CRUD Operations**
  Implement Server Functions for creating, updating, and deleting Projects. Create a 'Projects' management page with a form to add new apps to track. Use TanStack Query/Loaders to fetch the project list.

- [ ] ⏳ **Ticket Creation Flow**
  Create a reusable 'Add Ticket' modal or page. It should accept title, description, priority (Low/Medium/High), and link to a specific Project. Implement the Server Function to insert this into the DB.

- [ ] ⏳ **Project Board View**
  Build the detailed view for a single Project. Display tickets grouped by status (Open, In Progress, Done). Implement the loader to fetch tickets filtered by the project ID in the URL params.

- [ ] ⏳ **Ticket Status & Priority Updates**
  Implement the logic to update a ticket's status and priority. Create UI controls (dropdowns or simple buttons) on the ticket card to change these values. Wire them to a Server Function that performs the update and invalidates the route cache.

## Phase 3

- [ ] ⏳ **Global Dashboard View**
  Implement the 'Home' dashboard that aggregates tickets from ALL projects. Filter to show only 'High Priority' or 'In Progress' items to give the user an immediate overview of what needs attention.

- [ ] ⏳ **Ticket Filtering & Sorting**
  Add client-side filtering to the Project Board view. Allow sorting by Date Created (asc/desc) and Priority. Store filter state in the URL search params using TanStack Router.

## Phase 4

- [ ] ⏳ **UI Polish & Visual Hierarchy**
  Apply distinct color coding for Priorities (Red=High, Yellow=Med, Blue=Low) and Statuses. Improve the typography and spacing of the ticket cards. Add empty states for projects with no tickets.

- [ ] ⏳ **Error Handling & Validation**
  Add Zod validation to all Server Functions. Implement error boundaries in the UI to gracefully handle database errors or missing routes. Add loading skeletons for data fetching states.

---

_Last updated by dev0 automation_
