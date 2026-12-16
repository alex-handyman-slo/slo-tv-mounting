# Calendar access control — staging instructions

This branch is not production-ready until Firebase Authentication and Realtime Database rules are configured and tested. Do not merge before completing the steps below.

## Prepare Firebase
1. Open https://console.firebase.google.com/project/alex-calendar-b4f04/overview using the project owner's Google account.
2. In Project settings > Your apps, register or select the Web app. Copy its public web config into calendar-auth-config.js. Never commit a service-account key, a password, or a guest invite token.
3. In Authentication > Sign-in method enable Google and Email/Password. The verified Google account aristorh@gmail.com is configured as the calendar owner; other Google users have no access unless separately allowed. Under Settings > Authorized domains allow alex-handyman-slo.github.io if required. The owner can sign in with Google; a separate admin account using email/password is optional. iPhone Passwords can autofill the password with Face ID; this is not a native WebAuthn passkey.
4. The owner can use the in-calendar Access panel to create a guest invite and revoke it later. If provisioning manually, create the guest account: generate an unpredictable 32-character lowercase hexadecimal token (16 random bytes) using a secure random generator. Its Firebase Auth email is guest-<first 16 characters>@calendar.invalid and its password is the full token followed by the four-digit PIN (no separator). Provide the guest the secret invitation URL ending in calendar.html#invite=<full token> and the PIN separately. Do not commit or log the token. Four digits alone are not sufficient protection. Use a different token per guest.
5. Back up existing Realtime Database data and rules privately (do not commit client data). Review existing paths and callers before replacing the rules.
6. For an optional non-Google admin account, in Realtime Database > Data, create calendarAccess/<ADMIN_UID> with {"role":"admin","name":"Александр","enabled":true}. For a manually provisioned guest, create calendarAccess/<GUEST_UID> with {"role":"guest","name":"Гость","enabled":true,"canView":true,"canAdd":true,"canEditOwn":true}. Use actual Auth UIDs, not emails.
7. In a Firebase emulator or separate test Firebase project, verify the draft rules and UI with sample records and the cases below. Test both the authenticated and unauthenticated database access directly, not just the button visibility.
8. Coordinate deployment: publish the verified rules from calendar.database.rules.json and deploy the code after the admin and guest accounts are ready. Old calendar clients should fail closed once rules are published. Never revert to public database rules just to make an old client work.

## Required checks
- Logged-out read/write of jobs is denied.
- Authenticated user with no enabled role is denied.
- Admin reads and updates both roles' records, including old records without ownership fields.
- Guest reads calendar data, creates a guest-owned record, edits/deletes that own record, cannot edit/delete an owner record or change ownership fields to impersonate admin. Cross-role multi-day writes are denied atomically.
- Disabling the guest's access revokes new reads/writes.
- Existing calendar data is not migrated or deleted by deployment.
- Owner dots remain circular; guest dots are square with the same status colors. Guest work is excluded from owner's revenue totals.
- Verify on iPhone and desktop with independent accounts, and after refresh/logout.
- A current design decision: the guest has read access to full calendar record contents (client names, contacts, prices, notes, photos) because the shared jobs tree is read as a whole. If only availability should be visible, redesign the data tree with a separate redacted schedule and different read rules before granting access.

## Status
Web app registration and Firebase SDK configuration are complete. Authentication provider activation, database rule deployment, and live end-to-end verification are still outstanding.
