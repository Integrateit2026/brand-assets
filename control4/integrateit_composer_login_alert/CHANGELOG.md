# Changelog — IntegrateIT Composer Login Alert

## [0.1.1] - 2026-11-27
- Session-aware alerts: one alert per Composer session (sliding window), and a logout line closes the session so an immediate reconnect alerts again.
- Reads every byte of a log burst up to 1 MB per poll in 64 KB chunks (was a single 64 KB read), and detects log rotation by content as well as by size.
- Trusted Accounts also accepts source IP addresses. Clear Login History now resets the login count.
- Capture Log Sample lists every controller log file with its Composer line count, so the right Log File can be chosen on the first install.
- Alerts are license-gated at the moment they fire, so an unlicensed Strict controller never builds a backlog to replay later; the file directory is handed back to SANDBOX after every read.

## [0.1.0] - 2026-11-26
- First release candidate. Tails the controller's Director log through the documented LOGGING alias and reports Composer sign-ins as Control4 events, variables and an optional JSON webhook.
- Trusted Accounts list records your own team's logins without firing the alert event.
- Repeat suppression, rotation-safe incremental tail, persistent login history, Capture Log Sample and Send Test Alert actions.
