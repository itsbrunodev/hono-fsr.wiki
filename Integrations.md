This section provides guides and best practices for common integration patterns.

## Better Auth

> [!NOTE]
> This guide assumes you are familiar with the concepts presented in the [Better Auth installation guide](https://www.better-auth.com/docs/installation).

### Create the Auth Directory
In your `routes` folder, create a new directory named `auth`. This directory will contain all of your authentication-related endpoints.

```text
routes/
└── auth/
    └── +middleware.ts  <- We will create this file
```

### Create the Catch-all Middleware
Inside the auth directory, create a `+middleware.ts` file. This middleware will intercept every request that starts with `/auth`.

We return the result of `auth.handler()` directly. Because Hono middleware can short-circuit a request by returning a Response object, this effectively hands over complete control of the /auth/* routes to your auth library.

```typescript
import { createMiddleware } from "hono-fsr";

// Adjust the import path to where you've configured Better Auth
import { auth } from "@/lib/auth";

export default createMiddleware(async (c) => {
  return auth.handler(c.req.raw);
});
```

## hono-openapi

In your main server entry point, make sure you export the app instance. It's crucial that the main Hono app is exported after `createRouter` is called and awaited.

### Annotate Your Routes
For [hono-openapi](https://npmjs.com/package/hono-openapi) to generate a useful specification, you must describe your routes using the `describeRoute` middleware. You can use this directly inside your `createRoute` call.

```typescript
import { createRoute } from "hono-fsr";
import { describeRoute, resolver } from "hono-openapi";

export default createRoute(
  describeRoute({
    summary: "Get a user by ID",
    description: "Fetches a user's information.",
    tags: ["Users"],
    params: {
      path: {
        schema: resolver(z.object({ id: z.string().regex(/^\d+$/) })),
      },
    },
    responses: {
      200: {
        description: "Successful response",
        content: {
          "application/json": {
            schema: resolver(z.object({ userId: z.string() })),
          },
        },
      },
      404: { description: "User not found" },
    },
  }),
  // ...
);
```

### Create the OpenAPI Spec Endpoint

To generate the final OpenAPI specification, you must register it after all your file-based routes have been loaded. This avoids circular dependency issues.

Create a new file. This file will not be a route itself but will contain the logic to generate and register the spec endpoint.

```typescript
import type { Hono } from "hono";
import { openAPISpecs } from "hono-openapi";

export function setupOpenAPI(app: Hono) {
  const openApiHandler = openAPISpecs(app, {
    documentation: {
      info: {
        title: "My API",
        version: "1.0.0",
        description: "An API built with hono-fsr.",
      },
      // Define the server URL
      servers: [{ url: "http://localhost:3000", description: "Local Server" }],
    },
  });

  // Manually register the endpoint to serve the OpenAPI JSON spec
  app.get("/openapi.json", openApiHandler);
}
```

### Update Your Server Entry Point

Finally, import and call your `setupOpenAPI` function in your main server file (`./index.ts`) **after** `createRouter` has finished.

```typescript
import { Hono } from "hono";
import { createRouter } from "hono-fsr";
import { setupOpenAPI } from "./openapi"; // Import the setup function

const app = new Hono();

// Let hono-fsr register all your file-based routes
createRouter(app, {
  root: "./routes",
  // ...
});

// Now that the app is populated, generate and register the OpenAPI spec
setupOpenAPI(app);

export default app;
```

Your OpenAPI specification will now be available at `http://localhost:3000/openapi`.

### Bonus: Adding an API Reference UI with Scalar

A raw JSON file is useful, but an interactive UI is even better. You can easily add a beautiful API reference page using [@scalar/hono-api-reference](https://npmjs.com/package/@scalar/hono-api-reference).

```typescript
import { createRoute } from "hono-fsr";
import { Scalar } from "@scalar/hono-api-reference";

// Point the Scalar UI to your OpenAPI spec endpoint
export default createRoute(Scalar({ url: "/openapi" }));
```

You can now visit `http://localhost:3000/docs` to view a complete, interactive API reference generated automatically from your file-based routes.

## RPC

To enable it, just add `rpc: true` to the `createRouter` options in your server setup.

```typescript
createRouter(app, {
  root: "./routes",
  rpc: true,
});
```

When you start your server, hono-fsr will generate an `rpc.d.ts` file inside your routes directory (`./routes/rpc.d.ts` in this case). This file exports an `RpcType` that you can import directly into your client-side code.

```typescript
import { hc } from "hono/client";
import type { RpcType } from "./routes/rpc";

const client = hc<RpcType>("http://localhost:3000/");

// ...
```

Check out the guide by Hono on how to use [RPC](https://hono.dev/docs/guides/rpc).