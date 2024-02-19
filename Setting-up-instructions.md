# Setting up instructions
1. Clone the repository: `git clone https://github.com/drd00/aa-group-demeter-frontend.git && cd aa-group-demeter-frontend`.
2. Make sure that npm is installed on your system and that you have navigated to the repository root. 
3. Execute the command `npm install` to install the necessary packages.
4. Configure Firebase authentication. TBD: whether Firebase details should be shared. If this is the case, there is no need to configure Firebase through the Firebase console; you can put the provided `.env.local` file in your project root directory and skip step 5. 
5. Create a file `.env.local` in the repository root folder. In this file, create environment variables corresponding to the Firebase apiKey, authDomain, projectId, storageBucket, messagingSenderId and appId fields, but with the variable names: `VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_AUTH_DOMAIN`, `VITE_FIREBASE_PROJECT_ID`, `VITE_FIREBASE_STORAGE_BUCKET`, `VITE_FIREBASE_MESSAGING_SENDER_ID` and `VITE_FIREBASE_APP_ID`. For example (actual values obfuscated) in `./.env.local`:
	```
	   VITE_FIREBASE_API_KEY=XXXXXXX
	   VITE_FIREBASE_AUTH_DOMAIN=XXXXXX
	   VITE_FIREBASE_PROJECT_ID=XXXXXX
	   VITE_FIREBASE_STORAGE_BUCKET=XXXXXX
	   VITE_FIREBASE_MESSAGING_SENDER_ID=XXXXXX
	   VITE_FIREBASE_APP_ID=XXXXXX
	```
6. Run `npm run dev` to start the development server.