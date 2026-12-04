# nodeChallange

An early Express + Firebase prototype from March 2024: a login page, a password-reset flow and
the first experiments with village water-level data. It later grew into
[flood-alert-pe-vgec](https://github.com/kuldeepsinh19/flood-alert-pe-vgec).

The app lives in `my-project/` (Express with EJS views, Firebase Auth and Realtime Database).

## Run it

```bash
npm install                 # root dependencies: express, ejs, firebase
cd my-project
npm install
node app.js                 # http://localhost:3000
```

The Firebase project settings are in `my-project/app.js`; point them at your own Firebase
project to try the login and password reset.

## Routes

| Method | Path | What it does |
|---|---|---|
| GET | `/` | Login page |
| POST | `/login` | Saves the submitted email and password to the Realtime Database (no Firebase Auth check) and redirects to `/home` |
| GET | `/forgot-password` | Password-reset form |
| POST | `/forgot-password` | Sends a Firebase password-reset email |

`my-project/bin/villageData/` holds the water-level helpers (`addVillageValue.js`,
`getVillageValue.js`, `villageRoute.js`); their `/village` route is commented out in `app.js`.

## Known issues

This is a learning prototype, kept for history. Don't deploy it as is:

- `POST /login` does not check the password with Firebase Auth; it writes the email **and the
  plain-text password** to the Realtime Database.
- The `/home` route it redirects to is commented out, so a login ends on a 404.
- `my-project/package.json` still lists unused generator leftovers (`jade`, `firebase-admin`).

The finished version, with these fixed, is
[flood-alert-pe-vgec](https://github.com/kuldeepsinh19/flood-alert-pe-vgec).
