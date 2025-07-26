When you use a bundler like Vite or esbuild, your code is analyzed and packaged at build time.

## Generating the Manifest

The key to using hono-fsr with a bundler is the `hono-fsr` command. You will add this to your `package.json` scripts to run it before your bundler.

```bash
hono-fsr --root ./routes
```

> You must have a version equal to or greater than `v1.2.0` installed.

This command will:
1. Scan the specified `--root` directory.
2. Generate a manifest file at a default location: `./.hono-fsr/manifest.ts`.

This generated file is then imported into your application, giving `createRouter` all the information it needs without touching the file system at runtime.

## Vite (Recommended)

This setup uses Hono's Vite plugins for the best development experience, including Hot Module Replacement (HMR).

### Project Setup
First, create a new project and initialize it.

```bash
mkdir hono-vite-app
cd hono-vite-app
npm init -y
```

Add `"type": "module"` to your `package.json` to enable ES Modules.

```json
{
  "name": "hono-vite-app",
  "version": "1.0.0",
  "type": "module",
  "scripts": {}
}
```

### Install Dependencies
Install the necessary packages.

```bash
npm install hono hono-fsr
npm install -D vite typescript @types/node @hono/vite-dev-server @hono/vite-build
```

### Create Your Routes
Create a `routes` directory and add a couple of routes.

**`./routes/index.ts`**
```typescript
import { createRoute } from "hono-fsr";

export const GET = createRoute((c) => {
  return c.json({ "message": "Hello Vite" });
});```

**`./routes/users.ts`**
```typescript
import { createRoute } from "hono-fsr";

export const GET = createRoute((c) => {
  return c.json([
    { "id": 1, "name": "John Doe" },
    { "id": 2, "name": "Jane Doe" },
  ]);
});
```

### Configure Vite
Create a `vite.config.ts` file in your project root. This file tells Vite how to run your Hono app.

```typescript
import { defineConfig } from "vite";
import devServer from "@hono/vite-dev-server";
import build from "@hono/vite-build";

export default defineConfig({
  plugins: [
    devServer({
      entry: "./index.ts",
    }),
    build({
      entry: "./index.ts",
      output: "index.js",
      outputDir: "dist",
    }),
  ],
  // Optional: Support path aliases
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "./"),
    },
  },
});
```

### Create the Server
Create an `index.ts` file. This will be the entry point for your application. Notice that we import the manifest from the `.hono-fsr` directory.

```typescript
import { Hono } from "hono";
import { createRouter } from "hono-fsr";
import { manifest } from "../.hono-fsr/manifest.ts"; // Generated manifest file

const app = new Hono();

// Initialize the router using the manifest
await createRouter(app, {
  manifest,
});

export default app;```

### Configure Scripts
Add the `dev` and `build` scripts to your `package.json`. The `build:routes` script is crucial and runs before Vite.

```json
{
  "name": "hono-vite-app",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "npm run build:routes && vite",
    "build": "npm run build:routes && vite build",
    "start": "node dist/index.js",
    "build:routes": "hono-fsr --root ./routes"
  }
}
```

### Gitignore
Add the auto-generated directory to your `.gitignore` file.

```gitignore
# Node
node_modules/
dist/

# hono-fsr
.hono-fsr/
```

### Run the Server
You can now run the development server.

```bash
npm run dev
```

Vite will start the server (usually on `http://localhost:5173`). You can edit your route files and see the changes instantly without a full server restart.

## Example 2: esbuild

This setup is for users who prefer a minimal build process using esbuild.

### Project Setup
Follow the same initial setup steps as the Vite example, but install the esbuild-related dependencies.

```bash
# Production dependencies
npm install hono hono-fsr @hono/node-server

# Development dependencies
npm install -D esbuild typescript @types/node
```

## Next Page
[[Routing Conventions]]