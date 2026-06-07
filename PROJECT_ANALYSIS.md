# Conscious Classroom - Project Architecture & Technical Analysis

## 📋 Project Overview
**Conscious Classroom** is a real-time student engagement monitoring application for educators. Teachers create classroom sessions and monitor student attention levels through webcam-based face tracking using privacy-preserving engagement metrics (no video sent to server).

---

## 🎨 FRONTEND STACK

### Framework & Libraries
| Category | Technology | Version | Purpose |
|----------|-----------|---------|---------|
| **UI Framework** | React | 18.3.1 | Core frontend library |
| **Routing** | Wouter | 3.3.5 | Lightweight client-side router |
| **Build Tool** | Vite | 7.3.0 | Fast build tool & dev server |
| **Styling** | Tailwind CSS | 3.4.17 | Utility-first CSS framework |
| **UI Components** | Radix UI | Various | Unstyled, accessible component library |
| **State Management** | TanStack React Query (React-Query) | 5.60.5 | Server state management & caching |
| **Real-time Communication** | Socket.IO Client | 4.8.3 | WebSocket client for live updates |
| **Animation** | Framer Motion | 11.18.2 | React animation library |
| **Form Handling** | React Hook Form | 7.55.0 | Performant form management |
| **Form Validation** | Zod | 3.24.2 | TypeScript-first schema validation |
| **Charting** | Recharts | 2.15.4 | React charting library for analytics |
| **Icons** | Lucide React | 0.453.0 | Modern icon library |
| **Type Safety** | TypeScript | 5.6.3 | Static type checking |

### UI Component Library (Radix UI Components)
- `@radix-ui/react-accordion` - Collapsible content
- `@radix-ui/react-alert-dialog` - Alert dialogs
- `@radix-ui/react-avatar` - User avatars
- `@radix-ui/react-checkbox` - Checkboxes
- `@radix-ui/react-dialog` - Modal dialogs
- `@radix-ui/react-dropdown-menu` - Dropdown menus
- `@radix-ui/react-label` - Form labels
- `@radix-ui/react-navigation-menu` - Navigation
- `@radix-ui/react-popover` - Popover tooltips
- `@radix-ui/react-progress` - Progress bars
- `@radix-ui/react-radio-group` - Radio buttons
- `@radix-ui/react-select` - Select dropdowns
- `@radix-ui/react-slider` - Sliders
- `@radix-ui/react-switch` - Toggle switches
- `@radix-ui/react-tabs` - Tabbed content
- `@radix-ui/react-toast` - Toast notifications
- `@radix-ui/react-tooltip` - Tooltips

### AI/ML Models for Face Detection
| Model | Library | Purpose | Role |
|-------|---------|---------|------|
| **FaceMesh** | @mediapipe/face_mesh (v0.4.1633559619) | 468 facial landmarks detection | **Student** - Real-time engagement tracking |
| **Camera Utils** | @mediapipe/camera_utils (v0.3.1675466862) | Webcam integration utility | **Student** - Video input processing |

### Key Dependencies
- **react-webcam** (7.2.0) - Webcam component for video capture
- **date-fns** (3.6.0) - Date manipulation utilities
- **clsx** (2.1.1) - Conditional classnames utility
- **tailwind-merge** (2.6.0) - Merge Tailwind classes
- **next-themes** (0.4.6) - Theme provider for dark/light mode
- **input-otp** (1.4.2) - OTP input component
- **embla-carousel-react** (8.6.0) - Carousel component
- **react-resizable-panels** (2.1.7) - Resizable layout panels
- **vaul** (1.1.2) - Drawer component

---

## 🖥️ BACKEND STACK

### Framework & Runtime
| Category | Technology | Version | Purpose |
|----------|-----------|---------|---------|
| **Web Framework** | Express.js | 4.21.2 | REST API server |
| **Runtime** | Node.js | 22.14.0+ | JavaScript runtime |
| **Real-time Communication** | Socket.IO | 4.8.3 | WebSocket server for live updates |
| **Database ORM** | Drizzle ORM | 0.39.3 | Type-safe database query builder |
| **Database Driver** | better-sqlite3 | 12.6.2 | SQLite database driver |
| **Database** | SQLite | - | Lightweight embedded database |
| **Session Management** | express-session | 1.18.1 | Server-side session handling |
| **Session Store** | memorystore | 1.6.7 | In-memory session store |
| **Authentication** | Passport.js | 0.7.0 | Authentication middleware |
| **Validation** | Zod | 3.24.2 | Schema validation |
| **Type Safety** | TypeScript | 5.6.3 | Static type checking |

### Database Schema
**Table: Sessions**
```sql
- id (Integer, Primary Key, Auto-increment)
- name (Text, Not Null) - Class name
- teacherId (Text, Not Null) - Teacher identifier
- isActive (Boolean, Default: true) - Session active status
- createdAt (Timestamp) - Creation timestamp
```

### Authentication Models
| Model | Type | Purpose |
|-------|------|---------|
| **TEACHER** | Role-based | Educator with session management (id, email, password, name) |
| **STUDENT** | Role-based | Student with engagement tracking (auto-generated ID) |

### Key Server Files
- `server/index.ts` - Express app initialization & HTTP server setup
- `server/routes.ts` - API routes & Socket.IO event handlers
- `server/db.ts` - Drizzle ORM database connection
- `server/storage.ts` - Database storage layer (CRUD operations)
- `server/static.ts` - Static file serving for production
- `server/vite.ts` - Vite middleware for development

---

## 🔄 SHARED CODE (Frontend & Backend)

### Shared Files
| File | Purpose |
|------|---------|
| `shared/schema.ts` | Type definitions, Zod schemas, database models |
| `shared/routes.ts` | API contract definitions, endpoint paths, response schemas |

### Shared Types & Models
```typescript
// Authentication Models
LoginRequest = { email: string; password: string }
LoginResponse = { success: boolean; teacher: { id, email, name } }

// Session Models
Session = { id, name, teacherId, isActive, createdAt }
CreateSessionRequest = { name: string }

// Engagement Models (for Student role)
EngagementData = {
  studentId: string;
  timestamp: number;
  ear: number;           // Eye Aspect Ratio (MediaPipe metric)
  gaze: 'center' | 'left' | 'right';
  headPose: 'straight' | 'tilted' | 'down';
  isEngaged: boolean;
  engagementScore?: number; // 0-100
}

StudentStatus = {
  id: string;
  name: string;
  data: EngagementData;
}
```

---

## 🎯 FRONTEND HOOKS (Custom Hooks)

### Authentication Hook
**File:** `client/src/hooks/use-auth.ts`
```typescript
export function useAuth() {
  - user: LoginResponse['teacher'] | null
  - isLoading: boolean
  - login(credentials: LoginRequest): void
  - isLoggingIn: boolean
  - logout(): void
}
```
**Used for:** Teacher login/logout, user session management, localStorage persistence

### Session Management Hook
**File:** `client/src/hooks/use-sessions.ts`
```typescript
export function useCreateSession() // Create classroom sessions
export function useSession(id: number) // Fetch session details
```
**Used for:** Dashboard session creation and retrieval

### WebSocket Hook
**File:** `client/src/hooks/use-socket.ts`
```typescript
export function useSocket() {
  - socket: Socket | null
  - connected: boolean
}
```
**Used for:** Real-time engagement data streaming between students and teacher

### Toast Notifications Hook
**File:** `client/src/hooks/use-toast.ts`
```typescript
export function useToast() {
  - toast(options): void
}
```
**Used for:** User feedback and notifications

### Mobile Detection Hook
**File:** `client/src/hooks/use-mobile.tsx`
**Used for:** Responsive design detection

---

## 📄 FRONTEND PAGES

### Page: Login
**File:** `client/src/pages/Login.tsx`
- Role: **Teacher**
- Purpose: Authenticate teacher credentials
- Features:
  - Email/Password input form
  - Demo credentials: `teacher@conscious.com` / `admin123`
  - Loading states
  - Error handling
  - Animated UI with Framer Motion

### Page: Dashboard
**File:** `client/src/pages/Dashboard.tsx`
- Role: **Teacher**
- Purpose: Monitor all active classroom sessions
- Features:
  - Create new classroom sessions
  - Real-time student engagement metrics
  - Student list with engagement status
  - Engagement score chart (Recharts)
  - Copy session join link
  - Socket.IO event listeners for live updates

### Page: Classroom
**File:** `client/src/pages/Classroom.tsx`
- Role: **Student**
- Purpose: Capture student engagement via webcam
- Features:
  - MediaPipe FaceMesh for face detection
  - Eye Aspect Ratio (EAR) calculation
  - Head pose estimation (pitch, yaw, roll)
  - Gaze direction detection (center/left/right)
  - Engagement scoring algorithm
  - Real-time metric transmission via Socket.IO
  - Webcam video preview

### Page: Not Found
**File:** `client/src/pages/not-found.tsx`
- 404 error page

---

## 🔌 API ROUTES (Backend)

### Authentication
| Method | Endpoint | Purpose | Role |
|--------|----------|---------|------|
| POST | `/api/login` | Teacher login | Teacher |

### Sessions
| Method | Endpoint | Purpose | Role |
|--------|----------|---------|------|
| POST | `/api/sessions` | Create new classroom session | Teacher |
| GET | `/api/sessions/:id` | Fetch session details | Teacher |

### Socket.IO Events

**Client → Server:**
| Event | Payload | Role | Purpose |
|-------|---------|------|---------|
| `join-session` | sessionId, userType, studentName | Both | Join a classroom session room |
| `engagement-data` | { sessionId, metrics } | Student | Send engagement metrics |

**Server → Client:**
| Event | Payload | Role | Purpose |
|--------|---------|------|---------|
| `class-update` | { totalStudents, engagedCount, students } | Teacher | Broadcast class engagement stats |
| `student-disconnected` | { studentId } | Teacher | Notify when student leaves |

---

## 🏗️ PROJECT ARCHITECTURE

### Directory Structure
```
root/
├── client/                    # Frontend (React + Vite)
│   └── src/
│       ├── pages/            # React pages (Login, Dashboard, Classroom)
│       ├── components/       # Reusable components
│       │   ├── layout/       # Layout components (Navbar)
│       │   └── ui/           # UI component library (Radix UI)
│       ├── hooks/            # Custom React hooks
│       ├── lib/              # Utilities (queryClient, utils)
│       └── App.tsx           # Router setup
├── server/                    # Backend (Express + Socket.IO)
│   ├── index.ts              # Server initialization
│   ├── routes.ts             # API routes & Socket events
│   ├── db.ts                 # Database connection (Drizzle)
│   ├── storage.ts            # Database layer
│   ├── static.ts             # Static file serving
│   └── vite.ts               # Vite dev middleware
├── shared/                    # Shared code
│   ├── schema.ts             # Type definitions & Zod schemas
│   └── routes.ts             # API contract definitions
├── script/                    # Build scripts
└── scripts/                   # Database initialization
```

### Build System
- **Development:** Vite dev server with hot module replacement
- **Production:** 
  - Build command: `npm run build` → `tsx script/build.ts`
  - Start command: `npm start` → Node.js production server
  - Output: `dist/index.cjs` (backend) + `dist/public/` (frontend)

### Environment Variables
```
DATABASE_URL=sqlite:./classroom.db
NODE_ENV=development
```

---

## 📊 DATA FLOW

### Teacher Role Flow
1. **Login** → POST `/api/login` → Token stored in localStorage
2. **View Dashboard** → TanStack Query fetches sessions
3. **Create Session** → POST `/api/sessions` → Socket.IO room created
4. **Join Session** → Socket.IO `join-session` event
5. **Monitor Students** → Listen to `class-update` events
6. **View Analytics** → Recharts displays engagement metrics

### Student Role Flow
1. **Join Session** → URL with sessionId parameter
2. **Grant Camera Permission** → Webcam access via react-webcam
3. **Start Face Detection** → MediaPipe FaceMesh processes video
4. **Calculate Metrics** → EAR, head pose, gaze detection
5. **Send Data** → Socket.IO `engagement-data` event
6. **Broadcast Update** → Server sends `class-update` to teacher

---

## 🔐 Authentication & Security

### Authentication Model
- **Type:** Session-based authentication
- **Storage:** localStorage for client-side persistence
- **Backend:** Express-session with memory store
- **Password:** Hardcoded for demo (should use bcrypt in production)

### Roles & Access Control
- **Teacher**: Can create/manage sessions, view all student analytics
- **Student**: Can join sessions, send engagement metrics (no API access)
- **Access Control:** Protected routes check auth via `useAuth()` hook

---

## 🚀 Development Commands

| Command | Purpose |
|---------|---------|
| `npm install` | Install dependencies |
| `npm run dev` | Start development server (Express + Vite) |
| `npm run build` | Build for production |
| `npm start` | Start production server |
| `npm run check` | TypeScript type checking |
| `npm run db:push` | Push database schema changes (Drizzle) |

---

## 📦 Key Dependencies Summary

### Frontend Key Packages
- **UI/UX**: React, Framer Motion, Radix UI
- **State**: TanStack Query, Socket.IO Client
- **Forms**: React Hook Form, Zod
- **Styling**: Tailwind CSS, Lucide Icons
- **Real-time**: Socket.IO, Webcam
- **AI/ML**: MediaPipe FaceMesh

### Backend Key Packages
- **Server**: Express, Socket.IO
- **Database**: Drizzle ORM, better-sqlite3
- **Auth**: Passport.js, express-session
- **Validation**: Zod

### Development Tools
- **Build**: Vite, esbuild, TypeScript, tsx
- **Database**: Drizzle Kit
- **Styling**: Tailwind CSS (with postcss)

---

## 🎓 Models by Role

### For **Teacher** Role
1. **LoginResponse** - Authentication model
2. **Session** - Classroom session management
3. **StudentStatus** - Student engagement display
4. **EngagementData** - Aggregated metrics from students

### For **Student** Role
1. **EngagementData** - Real-time metrics (EAR, gaze, head pose, engagement score)
2. **FaceMesh (MediaPipe)** - Face detection model
3. **Camera Input** - Webcam video processing

### Shared Models
- **LoginRequest** - Login credentials
- **CreateSessionRequest** - Session creation payload
- **StudentStatus** - Combined student data

---

## 💡 Key Features

✅ Real-time face detection using MediaPipe  
✅ Eye openness tracking (Eye Aspect Ratio)  
✅ Head pose estimation (pitch, yaw, roll)  
✅ Gaze direction detection  
✅ Engagement scoring algorithm  
✅ Live WebSocket communication  
✅ Teacher dashboard with analytics  
✅ Privacy-first (no video stored on server)  
✅ Session-based authentication  
✅ Type-safe full-stack TypeScript  
✅ Responsive UI with Tailwind CSS  

---

**Generated:** January 19, 2026  
**Project:** Conscious Classroom v1.0.0
