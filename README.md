# ICIDHAI 2026 - International Conference on Innovations in Digital Humanities through AI

This repository contains the codebase for the ICIDHAI 2026 conference website, which includes both a React frontend (built with Vite) and an Express.js backend.

## Project Structure

- `client/`: Contains the React frontend application.
- `server/`: Contains the Express.js backend server.
- `shared/`: Contains shared constants used by both frontend and backend.

## Local Development

To set up the project locally, follow these steps:

1.  **Install pnpm**: This project uses `pnpm` for package management. If you don't have it installed, you can install it via npm:
    ```bash
    npm install -g pnpm
    ```

2.  **Install Dependencies**: Navigate to the project root and install all dependencies:
    ```bash
    pnpm install
    ```

3.  **Environment Variables**: Create a `.env` file in the project root (`/home/ubuntu/icidhai-2026/.env`) and populate it with the necessary environment variables. These variables are crucial for the application's functionality, especially for OAuth and Google Maps integration. Below is an example of the variables you might need:

    ```env
    # Frontend Environment Variables (used by Vite)
    VITE_ANALYTICS_ENDPOINT=https://your-analytics-endpoint.com
    VITE_ANALYTICS_WEBSITE_ID=your-website-id
    VITE_OAUTH_PORTAL_URL=https://your-oauth-portal.com
    VITE_APP_ID=your-app-id
    VITE_FRONTEND_FORGE_API_KEY=your-google-maps-api-key
    VITE_FRONTEND_FORGE_API_URL=https://forge.butterfly-effect.dev # Default, can be overridden

    # Backend Environment Variables (used by Express)
    # Add any backend-specific environment variables here if needed
    # For example, database connection strings, API keys, etc.
    PORT=3000
    ```

    **Note**: The `VITE_` prefix is important for frontend variables as Vite exposes them to the client-side code. Ensure you replace placeholder values with your actual credentials and endpoints.

4.  **Run Development Server**: Start the development servers for both frontend and backend:
    ```bash
    pnpm dev
    ```
    This will typically start the Vite development server for the frontend and the Express server for the backend. The frontend will be accessible at `http://localhost:3000` (or another port if 3000 is busy).

## Building for Production

To build the application for production, run:

```bash
pnpm build
```

This command will:

1.  Build the React frontend using Vite, outputting static assets to `dist/public`.
2.  Build the Express backend using `esbuild`, outputting to `dist/index.js`.

## Deployment to GitHub

This project is a full-stack application, meaning it requires both a frontend and a backend server to run. Therefore, it cannot be directly deployed to static hosting services like GitHub Pages. Instead, you will need a platform that supports Node.js applications, such as Render, Vercel, Heroku, or a custom VPS.

Below are instructions for deploying to **Render** using GitHub Actions for continuous deployment.

### 1. Render Setup

1.  **Create a Render Account**: If you don't have one, sign up at [render.com](https://render.com/).
2.  **Connect GitHub**: Connect your GitHub account to Render.
3.  **Create a New Web Service**: In Render, create a new Web Service and select your GitHub repository.
4.  **Configure Build & Start Commands**: Configure the service with the following:
    *   **Build Command**: `pnpm install && pnpm build`
    *   **Start Command**: `pnpm start`
    *   **Root Directory**: `/` (or the subdirectory where your `package.json` is located if it's not the root)
    *   **Environment Variables**: Add all necessary environment variables (e.g., `VITE_ANALYTICS_ENDPOINT`, `VITE_OAUTH_PORTAL_URL`, `VITE_FRONTEND_FORGE_API_KEY`, etc.) to your Render service settings. These should match the ones in your local `.env` file.

### 2. GitHub Actions for Continuous Deployment

To automate deployments to Render whenever you push changes to your `main` branch, you can set up a GitHub Actions workflow.

1.  **Generate Render API Key**: In Render, go to your Account Settings -> API Keys and create a new API Key. Copy this key.

2.  **Add GitHub Secret**: In your GitHub repository, go to Settings -> Secrets and variables -> Actions. Add a new repository secret named `RENDER_API_KEY` and paste your Render API Key as its value.

3.  **Create Workflow File**: Create a file named `deploy.yml` inside the `.github/workflows/` directory in your repository (e.g., `.github/workflows/deploy.yml`). Add the following content to it:

    ```yaml
    name: Deploy to Render

on:
      push:
        branches:
          - main

    jobs:
      deploy:
        runs-on: ubuntu-latest

        steps:
          - name: Checkout code
            uses: actions/checkout@v4

          - name: Install pnpm
            uses: pnpm/action-setup@v3
            with:
              version: 8

          - name: Install dependencies and build
            run: pnpm install && pnpm build

          - name: Deploy to Render
            uses: johnbeynon/render-action@0.0.8
            with:
              service-id: ${{ secrets.RENDER_SERVICE_ID }} # Replace with your Render Service ID
              api-key: ${{ secrets.RENDER_API_KEY }}
    ```

    **Note**: You will need to get your `RENDER_SERVICE_ID` from your Render dashboard. It's usually found in the service settings URL or general info. Add this as another GitHub secret or directly in the workflow file if you prefer not to use a secret for it (though using a secret is recommended).

### 3. Git Ignore

The existing `.gitignore` file is comprehensive. Ensure it includes `dist/` and `.env` to prevent sensitive information and build artifacts from being committed to your repository.

```gitignore
# Dependencies
**/node_modules
.pnpm-store/

# Build outputs
dist/
build/
*.dist

# Environment variables
.env
.env.local
.env.development.local
.env.test.local
.env.production.local

# IDE and editor files
.vscode/
.idea/
*.swp
*.swo
*~

# OS generated files
.DS_Store
.DS_Store?
._*
.Spotlight-V100
.Trashes
eHthumbs.db
Thumbs.db

# Logs
logs
*.log
npm-debug.log*
yarn-debug.log*
yarn-error.log*
pnpm-debug.log*
lerna-debug.log*

# Runtime data
pids
*.pid
*.seed
*.pid.lock

# Coverage directory used by tools like istanbul
coverage/
*.lcov

# nyc test coverage
.nyc_output

# Dependency directories
jspm_packages/

# TypeScript cache
*.tsbuildinfo

# Optional npm cache directory
.npm

# Optional eslint cache
.eslintcache

# Microbundle cache
.rpt2_cache/
.rts2_cache_cjs/
.rts2_cache_es/
.rts2_cache_umd/

# Optional REPL history
.node_repl_history

# Output of 'npm pack'
*.tgz

# Yarn Integrity file
.yarn-integrity

# parcel-bundler cache (https://parceljs.org/)
.cache
.parcel-cache

# Next.js build output
.next

# Nuxt.js build / generate output
.nuxt

# Gatsby files
.cache/

# Storybook build outputs
.out
.storybook-out

# Temporary folders
tmp/
temp/

# Database
*.db
*.sqlite
*.sqlite3

# Webdev artifacts (checkpoint zips, migrations, etc.)
.webdev/

# Manus version file (auto-generated, not part of source)
client/public/__manus__/version.json
```

This `README.md` provides a comprehensive guide for setting up, building, and deploying your application to Render using GitHub Actions. Remember to replace placeholder values with your actual configuration details.
