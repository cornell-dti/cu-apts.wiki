Overview

- The backend is a web app supported by Express in a Node.js runtime environment. Data storage for FAQs is supported by a Firebase database. Files are organized as such in folder `src`:
- `firebase-config/`: contains the Firebase configuration and type definitions for the FAQ data.
- `server.ts`: starts a local development server.
- [`app.ts`](./endpoints): contains enpoints for getting data and posting to Firebase.
- `auth.ts`: contains a function for authenticating users with their Cornell emails.
