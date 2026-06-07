# ConsciousClassroom

## Overview

ConsciousClassroom is a real-time student engagement monitoring application for educators. Teachers can create classroom sessions and monitor student attention levels through webcam-based face tracking. The system uses MediaPipe FaceMesh for local video processing on student devices, sending only engagement metrics (not video) to the server via WebSockets for privacy-preserving attention analytics.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter (lightweight alternative to React Router)
- **State Management**: TanStack React Query for server state
- **UI Components**: shadcn/ui component library with Radix primitives
- **Styling**: Tailwind CSS with custom design tokens defined in CSS variables
- **Animations**: Framer Motion for UI transitions
- **Charts**: Recharts for engagement visualization

### Backend Architecture
- **Runtime**: Node.js with Express
- **Build Tool**: Vite for frontend, esbuild for server bundling
- **Real-time Communication**: Socket.IO for bidirectional teacher-student data flow
- **API Pattern**: RESTful endpoints with Zod schema validation
- **Development**: Hot module replacement via Vite dev server

### Data Flow
1. Students join sessions via shareable link and enable webcam
2. MediaPipe FaceMesh processes video locally in browser (privacy-first)
3. Engagement metrics (eye aspect ratio, gaze direction, head pose) sent via Socket.IO
4. Server aggregates and broadcasts stats to teacher dashboard in real-time

### Authentication
- Simple hardcoded teacher credentials for demo purposes (teacher@conscious.com / admin123)
- Client-side auth state persisted in localStorage
- No password hashing (demo only - not production-ready)

### Project Structure
```
client/          # React frontend application
  src/
    components/  # UI components (shadcn/ui)
    hooks/       # Custom React hooks (auth, socket, sessions)
    pages/       # Route components (Login, Dashboard, Classroom)
    lib/         # Utilities (queryClient, cn helper)
server/          # Express backend
  routes.ts      # API endpoints and Socket.IO handlers
  storage.ts     # Database operations
  db.ts          # Drizzle ORM connection
shared/          # Shared code between client/server
  schema.ts      # Database schema and TypeScript types
  routes.ts      # API contract definitions
```

## External Dependencies

### Database
- **PostgreSQL**: Primary data store via `DATABASE_URL` environment variable
- **Drizzle ORM**: Type-safe database queries with `drizzle-kit` for migrations
- **connect-pg-simple**: Session storage (though not actively used with current auth)

### Face Tracking (Client-side)
- **@mediapipe/face_mesh**: ML-based facial landmark detection
- **@mediapipe/camera_utils**: Webcam integration utilities
- **react-webcam**: React wrapper for browser webcam API

### Real-time Communication
- **Socket.IO**: WebSocket library for live engagement updates between students and teacher dashboard

### UI Framework
- **Radix UI**: Accessible, unstyled component primitives
- **shadcn/ui**: Pre-built component collection (configured via components.json)
- **Tailwind CSS**: Utility-first styling
- **class-variance-authority**: Component variant management