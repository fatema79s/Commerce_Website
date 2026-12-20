# E-Commerce Web Application

A storefront built with React and Vite: a product catalogue with search and
product details, a cart and a wishlist, a checkout flow, and user accounts with
billing details stored in Firebase.

The interface is built with Tailwind CSS, the pages are handled by React Router,
and the product list is served by a small Express API that ships with the
project.

---

## Features

- **Catalogue:** a home page with featured products and a product list page.
- **Search:** a shared search context filters the catalogue from the header.
- **Product details:** a details page for the selected product.
- **Cart:** add and remove items, change quantities, and see the running total.
- **Wishlist:** save products and open them later from their own page.
- **Checkout:** a checkout page that uses the saved billing details.
- **Accounts:** sign up, log in, and an account page where billing details and a
  payment method are saved per user in Firestore.
- **Extra pages:** about, contact and a 404 error page.
- **Responsive layout** with a shared layout route for the header and footer.

---

## Tech stack

| Layer | Choice |
| --- | --- |
| UI | React 18 |
| Build tool | Vite 6 |
| Styling | Tailwind CSS 3 |
| Routing | React Router 6 |
| State | React Context providers (cart, wishlist, search, details, user) |
| Auth and data | Firebase 11 (Authentication and Firestore) |
| API | Express 4 serving the product list over `/api/products` |
| HTTP client | axios |

---

## Getting started

```bash
npm install
npm run dev      # starts the Express API on port 5000 and Vite together
npm run build    # production build in dist/
npm run preview  # preview the production build
npm run lint
```

`npm run dev` runs both processes with `concurrently`: `nodemon server.js` for
the API and `vite` for the app.

### Firebase configuration

The Firebase project configuration lives in `src/firebase.js`. To run the app
against your own project, replace that config with the values from your Firebase
console, then enable **Authentication** and **Firestore** in the project.

Billing details are saved to a `users` document keyed by the signed-in user's
uid, with a copy in `localStorage` so the checkout page still works before the
user signs in.

---

## Project structure

```
server.js              Express API that serves the product list
src/
  App.jsx              routes and the provider tree
  firebase.js          Firebase app, auth and Firestore setup
  Pages/               Home, ProductList, Details, Cart, Checkout, Wishlist,
                       Account, Login, SignUp, About, Contact, Error, Layout
  contexts/            cart, wishlist, search, product details and user state
  hooks/               useAuth, useDetails, useFetchProduct, useWishlist
  components/          shared UI such as the product card and the header
  data/                products.json used by the API
  assets/              product images and icons
```

---

## Notes

- The product catalogue comes from `src/data/products.json` through the Express
  API, so the API has to be running for the catalogue to load.
- Account data is per user in Firestore; the cart and wishlist stay in the
  browser for the session.
