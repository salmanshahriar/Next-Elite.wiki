
## Auth stack

- [NextAuth.js](https://next-auth.js.org/)
- Google OAuth provider (optional)
- JWT sessions
- Role stored on the token (`user` or `admin`)

Env variables:

- `NEXTAUTH_URL`
- `NEXTAUTH_SECRET`
- `GOOGLE_CLIENT_ID`
- `GOOGLE_CLIENT_SECRET`
- `NEXT_PUBLIC_GOOGLE_AUTH_ENABLED`
- `AUTH_ADMIN_EMAILS` (comma-separated list of admin emails)

The NextAuth configuration lives in `lib/auth/next-auth-options.ts`. Admin role is derived via `AUTH_ADMIN_EMAILS`.

## Login flow

- Sign-in page: `app/auth/login/page.tsx`
- Unauthorized page: `app/unauthorized/page.tsx`
- After sign-in, users are redirected to `/dashboard` (via NextAuth callbacks).

## Role-based access (RBAC)

Protected routes live under `app/(protected)` with parallel routes:

```txt
app/
  (protected)/
    @admin/
      dashboard/
    @user/
      dashboard/
    layout.tsx
```

`app/(protected)/layout.tsx` uses the current user role from `AuthProvider` to decide which parallel route to render:

- `@admin` for admin role
- `@user` otherwise

To add a new role:

1. Create a new parallel route:

   ```bash
   mkdir -p app/(protected)/@moderator/dashboard
   ```

2. Add your pages under that folder.
3. Extend the role logic in the protected layout to render the new segment when `currentUser.role === "moderator"`.

## Global error handling

`app/error.tsx` defines a global error boundary for unexpected errors in the App Router:

- Shows a friendly “Something went wrong” message.
- Provides **Try again** (calls `reset()`) and **Back to home** (Next.js `Link` to `/`).

This gives your auth- and dashboard-related routes a consistent fallback when unhandled errors occur.

