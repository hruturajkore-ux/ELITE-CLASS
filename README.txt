ELITE CLASS - make the check-in code work on different phones

Teacher and students use different phones, so the app needs one shared place to keep the live check-in.
Use a free Firebase Realtime Database:


1. Go to console.firebase.google.com and sign in with a Google account.
2. Add project (any name). You can turn off Google Analytics.
3. Left menu: Build > Realtime Database > Create Database. Choose a location, then Start in TEST MODE.
4. Copy the database URL shown at the top (it looks like https://xxxx-default-rtdb.firebaseio.com).
5. Open config.js in this folder and put the URL between the quotes after window.FB_URL=
6. Upload the whole folder to your host again (Netlify, GitHub Pages, Tiiny Host).

Test mode lets anyone with the URL read and write the database for 30 days. It only holds the live check-in, but do not share the database URL outside your class.


