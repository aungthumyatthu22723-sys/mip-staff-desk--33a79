# MIP Staff Desk — Netlify Free deployment (Blueprint v1)

This branch is the release candidate for the first hosted test:

- Repository: `aungthumyatthu22723-sys/mip-staff-desk--33a79`
- Branch: `blueprint/v1-bootstrap`
- Build config: `netlify.toml`
- Publish directory: `app/dist`
- Netlify Functions: `netlify/functions`

The repository's default and production branch is `blueprint/v1-bootstrap`. Keep Netlify's Production Branch set to this exact branch.

## 1. Create the Netlify site

1. Sign in to Netlify and choose the Free plan.
2. Select **Add new project → Import an existing project → GitHub**.
3. Choose `aungthumyatthu22723-sys/mip-staff-desk--33a79`.
4. Select branch `blueprint/v1-bootstrap`.
5. Let Netlify read the root `netlify.toml`. Do not replace its build command, publish directory or functions directory.
6. Start the deploy. A successful deployment should create an HTTPS `*.netlify.app` hostname.

Netlify Free is $0/month with 300 credits per month and a hard limit; the current documentation says there is no auto-recharge on the Free plan. When the allowance is exhausted, deployment/service usage is limited until the next billing cycle. Do not upgrade or enable any paid usage. See the [Netlify credit-based plans](https://docs.netlify.com/manage/accounts-and-billing/billing/billing-for-credit-based-plans/credit-based-pricing-plans/).

## 2. Add environment variables

Open **Project configuration → Environment variables** and add these server-side values. Never put secrets into GitHub files, source code, browser code, or a chat message.

| Variable | Required? | Value |
|---|---|---|
| `FIREBASE_PROJECT_ID` | Yes | `project-e9f6d983-90c8-4917-81e` (from the root `firebase-applet-config.json`) |
| `FIREBASE_SERVICE_ACCOUNT_JSON` | Yes | The complete JSON private-key file for a Firebase service account from the same project |
| `ALLOWED_STAFF_EMAILS` | Yes | Comma-separated, lowercase Google email addresses allowed to call the API. Include the initial administrator account and only approved staff. |
| `ENABLE_GEMINI_AI` | No | Leave unset or set to `false` until the data-privacy decision is made |
| `GEMINI_API_KEY` | No | Only add after deciding to enable Gemini and accepting the Free-tier data terms |

The server now fails closed if the Firebase Admin credential or API allowlist is missing. This is intentional: it prevents the API from being open to every verified Google account.

To create the Firebase service-account key, use **Firebase Console → Project settings → Service accounts → Generate new private key**. Store the downloaded JSON securely and paste its full contents only into Netlify's secret environment-variable field. Never upload it to the repository or send it in chat. Google warns that service-account private keys require strong protection; see [Firebase Admin SDK setup](https://firebase.google.com/docs/admin/setup).

The existing backend checks the ID token and the `ALLOWED_STAFF_EMAILS` list independently of Firestore rules. Add only staff accounts that should use the API.

## 3. Complete Firebase setup

Follow [FIREBASE_SETUP_MY.md](./FIREBASE_SETUP_MY.md) before testing sign-in or case data.

Important:
- Enable Google as a Firebase Authentication provider.
- Add the new `*.netlify.app` hostname to Firebase Authentication's Authorized domains.
- Confirm Firestore has a database whose ID matches the `firestoreDatabaseId` value in the app's config. The app does not automatically use the default database if the configured ID is different.
- Publish the reviewed root `firestore.rules` to that database. Rules are not deployed just because the file is in GitHub.
- The initial bootstrap administrator configured in the source must be controlled by the app owner. If it is not, replace that address privately in the app source and in `firestore.rules` before production use.

## 4. Gemini AI safety and free-tier decision

Gemini is disabled by default in this build. The API only accepts a Gemini key when `ENABLE_GEMINI_AI=true`.

This is deliberate. The app contains document-photo scanning, audio transcription and case-triage features that can send images, audio or case descriptions to Google's Gemini API. Output redaction does not prevent the original request data from being transmitted. Google's Gemini API pricing page states that Free-tier content is used to improve Google products, whereas Paid-tier content is not; the Free tier also has limited model access and rate limits. Do not submit real identity-card/passport photos, NRC numbers, applicant records, staff personal information or confidential government material using a Free-tier key. Use synthetic test data only unless the responsible data owner has approved the processing and terms. See [Gemini API pricing and data-use terms](https://ai.google.dev/gemini-api/docs/pricing).

If you decide to enable Gemini, add both `GEMINI_API_KEY` and `ENABLE_GEMINI_AI=true) in Netlify. Do not enable this merely to make the status indicator turn green.

## 5. Post-deploy checks

After a successful deploy:

1. Open the public HTTPS site and check that the PWA loads.
2. Sign in using a verified Google account.
3. Confirm the account is allowed by both the Firestore staff allowlist and `ALLOWED_STAFF_EMAILS`.
4. Open the Admin Security screen and explicitly enable the staff allowlist, then add only approved staff accounts.
5. Check browser console/network errors and test per-user records using synthetic data.
6. Leave Gemini disabled until the privacy decision is complete.

The web build and TypeScript checks already pass in GitHub Actions on this branch. A live Firebase login, Firestore read/write, or Netlify deployment has not yet been confirmed.

## 6. Android APK is a later release gate

Do not build the final Trusted Web Activity APK until the live HTTPS hostname is known. The TWA package will need the final web origin, Android application ID and signing-certificate fingerprint in `/.well-known/assetlinks.json`. The current branch contains PWA support and icons; no production APK has been generated yet.
