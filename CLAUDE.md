# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an Astro project with authentication testing capabilities for Netlify session-based static deployments. It uses the standard Astro "basics" starter template as its foundation.

## Common Commands

All commands should be run from the project root using pnpm:

- `pnpm install` - Install dependencies
- `pnpm dev` - Start development server at localhost:4321
- `pnpm build` - Build production site to ./dist/
- `pnpm preview` - Preview production build locally
- `pnpm astro ...` - Run Astro CLI commands (e.g., `pnpm astro add`, `pnpm astro check`)

## Project Structure

```
src/
├── assets/          # Static assets (SVG files, images)
├── components/      # Astro components (.astro files)
├── layouts/         # Page layouts, starting with Layout.astro
└── pages/           # File-based routing, index.astro is the homepage
```

## Architecture Notes

- **Framework**: Astro 5.x with TypeScript support (strict tsconfig)
- **Routing**: File-based routing in `src/pages/`
- **Styling**: Component-scoped CSS using `<style>` blocks in .astro files
- **Type Safety**: Uses `astro/tsconfigs/strict` for TypeScript configuration
- **Assets**: Static assets imported as modules with `.src` property access

## Authentication System

### Overview
This project implements a simple password-based authentication system using Netlify Blobs for session storage.

**Password**: `1` (for demo purposes)

### Authentication Flow

1. **Accessing Protected Routes**:
   - User visits any `/projects/*` route without authentication
   - Server checks for `session_id` cookie
   - If no cookie or invalid session → redirect to `/login?redirect=/original/path`

2. **Login Process** (`/login`):
   - User enters password and submits form (POST request)
   - Server validates password (hardcoded as "1")
   - If correct:
     - Generate unique session ID using `crypto.randomUUID()`
     - Store session data in Netlify Blobs: `{authenticated: true, timestamp: Date.now()}`
     - Set secure HTTP-only cookie with session ID
     - Redirect to originally requested page
   - If incorrect: show error message

3. **Session Validation** (on every protected route):
   - Extract `session_id` from cookie
   - Look up session data in Netlify Blobs
   - Verify session exists and `authenticated: true`
   - If valid: render protected content
   - If invalid: redirect to login

4. **Logout Process** (`/logout`):
   - Delete session from Netlify Blobs storage
   - Clear session cookie from browser
   - Redirect to homepage

### Security Features
- **HTTP-Only Cookies**: Cannot be accessed by client-side JavaScript
- **Secure Flag**: Only sent over HTTPS in production
- **SameSite Protection**: CSRF mitigation
- **Server-Side Storage**: Sessions stored securely in Netlify Blobs, not in cookies

## Development Notes

- The project uses pnpm as the package manager
- **Static Output**: Configured for static generation by default
- **Protected Pages**: Only authentication-related pages use `export const prerender = false` for SSR:
  - `/login` - Login form and authentication logic
  - `/logout` - Session cleanup and redirect
  - `/projects/*` - All protected project pages
- Astro components follow the standard structure with frontmatter (---), HTML template, and scoped styles
- Assets are imported and accessed via their `.src` property (e.g., `astroLogo.src`)
- The Layout.astro component provides the base HTML structure with a `<slot />` for content injection