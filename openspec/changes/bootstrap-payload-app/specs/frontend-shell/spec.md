# Delta for frontend-shell

## Purpose

Minimal public page that marks the product as a todo app without requiring authentication.

## ADDED Requirements

### Requirement: Public Todo label
The public home page MUST display the visible text `Todo` to an unauthenticated visitor.

#### Scenario: Anonymous home page
- GIVEN no admin session
- WHEN a visitor opens `/`
- THEN the page shows the text `Todo`
- AND the visitor is not redirected to `/admin`

### Requirement: Admin remains reachable
The public home page MUST NOT replace or remount the Payload admin route.

#### Scenario: Admin URL still works
- GIVEN the Stage 1 app is running
- WHEN a visitor opens `/admin`
- THEN the Payload admin first-user or login UI is shown
- AND the public `/` page still shows `Todo`
