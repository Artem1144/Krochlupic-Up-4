KROCHLUPIC-UP v21 — ADMIN UID + RULES PATCH

Changes:
- Fixed the active admin console in social.js (loaded by index.html) to check Firebase Authentication UID.
- Updated duplicate admin implementations in modules.js and modules_admin.js for consistency.
- Removed legacy localStorage/promo unlock as a source of admin privileges.
- Re-checks the admin button after Firebase Auth initialization.
- Bumped Service Worker cache to v128.
- Added FIREBASE-ADMIN-RULES-v21.txt with the exact admin rules object to merge into Realtime Database Rules.

Configured admin UID: PEP6vCPNQtPsEmxQgl1H3PwDd8N2

Testing: JavaScript syntax and archive integrity only. No live Firebase project was accessed or modified. You must publish the Rules object yourself in Firebase Console. The rest of the database is NOT secured: existing rules still permit public writes in multiple game areas. The gift command also remains dependent on public writes to users/$uid/pendingCoins and needs a trusted backend for proper protection.
