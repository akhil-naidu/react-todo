# Delta for payload-bootstrap

## Purpose

Local Payload CMS 3 application with a file SQLite database and native admin email/password authentication.

## ADDED Requirements

### Requirement: Official Payload Next.js app
The system MUST run as a single Next.js application generated from the official Payload 3 blank template, not as a separate CMS service.

#### Scenario: Dev server starts
- GIVEN the Stage 1 app is installed
- WHEN a developer runs the project's documented dev command from the repo root
- THEN the app listens on port 3000
- AND both the public site and the admin panel are served by that process

### Requirement: Local SQLite database
The system MUST persist Payload data in a local SQLite file configured with `DATABASE_URL` and `@payloadcms/db-sqlite`.

#### Scenario: File database is used
- GIVEN `DATABASE_URL` is set to a `file:` URL
- WHEN the app starts with no existing database file
- THEN Payload creates and uses that SQLite file
- AND the file is not required to be committed to git

#### Scenario: Mongo is not required
- GIVEN a machine with no MongoDB process
- WHEN a developer starts the Stage 1 app
- THEN the app still starts
- AND admin first-user creation works

### Requirement: Secret configuration
The system MUST read `PAYLOAD_SECRET` from the environment and MUST NOT require that value to be committed to version control.

#### Scenario: Env file is local
- GIVEN a populated `.env` containing `PAYLOAD_SECRET` and `DATABASE_URL`
- WHEN the repository is inspected for tracked secrets
- THEN `.env` is ignored by git

### Requirement: Admin first user
The system SHALL send a visitor to the create-first-user flow when the auth collection has no users.

#### Scenario: Empty users collection
- GIVEN no users exist in the auth collection
- WHEN a visitor opens `/admin`
- THEN the create-first-user screen is shown
- AND the visitor can set an email and password

#### Scenario: First user already exists
- GIVEN at least one user exists
- WHEN a visitor opens `/admin`
- THEN the login screen is shown instead of create-first-user

### Requirement: Admin email password login
The system SHALL authenticate admin users with email and password using Payload native collection auth.

#### Scenario: Valid admin credentials
- GIVEN a user created through create-first-user
- WHEN that email and password are submitted on the admin login screen
- THEN the visitor enters the Payload admin panel

#### Scenario: Invalid admin credentials
- GIVEN a user exists
- WHEN an incorrect password is submitted
- THEN access to the admin panel is denied
