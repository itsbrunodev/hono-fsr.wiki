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
npm install -D vite typescript @types/node @hono/vite-dev-server @hono/vite-build concurrently
```

### Create Your Routes
Create a `routes` directory and add a couple of routes.

**`./routes/index.ts`**
```typescript
import { createRoute } from "hono-fsr";

export const GET = createRoute((c) => {
  return c.json({ "message": "Hello Vite" });
});
```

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

export default app;
```

### Configure Scripts
Add the `dev` and `build` scripts to your `package.json`. The `build:routes` script is crucial and runs before Vite.

```json
{
  "name": "hono-vite-app",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "npm run build:routes && vite",
    "start": "node dist/index.js",
    "build": "npm run build:routes && vite build",
    "build:routes": "hono-fsr --root ./routes --watch"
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

Now, when you add, delete, or rename a route file in the `routes` folder, hono-fsr will automatically update the manifest, and Vite will instantly reload your server with the changes.

## esbuild
This setup is for users who prefer a minimal build process using `esbuild`. It provides a similar live-reloading dev experience using `tsx`.

### Project Setup
Follow the same initial setup, but install the `esbuild` and `tsx` dependencies.

```bash
npm install hono hono-fsr @hono/node-server
npm install -D esbuild typescript @types/node concurrently tsx
```

### Configure esbuild
Create an `esbuild.config.mjs` file in your project root for production builds.

```typescript
import { build } from "esbuild";

await build({
  entryPoints: ["./index.ts"],
  bundle: true,
  platform: "node",
  target: "node20",
  format: "esm",
  outfile: "dist/index.js",
  external: ["hono", "@hono/node-server"],
});
```

### Create the Server
The esbuild server entry file needs to explicitly start the server.

```typescript
import { Hono } from "hono";
import { createRouter } from "hono-fsr";
import { serve } from "@hono/node-server";
import { manifest } from "../.hono-fsr/manifest.ts";

const app = new Hono();

await createRouter(app, {
  manifest,
});

serve({
  fetch: app.fetch,
  port: 3000,
}, (info) => {
  console.log(`Server is running on http://localhost:${info.port}`);
});
```

### Configure Scripts
We will use `tsx --watch` to get live reloading for our server code.

```json
{
  "name": "hono-esbuild-app",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "concurrently \"npm build:routes\" \"tsx --watch ./index.ts\"",
    "start": "node dist/index.js",
    "build": "hono-fsr --root ./routes && node esbuild.config.mjs",
    "build:routes": "hono-fsr --root ./routes --watch"
  }
}
```

### Run the Dev Server
Start the development environment.

```bash
npm run dev
```

## Next Page
[[Routing Conventions]]