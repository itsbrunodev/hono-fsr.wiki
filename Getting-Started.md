This guide will walk you through setting up a new Hono project using hono-fsr from scratch.

## Prerequisites
- Node.js (v20 or higher)
- A package manager like npm, yarn, or pnpm.

## Project Setup
First, create a new project directory and initialize a `package.json` file.

```bash
mkdir my-hono-app
cd my-hono-app
npm init -y
```

Since hono-fsr is an ESM-only package, you must add `"type": "module"` to your package.json.

```jsonc
{
  // ...
  "type": "module",
  // ...
}
```

## Install Dependencies
Install Hono and hono-fsr. For development, we'll use [tsx](https://tsx.is/) to run TypeScript files directly.

```bash
npm install hono hono-fsr
npm install -D typescript tsx tsc-alias
```

## Create a tsconfig.json
Create a tsconfig.json file in your project root to configure TypeScript. You can use [the one from the hono-fsr repository](https://github.com/itsbrunodev/hono-fsr/blob/main/tsconfig.json) as a starting point.

## Create Your First Route
Create a `/routes` directory. This is where your application's endpoints will live. Inside it, create an `index.ts` file.

```typescript
import { createRoute } from "hono-fsr";

// This will handle GET requests to the root path (/)
export const GET = createRoute((c) => {
  return c.text("Hello World");
});
```

## Create the Server
Now, create an `index.ts` file to initialize Hono and the router.

```typescript
import { Hono } from "hono";
import { serve } from "@hono/node-server";
import { createRouter } from "hono-fsr";

// To reliably find your routes directory in both dev and prod
import path from "node:path";
import { fileURLToPath } from "node:url";

const __dirname = path.dirname(fileURLToPath(import.meta.url));

const app = new Hono();

// Initialize the file-system router
await createRouter(app, {
  root: path.join(__dirname, "routes"),
  debug: true, // Enable verbose logs during development
});

// Add a fallback 404 handler
app.notFound((c) => {
  return c.text("Not found", 404);
});

console.log("Server setup complete.");

serve({
  fetch: app.fetch,
  port: 3000,
}, (info) => {
  console.log(`Server is running on port ${info.port}. (http://localhost:${info.port})`);
});
```

## Run the Server
Add a dev script to your `package.json` and start the server.

```jsonc
{
  // ...
  "scripts": {
    "dev": "tsx src/server.ts"
  },
  // ...
}
```

## Run the script
```bash
npm run dev
```

You can now visit `http://localhost:3000` in your browser and see `"Hello World"`. You've successfully set up your first project!

## Next Page
[[Routing Conventions]]