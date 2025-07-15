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