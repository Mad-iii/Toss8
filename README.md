# Toss8

> Restaurant website with a menu, a cart and ordering through WhatsApp.

![React](https://img.shields.io/badge/React-TypeScript-61DAFB?logo=react&logoColor=black) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## Features

- Menu with category filters and a page for each item
- Cart that is remembered between visits
- Checkout that sends the order as a WhatsApp message, or calls the restaurant
- Prices in Pakistani rupees, smooth animations, mobile layout

## How ordering works

```mermaid
flowchart LR
    M[Browse the menu] --> P[Item page]
    M --> C[Cart<br/>saved in the browser]
    P --> C
    C --> K[Checkout form]
    K -- order --> W[WhatsApp message<br/>to the restaurant]
    K -- or --> T[Phone call]
```

There is no server and no database. The restaurant receives and confirms orders on WhatsApp.

## Tech stack

React, TypeScript, Vite, React Router, Tailwind CSS, Motion

## Getting started

```bash
git clone https://github.com/Mad-iii/Toss8.git
cd Toss8
npm install
npm run dev        # http://localhost:3000
```

| What to change | Where |
| --- | --- |
| Menu items and prices | `src/data/menu.ts` |
| WhatsApp and phone number | `src/lib/utils.ts` |
| Pictures | See `README_IMAGES.md` |

The variables in `.env.example` came with the starter template and are not used.

## License

MIT. See [LICENSE](LICENSE).
