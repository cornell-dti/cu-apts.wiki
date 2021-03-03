Overview 
- 
The web app is supported by a Express/Node.js backend using a Firebase database and a React frontend that fetches data from the backend. 
The overall architecture can be visualized as such: 
```
[Frontend]: (subscribes to data) 
- Handles user input, e.g. searching on FAQ/review pages.                             
- Displays FAQ/review data.                                    
  /\                                               
  | 
  |
  |
[Backend]: (retrieves data from Firebase)
- Supports database access. 
```
## Available Scripts
- `yarn start` in the root directory `cu-apts/` runs the backend and frontend together on a local development server. The React app displays FAQ/review data from the database. 
- `yarn start` in directory `frontend/` runs the frontend only. Note: without the backend running, the FAQ page will forever display a spinner because the FAQ data will not be populated. 
- `node server.ts` in directory `backend/` runs the backend only. 