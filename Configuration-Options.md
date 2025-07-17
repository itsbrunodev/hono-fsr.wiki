The `createRouter` function accepts a configuration object to customize its behavior.

```typescript
import { createRouter } from "hono-fsr";

await createRouter(app, {
  // ... your options here
});
```

## `root`
- **Type**: `string`
- **Default**: `(none)`
- **Required**

The absolute path to the directory containing your route files. It is highly recommended to use `import.meta.url` to construct a reliable path that works in both development and production.

```typescript
import path from "node:path";
import { fileURLToPath } from "node:url";

const __dirname = path.dirname(fileURLToPath(import.meta.url));

createRouter(app, {
  root: path.join(__dirname, "routes"),
});
```

## `debug`
- **Type**: `boolean`
- **Default**: `false`

When set to `true`, hono-fsr will print verbose logs to the console detailing the discovery and registration of each route and middleware. This is useful for debugging your routing setup.

```typescript
createRouter(app, {
  root: "...",
  debug: process.env.NODE_ENV !== "production", // example
});
```

## `basePath`
- **Type**: `string`
- **Default**: `/`

A path prefix that will be prepended to all discovered routes. This is useful for versioning your API or mounting your entire application under a specific sub-path.

```typescript
createRouter(app, {
  root: "...",
  basePath: "/api/v1",
});
```

A file at `routes/users.ts` will now be available at `/api/v1/users`.

## `trailingSlash`
- **Type**: `"always" | "never" | "preserve"`
- **Default**: `"preserve"`

Controls the handling of trailing slashes on generated URL paths.

- `"always"`: Ensures all routes end with a `/` (except the root).
	- `/users` → `/users/`
- `"never"`: Ensures no routes end with a `/`.
	- `/users/` → `/users`
- `"preserve"`: Keeps the trailing slash behavior determined by the file system structure.

```typescript
createRouter(app, {
  root: "...",
  trailingSlash: "never",
});
```

## Next Page
[[Middleware]]