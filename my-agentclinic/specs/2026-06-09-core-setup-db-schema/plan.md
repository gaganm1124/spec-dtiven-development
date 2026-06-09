# Implementation Plan: Core Setup & Database Schema Design

This plan outlines the task groups required to implement the core Next.js workspace structure, database schema, and mock data seeding.

## Task Group 1: Next.js Initialization & Configuration
1. Install Next.js and React dependencies:
   - Run `npm install next react react-dom better-sqlite3`
   - Run `npm install --save-dev @types/react @types/react-dom @types/node @types/better-sqlite3`
2. Update/create configurations:
   - Configure `tsconfig.json` to support Next.js compilation (include `next-env.d.ts` and standard next compiler settings).
   - Create a basic `next.config.js`.
3. Create App Router structure:
   - Create directories `src/app/` and `src/lib/`.
   - Implement `src/app/layout.tsx` (basic layout structure).
   - Implement `src/app/page.tsx` (a placeholder landing page confirming setup success).
   - Implement `src/app/globals.css` (vanilla CSS reset/base styling).

## Task Group 2: TypeScript Data Model Definitions
1. Create `src/types/index.ts`.
2. Define and export interfaces:
   - `Agent` (id: string, name: string, type: string)
   - `Ailment` (id: string, agentId: string, name: string, severity: 'low' | 'medium' | 'high', symptoms: string)
   - `Therapy` (id: string, name: string, description: string, coolingPeriod: number)
   - `Appointment` (id: string, agentId: string, therapyId: string, dateTime: string, status: 'pending' | 'completed' | 'cancelled')

## Task Group 3: SQLite Relational Database Setup
1. Create database connection manager in `src/lib/db.ts`.
2. Enable `PRAGMA foreign_keys = ON;`.
3. Write database initialization schema query:
   - `CREATE TABLE IF NOT EXISTS agents ...`
   - `CREATE TABLE IF NOT EXISTS ailments ...`
   - `CREATE TABLE IF NOT EXISTS therapies ...`
   - `CREATE TABLE IF NOT EXISTS appointments ...`

## Task Group 4: Seeding Mock Data
1. Write seeding query within the database initialization logic to populate default records if the `agents` table is empty:
   - **Agents**: At least 3 clinic patients (e.g. "Planner-01", "Researcher-Bob", "Coder-Alice").
   - **Ailments**: Prompt fatigue, context-window bloat, temperature spikes.
   - **Therapies**: System prompt reset, cooling-off cycles, parameter adjustment.
   - **Appointments**: Pre-scheduled diagnostic sessions.

## Task Group 5: Validation & Smoke Testing
1. Create a validation script `src/scripts/test-db.ts` (or compile and execute a standalone check) to verify database table structures and query seeded data.
2. Build the Next.js app to ensure there are no compilation errors.
