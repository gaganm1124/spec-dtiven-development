# Validation Plan: Core Setup & Database Schema Design

This document details the checks and steps to verify that the core setup and database schema implementation are correct and ready to be merged.

## 1. Compilation Verification
- Run `npx tsc --noEmit` (or TypeScript compiler validation) to ensure that the project compiles cleanly without type errors.
- Ensure that the Next.js production build (`npm run build` or `npx next build`) completes successfully.

## 2. Database Schema & File Verification
- Verify that a `clinic.db` file is successfully created in the root directory after initialization.
- Verify table existence by running query schema checks. The database must contain the following tables:
  - `agents`
  - `ailments`
  - `therapies`
  - `appointments`

## 3. Data Integrity & Seed Verification
We will verify that the database is populated with the correct mock data.
Run a script (e.g. `npx ts-node src/scripts/test-db.ts` or standalone testing utility) to query each table and assert the following minimum data counts:
- `agents` table: `>= 3` records
- `ailments` table: `>= 3` records
- `therapies` table: `>= 3` records
- `appointments` table: `>= 2` records

### Relational Integrity Check
Verify that foreign key constraints are working by performing:
- A query joining `appointments` with `agents` and `therapies` to confirm appointments resolve correctly.
- A query joining `ailments` with `agents` to confirm ailments link to existing agents.
- A test attempt to insert an appointment with a non-existent `agentId` or `therapyId`, which must throw a foreign key constraint violation error.

## 4. Local Server Verification
- Start the Next.js development server: `npm run dev`.
- Access the landing page (e.g., `http://localhost:3000`) to confirm the app renders without runtime errors.
