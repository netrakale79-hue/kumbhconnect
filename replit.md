# KumbhConnect

## Overview

KumbhConnect is a mobile-first pilgrim assistance application for Kumbh Mela, one of the largest religious gatherings in the world. The app provides pilgrims with essential information including sacred locations (ghats, temples), event schedules, emergency contacts, and an AI-powered chat assistant. The application prioritizes offline resilience, accessibility, and bilingual support (English/Hindi).

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Styling**: Tailwind CSS with shadcn/ui component library (New York style variant)
- **State Management**: TanStack React Query for server state, React useState for local state
- **Build Tool**: Vite with custom plugins for Replit integration
- **Design System**: Material Design 3 principles adapted for cultural sensitivity
- **Fonts**: Noto Sans (Latin) and Noto Sans Devanagari (Hindi) for multi-language support

### Backend Architecture
- **Runtime**: Node.js with Express
- **Language**: TypeScript with ESM modules
- **API Pattern**: RESTful endpoints under `/api/*` prefix
- **AI Integration**: OpenAI GPT for the pilgrim assistant chatbot
- **Static Data**: Local JSON files serve as primary data sources for offline-friendly approach

### Screen-Based Navigation
The app uses a simple screen-based navigation pattern (not React Router):
- Home, Locations, Schedule, Chat, Emergency screens
- Bottom navigation bar with 5 main sections
- Language selector as floating action button

### Data Management
- Static JSON files in `client/src/data/` for locations, events, emergency contacts
- In-memory storage (`MemStorage`) for user data (designed for future database migration)
- Drizzle ORM configured for PostgreSQL when database is provisioned
- Schema definitions in `shared/schema.ts` using Zod for validation

### Offline-First Design
- Clear visual indicators for connectivity status (`OfflineBanner` component)
- Cached data display when offline
- Local JSON data sources reduce API dependency
- Last-updated timestamps on all dynamic content

### Internationalization
- Bilingual support: English (`en`) and Hindi (`hi`)
- Language preference persisted to localStorage
- All UI strings have Hindi translations
- Devanagari font support included

## External Dependencies

### AI Services
- **OpenAI API**: Powers the AI chat assistant for pilgrim queries (requires `OPENAI_API_KEY` environment variable)

### Database
- **PostgreSQL**: Configured via Drizzle ORM (requires `DATABASE_URL` environment variable when provisioned)
- **Drizzle Kit**: Database migration tool (`npm run db:push`)

### Frontend Libraries
- **Radix UI**: Accessible component primitives (dialogs, menus, forms)
- **TanStack Query**: Data fetching and caching
- **Embla Carousel**: Touch-friendly carousels
- **class-variance-authority**: Component variant styling

### Development Tools
- **Vite**: Development server with HMR
- **esbuild**: Production bundling for server
- **tsx**: TypeScript execution for development