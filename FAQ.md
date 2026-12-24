# FAQ

> Reviewed 2026-12-24 against express-useragent 2.4.1.

## Which Node.js versions are supported?

Node.js 18 or newer.

## Does the package support browser builds?

Yes. The package publishes readable and minified IIFE bundles under `dist/browser/`; bundlers can also use the ESM entry point.

## How do I use it with Express?

Import the `express` middleware export and register `app.use(useragent())`. The middleware populates `req.useragent` and `res.locals.useragent`.
