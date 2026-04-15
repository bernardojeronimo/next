# 🛒 DEISIS Shop — Next.js E-Commerce Application

An e-commerce web application built with **Next.js 15**, **React 18**, and **Tailwind CSS**. The app consumes the [DEISIS Shop API](https://deisishop.pythonanywhere.com/) to display products, manage a shopping cart, and process purchases — all with a responsive, modern UI.

---

## 📋 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [API Endpoints](#-api-endpoints)
- [JSON Examples](#-json-examples)
- [Available Scripts](#-available-scripts)
- [Deployment](#-deployment)
- [Author](#-author)

---

## ✨ Features

- **Product Catalog** — Browse products fetched from an external REST API with images, descriptions, prices, and ratings.
- **Shopping Cart** — Add, remove, and update product quantities with a persistent cart (saved in `localStorage`).
- **Search & Filters** — Search products by name or description, filter by category, and sort by price.
- **Checkout Flow** — Complete purchases with support for student discounts and coupon codes.
- **Technologies Showcase** — A dedicated page displaying the technologies used in the project.
- **Responsive Design** — Fully responsive layout built with Tailwind CSS utility classes.
- **Client-Side Data Fetching** — Uses [SWR](https://swr.vercel.app/) for efficient data fetching with caching and revalidation.

---

## 🛠 Tech Stack

| Technology | Version | Purpose |
|---|---|---|
| [Next.js](https://nextjs.org/) | 15.0.3 | React framework with App Router, API routes, and SSR |
| [React](https://react.dev/) | ^18.3.1 | UI component library |
| [TypeScript](https://www.typescriptlang.org/) | ^5 | Static type checking |
| [Tailwind CSS](https://tailwindcss.com/) | ^3.4.1 | Utility-first CSS framework |
| [SWR](https://swr.vercel.app/) | ^2.2.5 | React hooks for data fetching |
| [ESLint](https://eslint.org/) | ^8 | Code linting |
| [PostCSS](https://postcss.org/) | ^8 | CSS processing |

---

## 📁 Project Structure

```
next/
├── app/
│   ├── api/
│   │   ├── buy/route.ts          # POST proxy to the external buy endpoint
│   │   └── products/route.ts     # GET proxy to the external products endpoint
│   ├── models/
│   │   └── interfaces.ts         # TypeScript interfaces (Product, CartItem, etc.)
│   ├── produtos/
│   │   ├── Card.tsx              # Product card component
│   │   └── page.tsx              # Products listing page (client component)
│   ├── tecnologias/
│   │   ├── Card.tsx              # Technology card component
│   │   └── page.tsx              # Technologies showcase page
│   ├── globals.css               # Global styles
│   ├── layout.tsx                # Root layout (Header + Footer)
│   └── page.tsx                  # Home page
├── components/
│   ├── Cart/
│   │   ├── Btn.tsx               # Floating cart button with item count badge
│   │   ├── Cart.tsx              # Cart modal with item list and totals
│   │   └── Item.tsx              # Individual cart item row
│   ├── Footer/
│   │   ├── Footer.tsx            # Footer component
│   │   └── Footer.module.css     # Footer styles
│   ├── Header/
│   │   ├── Header.tsx            # Navigation header with dynamic title
│   │   └── Header.module.css     # Header styles
│   ├── SearchBar/
│   │   ├── CategoryFilter.tsx    # Category dropdown filter
│   │   ├── FilterBar.tsx         # Combined filter bar component
│   │   ├── SearchFilter.tsx      # Text search input
│   │   └── SortFilter.tsx        # Price sort dropdown
│   └── hooks/
│       ├── useFilters.ts         # Custom hook for category, sort, and search filtering
│       └── useSearch.ts          # Custom hook for text search
├── private/
│   └── data/
│       └── tecnologias.json      # Local JSON data for the technologies page
├── public/                       # Static assets (images, SVGs, fonts)
├── next.config.js                # Next.js configuration (allowed image domains)
├── tailwind.config.js            # Tailwind CSS configuration
├── tsconfig.json                 # TypeScript configuration
├── package.json                  # Dependencies and scripts
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) **v18** or later
- [npm](https://www.npmjs.com/), [yarn](https://yarnpkg.com/), [pnpm](https://pnpm.io/), or [bun](https://bun.sh/)

### Installation

```bash
# Clone the repository
git clone https://github.com/bernardojeronimo/next.git
cd next

# Install dependencies
npm install
```

### Running the Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

| Route | Description |
|---|---|
| `/` | Home page with a welcome message |
| `/produtos` | Product catalog with cart, search, and filters |
| `/tecnologias` | Technologies showcase |

---

## 🔌 API Endpoints

The application defines two internal API routes that act as proxies to the external [DEISIS Shop API](https://deisishop.pythonanywhere.com/):

### `GET /api/products`

Returns the full list of products.

### `POST /api/buy`

Submits a purchase order to the external API.

**Request body:**

```json
{
  "products": [1, 1, 3],
  "student": true,
  "coupon": "DISCOUNT10",
  "name": "Bernardo"
}
```

**Successful response:**

```json
{
  "totalCost": "45.50",
  "reference": "REF-123456789",
  "message": "Compra realizada com sucesso!"
}
```

**Error response:**

```json
{
  "error": "Invalid coupon code"
}
```

---

## 📦 JSON Examples

### Product

Each product returned by the API follows this structure:

```json
{
  "id": "1",
  "title": "Fjallraven - Foldsack No. 1 Backpack",
  "category": "men's clothing",
  "price": 109.95,
  "description": "Your perfect pack for everyday use and target for weekend getaways.",
  "image": "https://fakestoreapi.com/img/81fPKd-2AYL._AC_SL1500_.jpg",
  "rating": {
    "rate": 3.9,
    "count": 120
  }
}
```

### Technology

Each entry in the local technologies dataset:

```json
{
  "title": "Next.js",
  "image": "/images/tecnologias/nextjs-logo.png",
  "description": "Framework React que oferece renderização do lado do servidor, geração de sites estáticos e outras otimizações de desempenho.",
  "rating": 4.8
}
```

### Cart Item

A product in the shopping cart includes a quantity field:

```json
{
  "id": "1",
  "title": "Fjallraven - Foldsack No. 1 Backpack",
  "category": "men's clothing",
  "price": 109.95,
  "description": "Your perfect pack for everyday use and target for weekend getaways.",
  "image": "https://fakestoreapi.com/img/81fPKd-2AYL._AC_SL1500_.jpg",
  "rating": {
    "rate": 3.9,
    "count": 120
  },
  "quantity": 2
}
```

---

## 📜 Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Build the application for production |
| `npm start` | Start the production server |
| `npm run lint` | Run ESLint to check for code issues |

---

## 🌍 Deployment

The easiest way to deploy this application is with [Vercel](https://vercel.com/), the platform built by the creators of Next.js:

1. Push your code to a GitHub repository.
2. Import the project on [Vercel](https://vercel.com/new).
3. Vercel automatically detects Next.js and configures the build settings.
4. Your application is live!

For other deployment options, see the [Next.js Deployment Documentation](https://nextjs.org/docs/app/building-your-application/deploying).

---

## 👤 Author

**Bernardo Jerónimo**

---

## 📄 License

This project is private and not licensed for redistribution.
