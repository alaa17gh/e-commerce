# 🛒 E-commerce Store

A modern, responsive online store built with **React, TypeScript and Tailwind CSS**, with global state managed by **Zustand**.

🔗 **Live demo:** https://alaa17gh.github.io/e-commerce/

## Features
- 🛍️ Product catalog with product detail pages
- 🔍 Live search, category filters (Footwear, Bags, Accessories) and price sorting
- 🧺 Shopping cart: add, remove and update quantities — saved in localStorage, so it survives a page refresh
- 🏷️ Promo codes at checkout (try `SAVE10` or `SAVE20`)
- 📦 Checkout form and order confirmation page
- 🌙 Dark / light mode
- 📱 Fully responsive, mobile first

## Tech stack
| | |
|---|---|
| UI | React 19, TypeScript |
| Styling | Tailwind CSS 4 |
| State | Zustand (with `persist` middleware) |
| Routing | React Router |
| Build | Vite |

## Project structure
```
src/
├── components/   # Navbar, ProductCard
├── data/         # Product data
├── pages/        # Shop, Product, Cart, Checkout, OrderConfirmed
└── store/        # cartStore, themeStore (Zustand)
```

## Run locally
```bash
git clone https://github.com/alaa17gh/e-commerce.git
cd e-commerce
npm install
npm run dev
```

---
Built by [Alaa Aljanaby](https://alaa17gh.github.io/Alaa-Portfolio) · [LinkedIn](https://www.linkedin.com/in/alaa-aljanaby)
