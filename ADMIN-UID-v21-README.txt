KROCHLUPIC-UP v21 — ADMIN UID GATE

Changes:
- Admin UI allowlist now checks Firebase Authentication UID, not the legacy profile.id.
- LocalStorage and promo-state flags no longer grant admin UI access.
- Service Worker cache bumped to krohlupic-v127-admin-uid.

Configured admin Firebase Auth UID:
PEP6vCPNQtPsEmxQgl1H3PwDd8N2

IMPORTANT:
This is only the client-side admin UI gate. It is NOT sufficient server-side security by itself. Before publishing, update Realtime Database Rules so admin/boost, admin/events/current, and admin/messages writes require auth != null && auth.uid === this UID. The current rules you supplied still allow public writes in many other game areas (users, clans, auction, leaderboard, seasons, gifts, etc.). This package does not secure those systems or prevent score/currency tampering.

The `gift` command performs writes under `users`; because the current users rules are public-write, that command is NOT protected by the admin path rules alone. Do not treat global gifts as secure until a trusted server-side function is implemented.

Testing performed: archive integrity and JavaScript syntax checks only. Firebase runtime behavior and live database rules were not tested. Back up the project and database before deployment.
