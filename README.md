# AI Learning Assistant

AI Learning Assistant is a full-stack study app for uploading documents, generating flashcards and quizzes, chatting with AI about content, and tracking learning progress.

## Tech Stack

- Backend: Node.js, Express, MongoDB, Mongoose
- Frontend: React, Vite, React Router, TanStack Query, Zustand, Tailwind CSS
- AI and document processing: Google Gemini, PDF parsing, Multer file uploads

## Project Structure

The repository is split into two apps:

- `backend/` for the API server, database models, auth, document handling, flashcards, quizzes, and AI features
- `frontend/` for the React UI, pages, shared components, hooks, services, and routing

## Backend Overview

The backend currently contains:

- 5 routers
- 5 controllers
- 5 models
- 2 middleware files
- 3 utility modules

### API Groups and Endpoints

There are 25 backend API endpoints across 5 route groups:

#### Auth API

Base path: `/api/auth`

- `POST /register`
- `POST /login`
- `GET /getprofile`
- `PUT /updateprofile`
- `POST /changepassword`

#### Document API

Base path: `/api/document`

- `POST /upload`
- `GET /getdocuments`
- `GET /:id`
- `DELETE /:id`

#### Flashcard API

Base path: `/api/flashcards`

- `GET /`
- `GET /:documentId`
- `POST /:cardId/review`
- `PUT /:cardId/star`
- `DELETE /:Id`

#### Quiz API

Base path: `/api/quizes`

- `GET /:documentId`
- `GET /quiz/:quizId`
- `POST /:id/submit`
- `GET /:id/results`
- `DELETE /:id`

#### AI API

Base path: `/api/aiRoutes`

- `POST /generate-flashcards`
- `POST /generate-quiz`
- `POST /generate-summary`
- `POST /chat`
- `POST /explain-concept`
- `GET /chat-history/:documentId`

## Frontend Overview

The frontend currently contains:

- 16 reusable components
- 12 page screens
- 5 service modules
- 7 custom hooks
- 1 router file
- 1 auth context

### Reusable Components

The shared UI and feature components are organized into these areas:

- `auth/` for protected routing
- `forms/` for login, register, and document upload forms
- `layout/` for the app shell
- `loaders/` for loading states and skeletons
- `shared/` for page header, empty/error states, brand mark, and route error boundary
- `ui/` for generic button, card, input, and modal components

### Pages

The current page set includes:

- Landing and not found pages
- Authentication pages for login and register
- Dashboard page
- Document list and document details pages
- Flashcard list and flashcard study pages
- Quiz take and quiz result pages
- Profile page

## Running The Project

### Backend

```bash
cd backend
npm install
npm run dev
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

## Notes

- Uploaded documents are stored under `backend/uploads/documents/`
- The app uses JWT-based authentication
- AI features depend on a configured Gemini API key in the backend environment

If you want, I can also add a more detailed `API_REFERENCE.md` with every request and response shape.
