# Server vs Client Components

This module explores the fundamental difference between Server and Client Components in Next.js App Router.

## What You'll Learn

- **Server Components**: Components that render on the server and send HTML to the browser
- **Client Components**: Components that render in the browser and can use browser APIs
- **When to Use Each**: Understanding the trade-offs and use cases for both types
- **Performance Benefits**: How Server Components improve performance and reduce bundle size

## Key Concepts

**Server Components** (default):

- Render on the server
- Can directly access databases and file systems
- Cannot use browser APIs or React hooks
- Reduce JavaScript bundle size
- Better for SEO and initial page load

**Client Components** (with `"use client"`):

- Render in the browser
- Can use React hooks and browser APIs
- Enable interactivity and state management
- Required for event handlers and user interactions

Understanding this distinction is crucial for building performant Next.js applications that leverage the best of both server and client rendering.
