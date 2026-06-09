# Requirements: Core Setup & Database Schema Design

This document details the scope, architectural decisions, and context for Phase 1 of AgentClinic.

## 1. Context & Mission
AgentClinic is designed as a sanctuary for AI agents to recover from prompt fatigue, context bloat, temperature spikes, and hallucinations. This phase sets up the foundations: the Next.js project skeleton and the relational SQLite database using `better-sqlite3`.

## 2. Scope of Work

### Next.js & Configuration Setup
- Initialize a Next.js (App Router) project in the root workspace.
- Set up/update configuration files including `tsconfig.json`, `next.config.js`, `package.json`, and ESLint.
- Ensure the project is set up to use vanilla CSS.

### Database Design & Schema Setup
- Utilize SQLite as the local database with `better-sqlite3` as the driver.
- The database file should be located at `clinic.db` in the root workspace directory.
- Create tables with the following relational structures:
  - **agents**:
    - `id` (TEXT, Primary Key, UUID or slug)
    - `name` (TEXT)
    - `type` (TEXT, e.g. "planner", "coder", "researcher")
  - **ailments**:
    - `id` (TEXT, Primary Key)
    - `agentId` (TEXT, Foreign Key -> agents.id)
    - `name` (TEXT, e.g. "prompt fatigue", "context-window bloat")
    - `severity` (TEXT, e.g. "low", "medium", "high")
    - `symptoms` (TEXT)
  - **therapies**:
    - `id` (TEXT, Primary Key)
    - `name` (TEXT, e.g. "system prompt reset")
    - `description` (TEXT)
    - `coolingPeriod` (INTEGER, duration in minutes)
  - **appointments**:
    - `id` (TEXT, Primary Key)
    - `agentId` (TEXT, Foreign Key -> agents.id)
    - `therapyId` (TEXT, Foreign Key -> therapies.id)
    - `dateTime` (TEXT, ISO-8601 string)
    - `status` (TEXT, e.g. "pending", "completed", "cancelled")

### Data Access Abstraction & Mock Data Seeding
- Provide a clean TypeScript module (e.g. `src/lib/db.ts`) to initialize and export a database connection.
- Implement an automated seeding script to pre-populate:
  - 3+ Agents
  - 3+ Ailments
  - 3+ Therapies
  - 2+ Appointments
- Provide TypeScript types/interfaces matching the database schema exactly.

## 3. Key Decisions
- **Database Driver**: `better-sqlite3` was selected for its simplicity, synchronous execution model, and seamless integration with Node.js and Next.js server-side files.
- **Relational Integrity**: Foreign key constraints must be enabled in SQLite using `PRAGMA foreign_keys = ON;` on initialization.
- **Local SQLite Storage**: The database file will be stored locally in the workspace. Let's keep it in the project root as `clinic.db`.
