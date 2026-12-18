# Scorely Admin (separate site)

This folder is your private admin site. It is NOT part of the public Scorely site. It connects to the same Firebase database, so anything you publish here appears on Scorely instantly.

## 1. Create the Firebase project
1. Go to console.firebase.google.com, tap **Create a project**, name it (for example "scorely"), and turn Google Analytics off.
2. Open **Build > Firestore Database > Create database**. Choose the closest region listed (it cannot be changed later) and start in **production mode**.

## 2. Create your admin login
1. Open **Build > Authentication > Get started > Email/Password**, enable it and save.
2. In the **Users** tab, tap **Add user** and enter your email and a strong password.
3. Copy the **User UID** shown next to that user.
4. Optional: in Authentication settings, turn off new sign-ups if you see that option.

## 3. Lock the database
Open **Firestore Database > Rules**, replace everything with this, paste your UID in, and tap **Publish**:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /catalog/{doc} {
      allow read: if true;
      allow write: if request.auth != null && request.auth.uid == "PASTE_YOUR_ADMIN_UID";
    }
  }
}
```

Everyone can read your products. Only your account can change them. These rules protect your store, so do not skip this step.

## 4. Connect this folder
1. Open **Project settings** (gear) > **General** > **Your apps** and tap the web icon (`</>`). Register the app and copy `apiKey`, `authDomain`, `projectId` and `appId`.
2. Paste them into `firebase-config.js` in this folder.
3. Also paste the SAME `firebase-config.js` into the public site folder.
4. Put your public Scorely address in `SCORELY_SITE_URL` (you get it after step 5).

## 5. Deploy as two separate sites
1. On Netlify or Vercel, deploy the **public site folder** as one site (for example `scorely.netlify.app`, or your own domain).
2. Deploy THIS admin folder as a second, separate site (for example `scorely-admin.netlify.app`). Use an address that is hard to guess.
3. In Firebase, open **Authentication > Settings > Authorized domains** and add the admin site's domain.
4. Put the public site address into `SCORELY_SITE_URL` in this folder's `firebase-config.js`, then deploy this folder again.

## 6. First publish
1. Open your admin site address and sign in.
2. You will see the sample products. Replace them with your real products, then tap **Publish changes**.
3. Refresh your Scorely site. It now shows your live products.

## Good to know
- The public site has no link to the admin. Only you know the admin address.
- Sign-in does not work when the page is opened as a file on your device. Use the deployed admin address.
- `products.js` is only a fallback and a starting list. Use **Download backup** in the admin now and then, and replace `products.js` in the public site folder with it.
- Preview images and free samples belong in the PUBLIC site folder (`previews/jamb-physics-1.jpg`, `samples/physics.pdf`), not here.
- If publishing says "Not allowed", the UID in your Firestore rules is wrong.
