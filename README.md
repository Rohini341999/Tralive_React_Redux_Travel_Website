# Tralive — React + Redux Travel Website

![React](https://img.shields.io/badge/React-17-61DAFB)
![Redux](https://img.shields.io/badge/Redux-state-764ABC)
![Firebase](https://img.shields.io/badge/Firebase-auth-FFCA28)
![Sass](https://img.shields.io/badge/Sass-styling-CC6699)

A travel-package browsing site with destination pages, package details, a shopping cart,
and Firebase authentication. Built with React class components, Redux, React Router, and
Sass.

---

## Features

- Destination explorer with curated travel packages.
- Package detail pages with itinerary, hotels, flights, and pricing.
- Redux cart: add/remove packages, quantity controls, and totals.
- Firebase email/password auth and a sign-in/sign-up page.
- Persisted user state via `redux` + Firebase `onAuthStateChanged`.
- Responsive layout with custom SVG icons and Sass styles.

## Tech stack

| Concern | Library |
|---------|---------|
| UI | React 17, React Router 5 |
| State | Redux, react-redux |
| Auth | Firebase Auth |
| Styling | Sass/CSS |
| Data | Static package data in `src/redux/travel-packages` |

## Run it

```bash
npm install
npm start          # http://localhost:3000
```

Create a Firebase project and replace the config in
`src/firebase/firebase.utils.js` with your own keys. Enable Email/Password auth and a
Firestore `users` collection.

## Project structure

```
src/
├── App.js
├── components/            # Navbar, Footer, cards, icons
├── container/             # pages: home, explore, more-info, auth
├── redux/
│   ├── store.js
│   ├── cart/
│   ├── user/
│   └── travel-packages/
└── firebase/firebase.utils.js
```

## Notes

- Package data is static; there is no booking backend.
- The committed Firebase config is a client key, but you should still use your own
  project and restrict API-key usage in Google Cloud.
- Cart state is not persisted across reloads.

## Author

**Rohini Koli**

- GitHub: [@Rohini341999](https://github.com/Rohini341999)
