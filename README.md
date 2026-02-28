# Electrobox — Electronics Store (Vue 3)


Electrobox is a Vue 3 single-page application for an electronics e‑commerce storefront. It showcases a home page with product carousels, categories, wishlist/compare/cart interactions, product details, and a responsive layout suitable for modern devices.

## Tech Stack

- Vue 3 with Vue CLI 5 (Webpack 5)
- Vue Router 4 for client-side routing
- Vuex 4 for state management
- Vuetify 3 (UI components)
- Bootstrap 5 (grid/utilities) + SCSS
- Swiper 9 for carousels/sliders
- Font Awesome 6 for icons
- Animate.css for lightweight animations
- Jest 27 + @vue/test-utils for unit testing
- ESLint + Prettier for code quality and formatting

## Prerequisites

- Node.js 16.x or 18.x (LTS recommended)
- npm 8+ (comes with Node)

To verify your versions:

```bash
node -v
npm -v
```

## Getting Started

1) Install dependencies

```bash
npm install
```

2) Start the dev server with hot reload

```bash
npm run serve
```

The app runs on http://localhost:8080 by default.

3) Build for production

```bash
npm run build
```

Build output is generated in the dist/ directory.

## Available Scripts

- Development: `npm run serve`
- Production build: `npm run build`
- Unit tests: `npm run test:unit`
- Lint and fix: `npm run lint`

## Project Structure

```
Electrobox-Electronics-Store/
├─ public/
│  └─ index.html
├─ src/
│  ├─ assets/                # images and static assets
│  ├─ components/            # reusable UI components
│  ├─ router/
│  │  └─ index.js            # Vue Router configuration
│  ├─ scss/
│  │  ├─ style.scss          # main SCSS source
│  │  └─ style.css           # compiled CSS imported by main.js
│  ├─ store/
│  │  └─ index.js            # Vuex store
│  ├─ views/                 # route views/pages
│  ├─ App.vue
│  └─ main.js
├─ tests/
│  └─ unit/                  # Jest unit tests
├─ vue.config.js             # Vue CLI configuration
├─ jest.config.js            # Jest preset
├─ .eslintrc.js              # ESLint configuration
├─ .prettierrc               # Prettier configuration
├─ .browserslistrc           # Browser targets
├─ netlify.toml              # Netlify SPA redirects
└─ package.json
```

## Routing and State

- Routing: Configured in `src/router/index.js` with history mode for SPA navigation.
- State: Vuex store in `src/store/index.js` manages cart, wishlist, and compare lists, including localStorage persistence for a smooth UX.

## Styling

- SCSS is authored in `src/scss/style.scss` and compiled to `src/scss/style.css`, which is imported by `src/main.js`.
- Bootstrap utilities are available globally; Vuetify is included for rich components.
- Global variables and theme tokens are defined in `:root` within global styles.

## Testing

Electrobox uses Jest with the Vue CLI preset and @vue/test-utils.

Run unit tests:

```bash
npm run test:unit
```

## Linting and Formatting

ESLint and Prettier are configured to enforce consistent code style.

- Lint and auto-fix:

```bash
npm run lint
```

## Deployment

Electrobox builds to static assets and can be deployed to any static host.

- Netlify: `netlify.toml` includes a redirect rule to route all requests to `index.html` for SPA history mode:

```toml
[[redirects]]
from = "/*"
to = "/index.html"
status = 200
```

- Build command: `npm run build`
- Publish directory: `dist/`

## Browser Support

Defined in `.browserslistrc`:

```
> 1%
last 2 versions
not dead
not ie 11
```

## Notes

- No environment variables are required to run the app locally.
- jQuery is included for a few DOM interactions but most UI logic is implemented with Vue.

## License

This project is provided as-is. Add a license file if you intend to distribute or open-source under specific terms.
