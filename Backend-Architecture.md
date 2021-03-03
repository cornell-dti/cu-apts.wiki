Overview 
- 
The backend is a web app supported by Express in a Node.js runtime environment. Data storage for FAQs is supported by a Firebase database. Files are organized as such in folder `src`: 
- `firebase/`: contains the Firebase configuration and type definitions for the FAQ data. 
- `server.ts`: starts a local development server and defines a route to fetch data from the database.  