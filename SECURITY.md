# Security Policy

## Reporting a vulnerability

Please do not open a public issue for security problems.

Use GitHub's private vulnerability reporting: open the **Security** tab of the affected repository and choose **Report a vulnerability**. Include what you found, how to reproduce it and the affected version.

We will acknowledge your report, keep you updated while we investigate and credit you in the fix if you wish.

## Supported versions

Dagpath has no stable release yet. Until `1.0`, only the latest `main` is supported.

## Scope

Of special interest: authentication and sessions, permission checks and row-level isolation between workspaces, the sync API, and anything that exposes data from another user.
