# 360° Garden Studio

## Overview

360° Garden Studio is an immersive web application that allows users to upload panoramic garden images and automatically detect plants using AI-powered computer vision. The application renders detected plants as interactive 3D markers in a 360° spherical environment, enabling users to visualize, edit, and manage plant data in an engaging way.

The system integrates YOLOv11 plant detection through Roboflow's API, combines it with a React-based frontend featuring Three.js 3D rendering, and provides a FastAPI-inspired Express backend for processing and storage.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework**: React 18 with TypeScript, bundled via Vite for fast development and optimized production builds.

**UI Component System**: Shadcn/ui component library based on Radix UI primitives, styled with TailwindCSS. The design system follows a nature-inspired "glassmorphism" aesthetic with garden-toned color palettes optimized for overlaying on 3D content without visual interference.

**3D Rendering Engine**: 
- **react-three-fiber**: React renderer for Three.js, providing declarative 3D scene composition
- **@react-three/drei**: Helper components for common 3D patterns (OrbitControls, Html overlays)
- **Rendering Strategy**: Full-viewport canvas with equirectangular panoramic images mapped to sphere geometry. Plant markers positioned using spherical coordinates (yaw/pitch angles) converted to 3D Cartesian positions.

**State Management**: 
- **@tanstack/react-query**: Server state management for API calls, caching, and synchronization
- **Local React State**: Component-level state for UI interactions, 3D camera controls, and real-time marker manipulation

**File Upload**: react-dropzone for drag-and-drop panoramic image uploads with validation for JPG/PNG formats up to 10MB.

**Routing**: Wouter for lightweight client-side routing (currently single-page with 404 fallback).

### Backend Architecture

**Server Framework**: Express.js with TypeScript running on Node.js, configured for ESM modules.

**API Design**: RESTful endpoints following these patterns:
- `POST /api/detect-plants`: Accepts multipart form-data with panoramic images, processes through Roboflow, returns plant detections with coordinates
- `GET /api/plants`: Retrieves all detected plants
- Plant CRUD operations for updating, deleting, and managing plant markers

**File Processing**:
- **Multer**: Middleware for handling multipart/form-data uploads
- **Storage**: Uploaded images saved to local filesystem in `uploads/` directory
- **Validation**: File type filtering (jpeg/jpg/png only), size limits enforced

**Image Processing & AI Detection**:
- **Roboflow Integration**: Base64-encoded images sent to Roboflow's workflow API
- **Workflow ID**: `detect-count-and-visualize` using YOLOv11 model
- **Coordinate Transformation**: 2D bounding box coordinates (x, y, width, height) converted to spherical coordinates (yaw, pitch) for 3D positioning
- **Fallback**: Demo plant data generation when API key not configured

**Data Storage**:
- **Current**: In-memory storage via `MemStorage` class using JavaScript Maps
- **Schema**: Drizzle ORM configured with PostgreSQL dialect, though not yet connected to live database
- **Data Models**:
  - **Plant**: id, name, confidence, x/y pixel coordinates, yaw/pitch spherical angles
  - **Scene**: id, imageUrl, plants array, createdAt timestamp

**Development Tools**:
- Vite development server in middleware mode for HMR
- Custom logging middleware for API request tracking
- Replit-specific plugins for runtime error overlay and dev tooling

### Design System

**Typography**: Inter font family (Google Fonts) with weights 400, 500, 600, 700 for hierarchical text presentation.

**Color Palette**: Garden-inspired with primary green (`hsl(142 76% 36%)`) and nature-toned accents. Light/dark mode support via CSS custom properties with separate semantic color tokens for backgrounds, foregrounds, borders, and interactive states.

**Component Patterns**:
- **Glassmorphism Cards**: Semi-transparent panels (`glass-strong` utility class) with backdrop blur for floating UI over 3D canvas
- **Interactive Controls**: Orbit camera controls, draggable 3D markers with hover states
- **Sidebar Panel**: Right-sliding detail view for editing plant information (inline text inputs, coordinate displays, action buttons)

**Responsive Strategy**: Mobile-responsive with breakpoint detection via `useIsMobile` hook. VR preview capability mentioned in design guidelines.

## External Dependencies

### Third-Party APIs

**Roboflow Computer Vision API**:
- **Purpose**: AI-powered plant detection in panoramic images
- **Model**: YOLOv11 trained for plant identification
- **Workspace**: `hiteshsurya-9dxmp`
- **Workflow**: `detect-count-and-visualize`
- **Authentication**: API key via `ROBOFLOW_API_KEY` environment variable
- **Request Format**: Base64-encoded images via x-www-form-urlencoded POST
- **Response**: JSON with predictions array containing class, confidence, bounding boxes

### Database

**Drizzle ORM** configured for PostgreSQL (via `@neondatabase/serverless` driver):
- **Connection**: `DATABASE_URL` environment variable required
- **Migrations**: Output to `./migrations` directory
- **Schema**: Defined in `shared/schema.ts`
- **Note**: Currently using in-memory storage; database integration prepared but not active

### UI Libraries

**Radix UI Primitives**: Accessible, unstyled component primitives for dialogs, dropdowns, tooltips, switches, tabs, accordions, navigation menus, and form controls.

**Shadcn/ui**: Pre-styled component system built on Radix UI, customized with Tailwind utilities and nature-inspired theme tokens.

### 3D Graphics

**Three.js Ecosystem**:
- **Three.js**: Core WebGL rendering library
- **react-three-fiber**: React reconciler for Three.js
- **@react-three/drei**: Utility components (OrbitControls, Html, etc.)

### Development Tools

**Build Tools**:
- Vite for frontend bundling and development
- esbuild for backend bundling
- PostCSS with TailwindCSS and Autoprefixer

**Type Safety**:
- TypeScript with strict mode
- Zod for runtime schema validation on shared types

**Code Quality**:
- Path aliases configured for clean imports (`@/`, `@shared/`, `@assets/`)
- ESM module system throughout