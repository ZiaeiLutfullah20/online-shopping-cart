# Online Shopping Cart

A responsive clothing shopping-cart application built with React and Vite. Users can browse products, add them to a cart, adjust quantities, and review their selected items.

## Features

- Browse a collection of clothing products
- Add products to the shopping cart
- Increase or decrease item quantities
- Remove items from the cart
- View the cart in a modal
- Manage cart state with React Context

## Built with

- React
- Vite
- JavaScript (JSX)
- CSS

### Prerequisites

Install [Node.js](https://nodejs.org/) (version 18 or newer is recommended).

### Installation

1. Clone the repository:

   git clone https://github.com/YOUR-USERNAME/online_shopping_cart.git

2. Open the project folder:

   cd online_shopping_cart

3. Install dependencies:

   npm install

4. Start the development server:

   npm run dev

5. Open the local URL shown in the terminal, usually `http://localhost:5173`.

## Project structure

src/
├── components/ # Header, shop, products, and cart UI
├── store/ # Shopping-cart Context and state logic
├── assets/ # Product images
├── dummy-products.js # Product data
├── App.jsx # Main application component
└── main.jsx # Application entry point
