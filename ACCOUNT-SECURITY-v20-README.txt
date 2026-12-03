KROCHLUPIC-UP v20 — ACCOUNT GUARD

Changes in this package:
- Added a local account-binding guard in auth.js. If this browser already has a saved kro-account-uid and a different Firebase UID signs in, the game refuses to silently attach the current local save to that other account.
- The UID marker is written only after the playerAccounts/{uid} transaction succeeds.
- Existing local profile/save keys are not deleted or renamed.
- Service Worker cache version bumped to krohlupic-v126-account-guard.

IMPORTANT SECURITY LIMITATIONS:
This is NOT complete server-side account/game security. Client JavaScript cannot make balances, scores, auction trades, gifts, clan roles, or admin actions trustworthy. The current project still uses legacy profile.id in social paths, and existing Realtime Database rules contain broad public writes. Do NOT replace the current database rules with guessed rules and do NOT disable Anonymous authentication until legacy account migration is designed and tested.

Before publishing:
1. Back up the current live project and database.
2. Test registration, sign-in, sign-out, and sign-in again with a NEW test account.
3. Test legacy progress linking on a separate test browser/profile.
4. Test that signing into a different UID on a browser already bound to another UID shows a clear warning and does not attach the old save.
5. Check Firebase Realtime Database rules and Authentication providers before any production security-rule change.

No Cloud Functions or server-side validation were added in this package. Do not describe this version as fully secured until those server-side controls and restrictive rules are implemented and tested.
