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
