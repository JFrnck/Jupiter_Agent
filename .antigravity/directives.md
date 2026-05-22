# .antigravity Directives for "Jupiter" Project

## 1. Global Tech Stack Norms
*   **Runtime Strictness:** The project runs EXCLUSIVELY on Deno. Do not generate `package.json`, `node_modules`, or use CommonJS (`require()`).
*   **Dependency Management:** All dependencies must be declared in `deno.json` using `imports`. Prefer `jsr:` registry for modern Deno modules and `npm:` for Node.js compatibility (e.g., `npm:googleapis`, `npm:grammy`).
*   **TypeScript:** Strict mode is mandatory. Avoid `any` types. Define explicit interfaces for all database rows, API responses, and LLM tool arguments.
*   **Code Source:** All generated code and implementation strategies MUST be based on the latest official documentation of the respective libraries (Deno, Supabase JS v2, grammY, Vercel AI SDK).

## 2. Architecture & Implementation Guards

### Guard: Database Operations (Supabase)
*   **CRITICAL:** NEVER use the Supabase CLI to perform CRUD operations in the application runtime.
*   **Implementation:** All database interactions must use the official `@supabase/supabase-js` v2 client.
*   **Security:** Since this is a backend agent, initialize the Supabase client using `SUPABASE_SERVICE_ROLE_KEY` to bypass Row Level Security (RLS) safely. Never expose this key to the frontend.

### Guard: LLM Tool Calling (Skills)
*   **Tool Definitions:** Every tool provided to the LLM MUST have a strict, statically defined JSON Schema for its inputs.
*   **Isolation:** Tools must be pure asynchronous functions. They should not contain LLM orchestration logic; they only execute a task (e.g., `sendEmail`, `createProduct`) and return a structured JSON response or throw an error.
*   **Multimodality:** Ensure the LLM adapter correctly transforms incoming Telegram files (photos, audio) into the required Base64/Buffer format before passing them to the model context.

### Guard: Asynchronous & Event Loop Health
*   **Non-Blocking:** Deno is single-threaded. Avoid CPU-heavy synchronous operations. File reading, PDF generation (Puppeteer), and database queries must heavily utilize `async/await`.
*   **Telegram Webhooks:** If scaling, prefer configuring grammY with webhooks instead of long-polling to prevent memory leaks and blocking operations in Deno.

### Guard: Authentication & Google Workspace
*   **Service Accounts:** All Google Workspace interactions (Drive, Gmail, Calendar) must be authenticated via a Service Account (JWT). Do not implement interactive OAuth2 flows meant for end-users.
*   **File Handling:** When uploading files to Google Drive, always generate and return the `webViewLink` and `webContentLink` to be stored in Supabase.

## 3. Domain-Specific Generation Norms (CRM & Agent)
*   **Error Handling:** If a tool execution fails (e.g., Drive upload error), catch the error and return the error message string to the LLM so the agent can naturally inform the user via Telegram, rather than crashing the Deno process.
*   **Testing & Dummy Data:** When generating seed data, mocks, or writing tests for the `productos` table, use realistic scenarios involving telecommunications equipment (e.g., two-way radios, GPS devices, antennas, hands-free kits) with distinct brands, models, and serial numbers.
*   **Magic Links:** When generating the micro-frontend logic, ensure the generated tokens are securely hashed or sufficiently random (UUIDv4) and have an expiration mechanism in the SQLite or Supabase database.

## 4. State Management (Memory)
*   **SQLite Usage:** Use `jsr:@db/sqlite` ONLY for ephemeral state, high-speed daily accounting cache, or token storage for Magic Links.
*   **Source of Truth:** Supabase PostgreSQL is the absolute source of truth. Implement synchronization logic to push SQLite data to Supabase periodically or on command.