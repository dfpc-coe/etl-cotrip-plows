# CHANGELOG

## Emoji Cheatsheet
- :pencil2: doc updates
- :bug: when fixing a bug
- :rocket: when making general improvements
- :white_check_mark: when adding tests
- :arrow_up: when upgrading dependencies
- :tada: when adding new features

## Version History

### Pending Release

### v4.17.0 - 2026-12-25

- :rocket: Make requests through the `@tak-ps/etl` `fetch`, which checks every redirect and applies a request timeout
- :arrow_up: Update `@tak-ps/node-safeurl` to v1.11.0 - guards the connect address against DNS rebinding and drops credential headers on a cross-origin redirect
- :rocket: Pass the tag name to the release workflow through the environment & add a `.dockerignore`

### v4.16.1 - 2026-12-10

- :bug: Fix pagination against the COTrip API, which now returns the `next-offset` cursor wrapped as a Python bytes literal (`b'...'`) and responds with a 500 when it is passed back verbatim
- :rocket: Request pages of 1000 features & surface non-2xx COTrip responses as errors instead of a JSON parse failure

### v4.16.0

- :arrow_up: Update Core Dependencies

### v4.15.0 - 2026-11-17

- :arrow_up: Migrate to TS7 for blazing build times
- :arrow_up: Migrate off ESLint onto OXLint for blazing lint times
- :bug: Fix numerous small bugs in the codebase surfaced by OXLint

### v4.14.0

- :arrow_up: Update `@tak-ps/etl` to 11.x - Output schemas are published as named schemas, as required by CloudTAK v14

### v4.13.0

- :arrow_up: Update Core Dependencies

### v4.12.0

- :arrow_up: Update Core Dependencies

### v4.11.0

- :rocket: Add Capabilities document
- :arrow_up: Update GH Actions

### v4.10.0

- :arrow_up: Update Core Dependencies

### v4.9.0

- :arrow_up: Update Core Dependencies

### v4.8.0

- :arrow_up: Update Core Dependencies

### v4.7.0

- :arrow_up: Update Core Dependencies

### v4.6.0

- :arrow_up: Update Core Dependencies

### v4.5.0

- :arrow_up: Update Core Dependencies

### v4.4.0

- :arrow_up: Update Core Dependencies

### v4.3.0

- :arrow_up: Update Core Deps

### v4.2.0

- :arrow_up: Update Core Deps

### v4.1.1

- :rocket: Update to latest init fn

### v4.1.0

- :arrow_up: Update Core Deps

### v4.0.1

- :bug: Fix Build Error

### v4.0.0

- :tada: Update to `CloudTAK@v6`

### v3.3.0

- :tada: Add Capabilities API
- :arrow_up: Update all deps

### v3.2.0

- :arrow_up: Update all deps
- :rocket: Add bearing

### v3.1.1

- :bug: Schema as instance fn

### v3.1.1

- :bug: Schema as instance fn

### v3.1.0

- :rocket: Update to latest ETL

### v3.0.0

- :rocket: Update to latest token strategy

### v2.5.1

- :arrow_up: Update Deps

### v2.5.0

- :rocket: Include 1 hour time cutoff

### v2.4.2

- :bug: Collection Timestamp fix

### v2.4.1

- :bug: Fix small TS syntax error

### v2.4.0

- :rocket: Add timezone override

### v2.3.0

- :rocket: Also allow filtering by driving

### v2.2.2

- :bug: Fix subtype

### v2.2.1

- :bug: Change new prop to boolean

### v2.2.0

- :arrow_up: Update Core Deps
- :tada: Add speed support converting mph => m/s
- :rocket: Include Schema & additional metadata

### v2.1.0

- :arrow_up: Update Core Deps
- :bug: Use `id` and `id2` to generate ID as `id2` was occasionally set to `0000-0000-0000`

### v2.0.3

- :bug: Fix input schema

### v2.0.2

- :bug: Flip input to schema

### v2.0.1

- :bug: Flip input to schema

### v2.0.0

- :rocket: Update to latest ETL

### v1.4.1

- :rocket: Update environment location

### v1.4.0

- :rocket: Update to use @tak-ps/etl base

### v1.3.2

- :rocket: Update to OIDC based ECR Creds

### v1.3.1

- :bug: Adjust environment key name

### v1.3.0

- :tada: Add Schema Environment Support

### v1.2.1

- :bug: Forgot to commit new POST check

### v1.2.0

- :rocket: Throw a hard error if a POST to the ETL server fails

### v1.1.1

- :bug: Fix API Token overwrite

### v1.1.0

- :rocket: Bearer Token Support

### v1.0.1

- :arrow_up: Update core deps

### v1.0.0

- :tada: Initial Commit
