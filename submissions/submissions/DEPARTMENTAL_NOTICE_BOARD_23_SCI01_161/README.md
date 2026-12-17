
# ABUAD CS Notice Board

DEPLOYMENT LINK: departmental-notice-board.vercel.app

Departmental notice board for the Department of Computer Science, Afe Babalola University, Ado-Ekiti. Students read official announcements. The departmental office publishes them. The project is the practical for _Building Web Applications: Web Application Security, Testing, Deployment and Review_.

Built by [Abdullahi Yahaya Mana](https://abdullahimana.netlify.app/).

## Objectives

- Replace the corridor board with one official copy.
- Keep drafts, scheduled notices, and expired notices off the student board.
- Enforce student and administrator roles in the data layer, not only in the buttons.
- Record office actions.
- Show the security measures that the code actually applies.

## Stack

- React, TypeScript, TanStack Start, Tailwind CSS
- Zod for registration validation
- No SQL. The document model matches Cloud Firestore
- Embedded ledger for local review, Firebase Authentication and Firestore rules for a Cloud project
- Vitest is not used. Tests run with Node's test runner

The embedded ledger is a deliberate substitute for a database server in this preview. It uses the same collections a Firestore project would: users, categories, announcements, attachments, reads, bookmarks, and audits. Passwords in that ledger are PBKDF2 hashes. A connected Firebase project does not store passwords in Firestore at all.

## Features

- Public landing page with the latest visible notices only
- Student registration, sign-in, sign-out, profile, password change
- Board with search, category, priority, date range, sort, and pagination
- Pinned notices, deadlines, unread state, saved notices, attachments
- Office: create, edit, delete, pin, schedule, expire, archive
- Categories, people (role and suspension), audit record
- Security notes and project review inside the application

## Roles

| Role          | Can do                                                                                 |
| ------------- | -------------------------------------------------------------------------------------- |
| Student       | Read visible notices, save them, edit their own profile                                |
| Administrator | Everything a student can do, plus publishing, people, categories, and the audit record |

Registration always creates a student. A `role` field on the registration payload is ignored. A lecturer role can be added later by extending the permission check in `src/lib/board/engine.ts`. It is not a separate account type yet.

## Demonstration accounts

| Person              | Email                       | Password     |
| ------------------- | --------------------------- | ------------ |
| Departmental office | office@cs.abuad.edu.ng      | Office#2026  |
| Abdullahi Mana      | abdullahi.mana@abuad.edu.ng | Student#2026 |

## Project layout

```text
src/lib/notice/domain.ts     validation, visibility, upload checks
src/lib/board/engine.ts      authorization and ledger operations
src/lib/board/seed.ts        demonstration notices
src/routes                   screens
firestore.rules              production authorization
storage.rules                production file rules
src/lib/notice/domain.test.ts
src/lib/board/engine.test.ts
```

## Run locally

```bash
npm install
npm run dev
```

The development server listens on port 8081.

There is no `.env` file. Firebase web keys are entered on the Firebase screen inside the office account and are not secret in the way a service account is. Do not put a service account in the browser.

## Scripts

| Command             | Purpose                 |
| ------------------- | ----------------------- |
| `npm run dev`       | Development server      |
| `npm run build`     | Production build        |
| `npm run typecheck` | TypeScript              |
| `npm test`          | Unit and security tests |

## Security

See the Security page in the app for the measures that are implemented.

- PBKDF2-SHA256, 150,000 iterations, random salt
- Generic sign-in errors
- Ten failures per email per fifteen minutes
- Eight-hour sessions
- Role checks on every office operation
- Notice text rendered as text
- Upload type checked from bytes; 600 KB; path characters removed from names
- Firestore rules reject student writes and self-promotion
- `X-Content-Type-Options`, `Referrer-Policy`, `X-Frame-Options`, and `Permissions-Policy` on deploy

Not claimed:

- The browser ledger can be edited by the person whose browser it is. Production must use the Firestore rules.
- SQL injection does not apply because there is no SQL. Search text is not parsed as a query.
- There is no SQL database to back up. Export Firestore from the Firebase console, or schedule a managed export. Keep that export somewhere other than the app server.

## Firebase deployment

1. Create a Firebase project and a web app.
2. Enable Email/Password authentication.
3. `firebase deploy --only firestore:rules,storage` using `firebase.json`.
4. Create the office user in Authentication.
5. In Firestore, create `users/{uid}` with `role: "admin"` and `status: "active"`. The rules do not let a user grant themselves that role.
6. Paste the web config on the Firebase screen to confirm the keys initialize.

The running preview does not switch its ledger to Firestore automatically. Doing that without deployed rules would let the browser write freely. The rules file is the production control.

## Hosting

Build with `npm run build`. The host should terminate HTTPS. Set the security headers already listed in `vercel.json` if the host does not read that file. Do not print stack traces to users; the error page shows `error.message` only.

## Testing

`npm test` runs the repository checks and the notice-board checks. The last notice-board run in this project was 26 passed, 0 failed. The Review page lists those cases. Do not mark a row as passed unless that command has been run.

## Limitations

- Attachment cap is 600 KB so a file can fit in a Firestore document.
- Full-text search on Firestore is a literal match in the repository after a constrained read. The embedded ledger filters before it returns a page, which is what the tests cover.
- One administrator must remain active.

## Author

Abdullahi Yahaya Mana — https://abdullahimana.netlify.app/

# departmental-notice-board
