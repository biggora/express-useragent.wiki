# API Reference

The public API includes:

- `new UserAgent(options?)` for creating parser instances with optional bot-detection configuration.
- `useragent.parse(source)` for a one-call parse.
- `parser.hydrate(source)` and `parser.hydrateFromHeaders(source, headers)` for parser snapshots and Client Hints.
- `useragent.configure(options?)` for configuring or resetting the shared default instance.
- `express()` / `useragentMiddleware` for Express middleware.
- `parser.Agent` for the normalized agent details.

Bot-detection options are `bots` (`Array<string | RegExp>`), `replaceDefaultBots` (`boolean`, default `false`), and `ignoreBots` (`string[]`). The shared default configuration is process-wide; configure it once at startup or create a dedicated `UserAgent` instance.

The README contains the current import forms, migration notes, browser bundles, and agent fields: [API Highlights](https://github.com/biggora/express-useragent#api-highlights).
