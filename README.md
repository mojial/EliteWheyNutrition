# EliteWhey Nutrition

A sports nutrition storefront built with **Angular 17**. The application brings a supplement catalogue, product details, shopping cart and customer account flows into one web interface.

## Features

- Browse products across supplement categories, including creatine, protein, amino acids, pre-workouts, vitamins and minerals.
- Navigate category pages and search the catalogue.
- Open individual product detail pages.
- Add and remove products from the shopping cart.
- Choose a shipping option and enter a discount code in the cart.
- Register, sign in and access a customer profile through Firebase Authentication.

## Tech stack

- Angular 17 and TypeScript
- Angular Router
- Angular Material and Angular CDK
- AngularFire and Firebase Authentication
- RxJS
- REST API for product catalogue data

## Run locally

**Requirements:** Node.js and npm.

1. Install the project dependencies:

   ```bash
   npm install
   ```

2. Start the Angular development server:

   ```bash
   npm start
   ```

3. Open [http://localhost:4200](http://localhost:4200).

To create a production build:

```bash
npm run build
```

## Backend and authentication

The frontend requests catalogue data from a separate API at `http://localhost:3000`, including `/products` and `/products/category/:id`. That backend is not included in this repository, so product listings and details require the API to be running separately.

Login and registration use Firebase Authentication. These flows depend on the Firebase project configured for the application.

## Project context

Developed as a final-degree project to practise building a component-based storefront with Angular and TypeScript.

---

[GitHub profile](https://github.com/mojial)