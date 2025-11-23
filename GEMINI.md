# Project Overview

This is a Next.js application that serves as a meal planner. It utilizes Google's Generative AI to create daily meal plans for users based on their provided data. The application features a token-based system for generating meal plans, user authentication, and a database to store user information, meal plans, and other relevant data.

**Key Technologies:**

*   **Framework:** Next.js
*   **Language:** TypeScript
*   **AI:** Google Generative AI SDK (`@ai-sdk/google`)
*   **Database:** PostgreSQL (inferred from `drizzle-orm/pg-core`)
*   **ORM:** Drizzle ORM
*   **Authentication:** A custom solution likely leveraging `better-auth`
*   **Styling:** Tailwind CSS

**Architecture:**

The application follows a standard Next.js project structure.

*   The `app` directory contains the application's pages and routes.
*   The `components` directory holds reusable React components.
*   The `server` directory contains server-side logic, including the AI meal plan generation.
*   The `db` directory contains the database schema and Drizzle ORM setup.
*   The `lib` directory contains utility functions and queries.

# Building and Running

1.  **Install dependencies:**
    ```bash
    pnpm install
    ```

2.  **Set up environment variables:**
    Copy the `.env.example` file to a new file named `.env` and fill in the required environment variables.
    ```bash
    cp .env.example .env
    ```

3.  **Run the development server:**
    ```bash
    pnpm dev
    ```

4.  **Build for production:**
    ```bash
    pnpm build
    ```

5.  **Start the production server:**
    ```bash
    pnpm start
    ```

# Development Conventions

*   **Package Manager:** The project uses `pnpm` as the package manager. The `preinstall` script enforces this.
*   **Linting:** The project uses ESLint for code linting. The `lint` script can be run to check for linting errors.
*   **Git Hooks:** The project uses `husky` for git hooks. A `pre-commit` hook is set up, likely to run linting or other checks before committing.
*   **Database Migrations:** While not explicitly defined in the scripts, `drizzle-kit` is a dependency, which suggests that database migrations are managed using Drizzle's migration tools.
