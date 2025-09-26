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

- **Protected Routes**: `/projects/*` routes require authentication with password "1"
- **Session Storage**: Uses Netlify Blobs for server-side session storage
- **Login Flow**: Users are redirected to `/login` if not authenticated, then back to requested page
- **Logout**: `/logout` clears session and redirects to home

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