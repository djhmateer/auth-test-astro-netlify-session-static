# Astro Authentication Test with Netlify Blobs

This project demonstrates a password-protected authentication system using Astro, Netlify, and Netlify Blobs for session storage.

## 🔐 Authentication System

### Quick Start
1. Run `pnpm dev` to start the development server
2. Visit `http://localhost:4321`
3. Click "View Projects" to access the protected area
4. Enter password: `1` to authenticate
5. Explore the protected project pages

### How Authentication Works

**Protected Routes:** All `/projects/*` routes require authentication

**Authentication Flow:**
1. **Access Protection**: Visiting `/projects/*` without authentication redirects to login
2. **Login**: Enter password "1" → creates session in Netlify Blobs → sets secure cookie → redirects back
3. **Session Validation**: Each protected route validates the session against Netlify Blobs storage
4. **Logout**: Clears session from storage and cookie → redirects to homepage

**Security Features:**
- Sessions stored server-side in Netlify Blobs (not in cookies)
- HTTP-only, secure cookies with SameSite protection
- Automatic redirect to originally requested page after login
- Clean session cleanup on logout

## 🚀 Project Structure

```text
/
├── src/
│   ├── pages/
│   │   ├── index.astro          # Homepage (static)
│   │   ├── login.astro          # Login form (SSR)
│   │   ├── logout.astro         # Logout handler (SSR)
│   │   └── projects/            # Protected area (SSR)
│   │       ├── index.astro      # Projects dashboard
│   │       ├── 1.astro          # Project 1 page
│   │       └── 2.astro          # Project 2 page
│   ├── components/
│   │   └── Welcome.astro        # Homepage component
│   └── layouts/
│       └── Layout.astro         # Base layout
├── astro.config.mjs            # Astro config (static output + Netlify adapter)
└── package.json
```

## 🧞 Commands

All commands are run from the root of the project:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `pnpm install`             | Install dependencies                            |
| `pnpm dev`             | Start local dev server at `localhost:4321`      |
| `pnpm build`           | Build your production site to `./dist/`          |
| `pnpm preview`         | Preview your build locally, before deploying     |

## 🌐 Deployment to Netlify

1. Connect your repository to Netlify
2. Build command: `pnpm build`
3. Publish directory: `dist`
4. The Netlify Blobs integration will automatically be available in production

## 🔧 Technical Details

- **Framework**: Astro 5.x with Netlify adapter
- **Authentication**: Password-based with Netlify Blobs session storage
- **Rendering**: Static by default, SSR only for authentication routes
- **Session Storage**: Netlify Blobs (server-side, secure)
- **Cookie Security**: HTTP-only, secure, SameSite protection

## 📝 Code Documentation

All authentication code includes detailed comments explaining the flow. See:
- `/src/pages/login.astro` - Login process and session creation
- `/src/pages/logout.astro` - Session cleanup and logout
- `/src/pages/projects/*.astro` - Session validation on protected routes

## 👀 Want to learn more?

Feel free to check [our documentation](https://docs.astro.build) or jump into our [Discord server](https://astro.build/chat).