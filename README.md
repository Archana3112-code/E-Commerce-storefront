# ShopEasy - E-Commerce Storefront (React)

A responsive online shopping website built with React and Vite. Products come from the free [Fake Store API](https://fakestoreapi.com).

## Main Features

- Browse all products fetched from the API (loading and error messages included)
- Search products by title while typing
- Filter by category (categories also fetched from the API)
- Sort by price (low to high / high to low)
- Product details page (`/product/:id`)
- Shopping cart with add, increase, decrease (minimum 1), remove, item totals and grand total
- Live cart count badge in the navbar
- Cart saved in LocalStorage (survives page refresh)
- 404 page for unknown URLs
- Responsive design for mobile, tablet and desktop (no UI frameworks)

## Technologies Used

React, Vite, React Router DOM, React Context API, JavaScript (ES6+), HTML5, CSS3 (Flexbox, Grid, media queries), Fake Store API, LocalStorage, Git and GitHub

## Folder Structure

```
ecommerce-store/
├── public/
├── src/
│   ├── components/   Navbar, ProductCard, Footer, Loading
│   ├── pages/        Home, ProductDetails, Cart, NotFound
│   ├── context/      CartContext.jsx
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── index.html
├── package.json
├── .gitignore
└── README.md
```

## Installation

```bash
npm install
npm run dev
```

Then open the local address shown in the terminal (usually http://localhost:5173).

To create a production build: `npm run build`

## Screenshots

(Add screenshots of Home, Product Details and Cart pages here)

## Links

- GitHub repository: (add link)
- Live deployment: (add link)

## AI Assistance Acknowledgement

An AI assistant (Claude by Anthropic) helped generate the first version of the code and explained the concepts. I studied, tested and ran the project myself.

My own work: (write what YOU did, e.g. changed colours and layout, tested all features, fixed bugs, deployed the site)

## Author

(Your name, register number, college, course)
