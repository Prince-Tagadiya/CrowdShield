# Credential configuration

Real credentials must be supplied through untracked local environment files or deployment environment settings. Copy the applicable `.env.example` file and supply values outside Git.

Rotate/revoke any genuine credential that was previously committed. Removing it from the latest source does not remove old Git commits, backup branches, forks, caches or existing deployed bundles.

Browser Firebase/Maps configuration is public by design: restrict keys and enforce backend/Firebase authorization rules. Never put server-only Gemini, payment, database, signing or authentication secrets into VITE_*, REACT_APP_* or NEXT_PUBLIC_* variables.

Supply the Dockerfile public VITE_* build arguments explicitly and set GEMINI_API_KEY only in the runtime server environment. Client AI features needing a server secret must use a server endpoint.
