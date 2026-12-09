# Nice Gadgets: Online Store

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![SCSS](https://img.shields.io/badge/SCSS-CC6699?style=for-the-badge&logo=sass&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)

## Introduction

Welcome to **Nice Gadgets**, an online store for phones, tablets and accessories built with React and TypeScript. Users can browse the catalog, search for products, sort and paginate lists, view product details, and manage a cart and favorites. The cart and favorites are saved between visits. The site supports light and dark themes and works on mobile, tablet and desktop.

🔗 [Live demo](https://roma-yamshchikov.github.io/nice-gadgets-catalog/)

## Preview

| | Mobile | Tablet | Desktop |
|---|---|---|---|
| **Dark** | ![Mobile dark](screenshots/mobile-dark.webp) | ![Tablet dark](screenshots/tablet-dark.webp) | ![Desktop dark](screenshots/desktop-dark.webp) |
| **Light** | ![Mobile light](screenshots/mobile-light.webp) | ![Tablet light](screenshots/tablet-light.webp) | ![Desktop light](screenshots/desktop-light.webp) |

## Key Features

- **Home page:** an auto-playing banner slider plus *Brand new models* and *Hot prices* sliders and a *Shop by category* block.
- **Catalog pages** (`/phones`, `/tablets`, `/accessories`): sorting by newest, name or price, pagination, and a choice of items per page. All of these are stored in the URL, so a page can be shared or reloaded without losing its state.
- **Search:** find products from the header.
- **Product details:** an image gallery, color and capacity options, tech specs, breadcrumbs, a Back button and a *You may also like* slider.
- **Cart:** add and remove products, change quantities, and see the total price and item count update automatically.
- **Favorites:** add products to favorites from any product card.
- **Persistence:** the cart and favorites are saved in `localStorage`.
- **Light / dark theme:** switch themes from the header.
- **Responsive design:** the layout adapts to mobile, tablet and desktop.
- **Loading, error and empty states:** a loader while data is fetched, an error message with a reload button, and messages for empty lists and pages that do not exist (404).

## Performance & Accessibility

PageSpeed Insights: **99 / 100 / 100 / 100** (mobile), **100 / 100 / 100 / 100** (desktop)

What I did to improve it:

- Converted banner images to **WebP** and removed unused images.
- Converted fonts from OTF to **WOFF2** with a Latin and Cyrillic subset, about 85% smaller. Fonts use `font-display: swap` and are preloaded.
- Gave the first banner image high fetch priority, because it is the largest element on the first screen, and set product card images to load lazily.
- Added `aria-label` to icon-only buttons and `alt` text to banner links.
- Adjusted secondary text and accent colors to meet WCAG contrast requirements.
- Made touch targets on mobile at least 24×24 px.

## Challenges

1. **Keeping page state in the URL:** sorting, pagination and items per page are stored in search params. Default values (`page=1`, `perPage=all`) are not added to the URL, so links stay clean.
2. **Sharing the cart and favorites across pages:** I used React Context so every page reads the same data, and wrote a custom `useLocalStorage` hook so the data survives a page reload.
3. **Theme switching:** all colors are CSS custom properties defined in `:root` and `[data-theme='light']`, so switching the theme changes one attribute instead of restyling every component.

## Technologies Used

- **React 18:** for building the UI
- **TypeScript:** for type safety
- **SCSS Modules:** for component-scoped styles
- **React Router v6:** for routing and URL search params
- **Context API + localStorage:** for the cart and favorites
- **Vite:** for bundling and the local development server
- **ESLint, Stylelint, Prettier:** for code quality
- **Git & GitHub Pages:** for version control and hosting

## Design

- [Figma design: Dark theme](https://www.figma.com/design/WMdJ24eHk4EkSr25mrt7Y2/Phone-catalog--V2--Original-Dark)
- [Figma design: Light theme](https://www.figma.com/design/T5ttF21UnT6RRmCQQaZc6L/Phone-catalog--V2--Original)

## How to run locally

You will need Node.js 20 and npm.

```bash
git clone https://github.com/Roma-Yamshchikov/nice-gadgets-catalog.git
cd nice-gadgets-catalog
npm install
npm start
```
