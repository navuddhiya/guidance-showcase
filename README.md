# GUIDANCE

GUIDANCE is a directory platform for finding spiritual-service practitioners in Thailand. It brings different kinds of practitioners into one searchable place, so visitors can browse services, compare profiles, read moderated reviews, and contact practitioners through the site.

The wider GUIDANCE project also provides a place to publish events and social events. Events can be listed alongside the directory, while dedicated pages explain the event format and provide the relevant sign-up or information path.

## What is included in this showcase

- Practitioner discovery with category browsing, search and review-based sorting.
- Public practitioner profiles with service details, locations and moderated reviews.
- Inquiry and messaging flows with validation, honeypot protection, success feedback and email handoff.
- Events navigation with View Events and Social Events grouped together on desktop and compact menus.
- Responsive layouts for desktop, tablet and mobile screens.
- Public Blog and Journal libraries with dates, search, filtering, structured sections and image support.
- Administration foundations for reviewing practitioners, managing content, moderating reviews and handling messages.
- Typed React and server code with automated regression coverage.

## Technology

The application uses React, TypeScript, Vite, Tailwind CSS, Node.js, Express, tRPC, Drizzle ORM and a MySQL-compatible database. Vitest is used for automated tests.

## Public snapshot

This is a separate, history-free public showcase. It is not a copy of the private production repository's history and it does not contain production database contents, user records, passwords, API keys, personal contact information, private QA records or private media.

Private practitioner pages, internal operational notes, business-planning material and unverified private or copyrighted assets were excluded. Project-specific artwork was replaced with a neutral showcase mark. The code is provided for portfolio and architectural review; it is not a production data export.

## Validation

Before publication, the sanitized snapshot passed the TypeScript check, automated test suite, production build and Git diff validation. The local snapshot contained 41 passing tests across 16 test files.

## Source archive

The complete sanitized source tree is available as `guidance-showcase-source.tar.gz`. It excludes dependencies, build output and local Git metadata. The matching `guidance-showcase-source.sha256` file provides the SHA-256 checksum.
