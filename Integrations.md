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
import { describeRoute } from "hono-openapi";

export default createRoute(
  describeRoute({
    summary: "Get a user by ID",
    description: "Fetches a user's information.",
    tags: ["Users"],
    params: {
      path: {
        schema: z.object({ id: z.string().regex(/^\d+$/) }),
      },
    },
    responses: {
      200: {
        description: "Successful response",
        content: {
          "application/json": {
            schema: z.object({ userId: z.string() }),
          },
        },
      },
      404: { description: "User not found" },
    },
  }),
  // ...
);
```

### Create the OpenAPI Spec Route

Now, create a new file at `/routes/openapi.ts`. This route will import your main app instance and use `openAPISpecs` to generate the final JSON output.

```typescript
import { createRoute } from "hono-fsr";
import { openAPISpecs } from "hono-openapi";

import { app } from "../index"; // Adjust path as needed

export default createRoute(
  openAPISpecs(app, {
    documentation: {
      info: {
        title: "My API",
        version: "1.0.0",
        description: "An API built with hono-fsr.",
      },
      // Define the server URL
      servers: [{ url: "http://localhost:3000", description: "Local Server" }],
    },
  }),
);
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