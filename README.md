# AbleSpace Full Stack Developer Assessment

A submission-ready Task Management System built for the AbleSpace technical assessment. The assessment asks for a Next.js frontend, Tailwind CSS, a NestJS backend, persistent theme support, guest login, reusable components, validation, responsive design, a public GitHub repository, a live deployment and a Part 2 product-understanding submission.

## Stack
- Frontend: Next.js App Router, React, TypeScript, Tailwind CSS
- Backend: NestJS, TypeScript
- Database: SQLite via better-sqlite3
- UI icons: Lucide React

## Features
- Guest login entry
- Responsive Kanban board
- Create/edit/delete tasks
- Native HTML drag-and-drop between columns
- Search and status filtering
- Task priority, assignee and due date
- Light/dark theme with localStorage persistence
- REST API with class-validator DTOs
- SQLite persistence with seed data
- Loading and error states

## Run locally
Prerequisite: Node.js 20+.

Terminal 1:
```bash
cd backend
npm install
npm run start:dev
```

Terminal 2:
```bash
cd frontend
npm install
npm run dev
```

Frontend: http://localhost:3000
Backend: http://localhost:3001

Optional frontend env:
```text
NEXT_PUBLIC_API_URL=http://localhost:3001
```

## API
- GET /tasks?q=&status=
- GET /tasks/:id
- POST /tasks
- PATCH /tasks/:id
- DELETE /tasks/:id

## Deployment
Deploy the backend to Render/Railway and set its public URL. Deploy the frontend to Vercel and add `NEXT_PUBLIC_API_URL=<backend-url>`. Verify CRUD operations on the deployed site before submission.

## Part 2
See `part-2-submission/README.md`. Add screenshots/annotations from the AbleSpace Caseload > Take Data workflow before submitting.

## Figma fidelity note
The exact Figma link is referenced in the provided assessment. Compare the live implementation with that design before the final submission and adjust exact typography, spacing, icons, colors and illustrations as required.
