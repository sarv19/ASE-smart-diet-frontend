# Smart Diet Front-End

Welcome to Smart Diet, an application designed to assist people with disabilities in maintaining a strict and personalized diet. With a user-friendly interface, dynamic meal suggestions, progress tracking, and multi-language support, Smart Diet is your go-to solution for achieving your dietary goals.

## Features

### 1. Personalized Meal Suggestions
- Users input their diet preferences at the beginning.
- Dynamic meal suggestions ensure a variety of ingredients for each meal.
- Total combined calories and nutrition are tailored to meet daily diet goals.

### 2. Reporting Feature
- Track your daily progress with the built-in reporting feature.
- Visualize your journey towards your dietary objectives.

### 3. Recipe Suggestions
- Enjoy diverse and delicious meals with recipe suggestions for each meal.
- Keep your meals interesting and flavorful.

### 4. User Accounts for Privacy
- Each user gets a personalized account to ensure data privacy.
- Secure login/logout functionality using Firebase.

### 5. Multi-Language Support
- Smart Diet is available in both English and French.
- Recipes are also presented in the user's chosen language.

## Tech Stack

- **NextJs with TypeScript:** A powerful combination for building scalable and maintainable web applications.
- **i18n:** Internationalization support for a seamless experience in multiple languages.
- **Sass:** Enhance your styling capabilities with the power of Sass.
- **Algolia Search for Recipe:** Leverage Algolia's search capabilities to find the perfect recipes.
- **Firebase:** Secure user authentication and account management.
- **Ant Design (antd):** A design system with a set of high-quality React components for a polished UI.

## Getting Started

Use Node.js 24.15 or newer (`nvm use` selects Node 24) and install the locked dependencies:

```sh
npm ci
npm run dev
```

Open http://localhost:3000. Server-side Firebase authentication requires the
existing `FIREBASE_PRIVATE_KEY` and `FIREBASE_CLIENT_EMAIL` environment variables.

## Validation and production

```sh
npm run lint
npm run typecheck
npm run build
npm start
```

The app uses Next.js 16, React 19, Firebase 13 / Firebase Admin 14, Ant Design 6,
TanStack Query 5, and Algolia's version 5 client. Webpack remains the production
bundler for the existing Pages Router and Sass application.

Dependencies are tracked only in `package-lock.json`; use npm for updates to
avoid npm and Yarn lockfiles drifting apart. TypeScript stays on the latest 6.0
release supported by the Next.js ESLint configuration.
