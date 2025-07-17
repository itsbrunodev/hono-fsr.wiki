Middleware allows you to run code before or after a route handler. It's the perfect place for common tasks like authentication, logging, request parsing, and adding headers.

## Defining Middlewares
To create middleware, add a file named `+middleware.ts`. The middleware will apply to all routes in that directory and all of its sub-directories.

The middleware file should export a default function that follows the [Hono Middleware](https://hono.dev/docs/guides/middleware) signature. Use `createMiddleware` from hono-fsr.

```typescript
// /routes/protected/+middleware.ts

import { createMiddleware } from "hono/factory";

export default createMiddleware(async (c, next) => {
  // runs before the route handler
  const authHeader = c.req.header("Authorization");

  if (authHeader !== "Bearer my-secret-token") {
    return c.text("Unauthorized", 401);
  }

  // call next() to proceed to the next middleware or route handler
  await next();

  // runs after the route handler
  c.res.headers.set("X-Processed-By", "auth-middleware");
});
```

This middleware will now protect every route inside the `/routes/protected/` directory.

## Using Context Variables

According to the [Hono documentation](https://hono.dev/docs/api/context#set-get), you can get and set arbitrary, key-value pairs, with a lifetime of the current request.

### Example Middleware

```typescript
// /routes/+middleware.ts

import { createMiddleware } from "hono-fsr";

export interface MiddlewareEnv {
  Variables: {
    key: string;
  };
}

export default createMiddleware<MiddlewareEnv>(async (c, next) => {
  c.set("key", "value");

  await next();
});
```

### Example Route

```typescript
// /routes/index.ts

import type { Context } from "hono";
import { createRoute } from "hono-fsr";

import type { MiddlewareEnv } from "./+middleware";

export default createRoute((c: Context<MiddlewareEnv>) => {
  // This is now fully typed
  return c.var.key;
});
```

## Execution Order

If you have multiple `+middleware.ts` files in a nested directory structure, they will be executed from the top-level down.

### Example Structure

```text
routes/
├── +middleware.ts        (runs first for all requests)
└── api/
    ├── +middleware.ts    (runs second for /api/* requests)
    └── v1/
        └── users.ts      (route handler runs last)
```

## Next Page
[[Integrations]]