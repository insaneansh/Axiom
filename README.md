# AXIOM

AXIOM is a static number-guessing game hosted on GitHub Pages. Scores are saved
locally by default. To share standings across players, connect a Firebase
Realtime Database:

1. Create a Firebase project at [Firebase Console](https://console.firebase.google.com/).
2. In **Build → Realtime Database**, create a database.
3. In **Build → Authentication → Sign-in method**, enable **Anonymous**.
4. In the database **Rules** tab, paste the contents of `database.rules.json` and publish them.
5. In **Project settings → General**, copy the Web API key and Realtime Database URL
   into `FIREBASE_CONFIG` near the top of the script in `index.html`:

   ```js
   var FIREBASE_CONFIG = {
       apiKey: "YOUR_WEB_API_KEY",
       databaseURL: "https://YOUR_DATABASE.REGION.firebasedatabase.app"
   };
   ```

6. Commit and push the change to `main`. GitHub Pages will deploy the shared leaderboard.

The Web API key is intended to be public in a browser app. Database rules let
anyone read standings but only let an authenticated anonymous player write
their own row. Anonymous player identities are stored in that browser; clearing
its site data creates a new identity. Scores are calculated client-side, so
these rules prevent changing other players' rows but cannot make scores
cheat-proof.

Without Firebase configuration, the game remains playable and clearly labels
the leaderboard **LOCAL ONLY**.
