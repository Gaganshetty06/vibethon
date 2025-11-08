# SkyEcoNet - The Carbon-Neutral Internet

## Overview

SkyEcoNet is an interactive web prototype demonstrating an AI-driven, solar-powered satellite internet system. The application simulates sustainable connectivity through a cinematic, futuristic interface that showcases real-time network metrics, AI-assisted optimization, and carbon savings tracking. Built as a full-stack demonstration, it combines educational storytelling with immersive visualizations to illustrate how eco-friendly internet infrastructure could function.

The prototype features a splash page with orbital animations, a comprehensive dashboard displaying satellite coverage and connection metrics, an AI assistant with personality-driven responses, network simulation capabilities, analytics tracking, and a guided demo mode that walks users through the system's capabilities.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework**: React 18 with TypeScript, using Vite as the build tool for fast development and optimized production builds.

**Routing**: Wouter provides lightweight client-side routing without the overhead of React Router. The application supports six main routes: splash page, dashboard, AI assistant, network simulation, analytics, and demo mode.

**UI Component Library**: Radix UI primitives provide accessible, unstyled components that are then styled with Tailwind CSS. The shadcn/ui pattern is used throughout, with components located in `client/src/components/ui/`. This approach balances accessibility, customization, and development speed.

**Styling System**: Tailwind CSS with a custom design system defined in `tailwind.config.ts`. The theme uses CSS custom properties for colors, enabling light/dark mode support. A glassmorphism aesthetic with neon accents creates the futuristic space-tech visual language detailed in `design_guidelines.md`.

**Animation**: Framer Motion handles all animations and transitions, from orbital satellite movements to UI state changes. Canvas Confetti provides celebration effects for demo milestones.

**Data Visualization**: Recharts renders charts and graphs for analytics. Custom components (EcoGauge, GlobeVisualization) provide specialized visualizations for metrics like CO₂ savings and satellite positions.

**State Management**: TanStack Query (React Query) manages server state, data fetching, and caching. The query client is configured with infinite stale time and disabled auto-refetching, suitable for the prototype's mock data approach. Local component state uses React hooks.

### Backend Architecture

**Server Framework**: Express.js serves both the API endpoints and the Vite development server in development mode. In production, it serves pre-built static assets.

**Development Setup**: The Vite dev server runs in middleware mode, providing hot module replacement and instant feedback during development. Custom logging middleware tracks API requests with timing information.

**API Design**: RESTful endpoints simulate satellite connectivity, coverage data, AI interactions, and analytics. Routes are defined in `server/routes.ts`:
- `/api/connect` - Connection metrics and user profile initialization
- `/api/coverage` - Geographic coverage data lookup
- `/api/ai/respond` - AI assistant message processing
- `/api/user/profile` - User profile management
- `/api/eco-stats` - Environmental impact statistics
- `/api/analytics/history` - Historical metrics data

**Data Storage**: In-memory storage (`MemStorage` class) simulates a database for the prototype. User profiles, AI messages, and event logs persist only during runtime. This approach eliminates external dependencies while maintaining realistic data structures defined in `shared/schema.ts`.

**AI Engine**: A local JavaScript engine (`server/utils/aiEngine.ts`) processes user messages, detects intents, and generates contextual responses. It references `server/data/ai_responses.json` for response templates organized by intent (optimize, coverage, carbon, solar). The engine supports humor level adjustments and variable interpolation for personalized interactions.

**Schema Validation**: Zod schemas in `shared/schema.ts` provide runtime type validation and TypeScript types for data structures shared between client and server. This ensures type safety across the full stack.

### Design System

**Typography**: 
- Inter for body text, UI elements, and data displays
- Space Grotesk for headlines and section titles
- Space Mono for monospaced elements

**Visual Treatment**: Glassmorphism cards with backdrop blur effects, rounded corners (2xl radius), and subtle borders with glow effects. Neon green and electric blue gradients create the eco-tech aesthetic.

**Component Patterns**: Reusable components encapsulate common UI patterns (MetricCard, EcoGauge, ChatBubble, AIOrb, GlobeVisualization). Each component accepts props for customization while maintaining visual consistency.

**Responsive Design**: Mobile-first approach with Tailwind's responsive utilities. Dashboard transitions from side-by-side layout to vertical stacking on smaller screens. The `useIsMobile` hook provides JavaScript-based responsive behavior when CSS alone is insufficient.

### Build and Deployment

**Development**: `npm run dev` starts the Express server with Vite middleware, enabling hot reload for both client and server code.

**Production Build**: `npm run build` compiles the client with Vite and bundles the server with esbuild. The output includes static assets in `dist/public` and a Node.js server bundle in `dist/`.

**Type Checking**: TypeScript strict mode with path aliases (`@/` for client, `@shared/` for shared code, `@assets/` for attached assets). The `npm run check` command runs type checking without emitting files.

## External Dependencies

### UI and Interaction Libraries

- **@radix-ui/***: Collection of accessible, unstyled UI primitives (accordion, dialog, dropdown, popover, slider, switch, tabs, toast, tooltip, etc.)
- **framer-motion**: Animation library for transitions, gestures, and motion effects
- **canvas-confetti**: Celebration effects and particle animations
- **cmdk**: Command palette interface component
- **react-day-picker**: Calendar and date picker functionality
- **embla-carousel-react**: Touch-enabled carousel component
- **input-otp**: One-time password input component

### Data and Form Management

- **@tanstack/react-query**: Server state management, caching, and data synchronization
- **react-hook-form**: Form state management and validation
- **@hookform/resolvers**: Integration between react-hook-form and validation libraries
- **zod**: Schema validation and TypeScript type generation

### Styling and Utilities

- **tailwindcss**: Utility-first CSS framework
- **class-variance-authority**: Type-safe variant API for components
- **clsx**: Conditional className utility
- **tailwind-merge**: Merge Tailwind classes without conflicts
- **date-fns**: Date manipulation and formatting

### Data Visualization

- **recharts**: Composable charting library built on D3

### Database and ORM (Configured but Optional)

- **drizzle-orm**: TypeScript ORM for SQL databases
- **drizzle-kit**: Migration tool and CLI for Drizzle
- **@neondatabase/serverless**: Serverless PostgreSQL driver for Neon
- **connect-pg-simple**: PostgreSQL session store (if sessions are added)

Note: The application currently uses in-memory storage, but Drizzle ORM is configured in `drizzle.config.ts` and schema is defined in `shared/schema.ts`, allowing for easy PostgreSQL integration if needed.

### Development Tools

- **vite**: Build tool and dev server
- **@vitejs/plugin-react**: Vite plugin for React support
- **@replit/vite-plugin-***: Replit-specific development enhancements (runtime error overlay, cartographer, dev banner)
- **typescript**: Type checking and compilation
- **tsx**: TypeScript execution for development server
- **esbuild**: JavaScript bundler for production server build
- **wouter**: Lightweight routing library

### Fonts

- **Inter**: Body text and UI elements (loaded from Google Fonts)
- **Space Grotesk**: Display font for headlines (loaded from Google Fonts)
- **Space Mono**: Monospace font (loaded from Google Fonts)