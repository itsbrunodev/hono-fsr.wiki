hono-fsr maps your file system structure directly to URL paths. The following conventions are used to define your application's routes.

## Static and Index Routes

| Convention | Resulting URL | Description |
| --- | --- | --- |
| `index.ts` | `/` | The root of a directory. `routes/index.ts` becomes `/`. |
| `users.ts` | `/users` | A file name directly maps to a URL segment. |
| `users/index.ts`| `/users` | An `index` file inside a folder resolves to the folder's path. |

## Dynamic Segments

| Convention | Resulting URL | Description |
| --- | --- | --- |
| `[id].ts` | `/:id` | **Required Parameter**. Matches a single URL segment and makes it available as a parameter. `c.req.param("id")`. |
| `[[id]].ts` | `/:id?` | **Optional Parameter**. Matches a route with or without the parameter. |
| `[...path].ts`| `/*` | **Catch-all Route**. Matches all subsequent URL segments. |

## Special Files and Folders

| File Convention | Resulting URL | Description |
| --- | --- | --- |
| `+middleware.ts`| (Middleware) | Applies middleware logic to all routes within its directory and any sub-directories. |
| `_filename.ts` | (Ignored) | Any file or folder prefixed with an underscore (`_`) is completely ignored by the router. Useful for utility files, or disabled routes. |
| `(group)/about.ts`| `/about` | **Route Group**. A folder wrapped in parentheses is for organization only and is omitted from the final URL path. |

## Examples

> When using `export default createRoute((c) => ...)`, hono-fsr automatically resolves this as a GET method.

### Dynamic Route
`/routes/posts/[slug].ts` → `/posts/:slug`
```typescript
import { createRoute } from "hono-fsr";
export const GET = createRoute((c) => c.text(`Post: ${c.req.param("slug")}`));
```

### Optional Route
`/routes/products/[[category]].ts` → `/products/:category?`
```typescript
import { createRoute } from "hono-fsr";
export const GET = createRoute((c) => {
    const category = c.req.param("category");
    if (category) {
        return c.text(`Viewing category: ${category}`);
    }
    return c.text("Viewing all products");
});
```

### Catch-all Route
`/routes/docs/[...path].ts` → `/docs/*`
```typescript
import { createRoute } from "hono-fsr";
export const GET = createRoute((c) => c.text(`Doc path: ${c.req.path.replace(/^\/docs\//, "")}`));
```

## Next Page
[[Configuration Options]]