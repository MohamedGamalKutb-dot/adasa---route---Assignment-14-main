# Adasa App - Assignment 14

This document provides a comprehensive overview of the file structure, formatting, and all the technologies and core components used in this project.

## 1. Technologies & Libraries Used (Tech Stack)
This project is built as a fast and smooth Single Page Application (SPA).
- **React 19 & Vite 7:** The core development environment based on the latest React version, providing high-speed development and build times using Vite.
- **React Router DOM 7:** Handles client-side routing, enabling seamless navigation between pages without reloading the browser.
- **Bootstrap 5.3:** The primary CSS framework used to quickly build responsive layouts using its Grid System and utility classes.
- **FontAwesome 7.1.0:** The icon library used across various parts of the application for aesthetic appeal.
- **Vercel:** The project is configured for seamless deployment on Vercel's cloud hosting solutions (as indicated by the `vercel.json` file).

## 2. File Structure & Architecture

To give you a quick visual overview, here is the basic folder tree of the `src` directory:

```text
src/
├── assets/         # Static assets (images, icons)
├── components/     # Reusable UI components
│   ├── Footer/
│   ├── Home/
│   ├── NavBar/
│   └── ScrollToTop/
├── data/           # Mock data files
│   └── posts.json
├── pages/          # Full page views
│   ├── About.jsx
│   ├── Blog.jsx
│   ├── BlogPost.jsx
│   ├── Home.jsx
│   ├── LayOut.jsx
│   ├── NotFound.jsx
│   ├── Privacy.jsx
│   └── Terms.jsx
├── App.css         # Application specific styles
├── App.jsx         # App routing and data mapping
├── index.css       # Global styles and resets
└── main.jsx        # React entry point
```

The project's architecture relies mainly on the separation of specific pages from reusable components:

- `src/main.jsx`: This is the entry point. It imports the global CSS files like Bootstrap and FontAwesome to ensure they are applied globally, and then renders the root `<App />` component.
- `src/App.jsx`: This is the brains behind the application's routing. It defines all the routes (e.g., `/home`, `/about`, `/blog`) using `createBrowserRouter`. It also imports the mock data from `data/posts.json` and passes it down to the appropriate pages as props.

### `src/pages/` Directory
This folder contains the complete screen views that users navigate between:
- `LayOut.jsx`: The main layout wrapper. It typically includes the `NavBar` at the top and the `Footer` at the bottom, with an `<Outlet />` in between to dynamically render page content based on the current URL.
- `Home.jsx`, `About.jsx`: The primary and informational pages of the application.
- `Blog.jsx`: The blog list page, displaying a brief summary of articles.
- `BlogPost.jsx`: The individual article page. It relies on a dynamic route parameter `(:slug)` to display specific article details fetched from the provided data.
- `Privacy.jsx`, `Terms.jsx`: Legal and policy pages.
- `NotFound.jsx`: The 404 Error page that appears when a user navigates to an undefined route.

### `src/components/` Directory
This folder holds smaller, reusable React components:
- `NavBar`: The top navigation bar.
- `Footer`: The bottom footer section containing links and copyright information.
- `ScrollToTop`: A utility component that scrolls the window back to the top upon route changes.
- `Home`: Potential internal sections specific to the home page, broken down to maintain clean code.

### `src/data/` Directory
- Contains the `posts.json` file. This acts as a Mock Database, feeding the React application with structured, realistic blogging data.

## 3. Styling & Formatting
- **CSS Hierarchy:** The application primarily depends on Bootstrap to save time and guarantee a highly responsive user interface across all mobile devices.
- **Custom Overrides:** Custom styles and aesthetic tweaks that exceed standard Bootstrap utilities are written in `index.css` (for global base styles) and `App.css` (for app-specific styling).

## 4. Essential Configurations
- **`vite.config.js`:** The build configuration file, keeping the Vite build process fast and straightforward for React.
- **`vercel.json`:** A crucial file that handles SPA routing on the Vercel hosting platform. It uses the `rewrites` property to catch all routes `/(.*)` and redirect them to `index.html`, ensuring React Router takes control instead of triggering a 404 server error on page refresh.
- **`eslint.config.js`:** Contains linting rules to enforce clean code practices and minimize errors during React development.
