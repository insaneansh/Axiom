# AXIOM

AXIOM is a static number-guessing game hosted on GitHub Pages. Scores are saved
locally by default. To share standings, connect a Firebase Realtime Database.
Firebase has a no-cost Spark plan suitable for a small game; check
[Firebase pricing](https://firebase.google.com/pricing) and stay on Spark
(do not upgrade to Blaze or add billing for this setup).

## One-time setup

1. Sign in with a Google account at the [Firebase Console](https://console.firebase.google.com/).
   Create a project (Google Analytics can be disabled).
2. In **Build → Realtime Database**, click **Create Database** and choose a
   region. The default locked rules are fine for now.
3. In **Build → Authentication → Sign-in method**, enable **Anonymous** and save.
4. Return to **Realtime Database → Rules**. Replace the rules with the contents
   of this repository's `database.rules.json`, then click **Publish**.
5. In **Project settings → General**, copy the **Web API key**. Copy the
   database URL shown on the Realtime Database page as well.
6. In `index.html`, find `FIREBASE_CONFIG` and replace the two empty strings:

   ```js
   var FIREBASE_CONFIG = {
       apiKey: "paste-the-Web-API-key-here",
       databaseURL: "paste-the-Realtime-Database-URL-here"
   };
   ```

   The API key is public configuration for a browser app, not a password. Do
   not put a service-account key or other private credential in the page.
7. Commit and push the change to `main`. GitHub Pages will deploy the shared
   leaderboard. It will show **SHARED · ONLINE** when connected.

The Web API key is intended to be public in a browser app. Database rules let
anyone read standings but only let an authenticated anonymous player write
their own row. Anonymous player identities are stored in that browser; clearing
its site data creates a new identity. Scores are calculated client-side, so
these rules prevent changing other players' rows but cannot make scores
cheat-proof. A small public game should fit the free tier, but Firebase quotas
apply and may change; review the linked pricing before inviting many players.

Without Firebase configuration, the game remains playable and clearly labels
the leaderboard **LOCAL ONLY**.
