# Project Overview

This is a Next.js application that provides a web-based IDE for generating and editing React components using AI. The application uses a split view with a chat interface on one side and a preview/code editor on the other. It supports both authenticated and anonymous users. Authenticated users can save their projects, which are persisted in a SQLite database.

**Main Technologies:**

*   **Framework:** Next.js 15 (App Router)
*   **Language:** TypeScript
*   **UI:** React 19, Tailwind CSS v4
*   **AI:** Anthropic Claude, Vercel AI SDK
*   **Database:** Prisma with SQLite
*   **Authentication:** JWT-based session management

**Architecture:**

The application is a monolith with a clear separation of concerns between the frontend and backend.

*   **Frontend:** The frontend is built with React and Tailwind CSS. It uses a virtual file system to manage the generated components in memory.
*   **Backend:** The backend is built with Next.js API routes. It handles user authentication, project persistence, and communication with the AI model.

# Building and Running

**Prerequisites:**

*   Node.js 18+
*   npm

**Setup:**

1.  **Install dependencies and initialize the database:**

    ```bash
    npm run setup
    ```

    This command will:
    *   Install all dependencies
    *   Generate the Prisma client
    *   Run database migrations

2.  **Optional: Add your Anthropic API key:**

    Edit the `.env` file and add your Anthropic API key:

    ```
    ANTHROPIC_API_KEY=your-api-key-here
    ```

    The project will run without an API key. Instead of using an LLM to generate components, static code will be returned.

**Running the Application:**

*   **Development:**

    ```bash
    npm run dev
    ```

    Open [http://localhost:3000](http://localhost:3000)

*   **Testing:**

    ```bash
    npm run test
    ```

# Development Conventions

*   **Coding Style:** The project uses the standard Next.js ESLint and Prettier configurations.
*   **Testing:** The project uses `vitest` for unit and integration testing.
*   **Commits:** There are no explicit commit conventions, but the commit history suggests a conventional commit style.
*   **Branching:** There are no explicit branching conventions.
