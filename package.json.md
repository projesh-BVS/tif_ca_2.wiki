[Back to Project Structure](../wiki/Project-Structure)

## Overview
The `package.json` file contains metadata about the project, including its dependencies, scripts, and other configuration details. This file is essential for managing the project's dependencies and defining the scripts to run various tasks.

## Metadata

### name
- **Description:** The name of the project.
- **Value:** `tif_ca`

### version
- **Description:** The current version of the project.
- **Value:** `0.5.1`

### private
- **Description:** Indicates whether the project is private. If set to `true`, the project cannot be accidentally published to the npm registry.
- **Value:** `true`

## Scripts
The `scripts` section defines a set of commands that can be run using `npm run <script-name>`.

### dev
- **Description:** Runs the development server.
- **Command:** `next dev`

### build
- **Description:** Builds the application for production.
- **Command:** `next build`

### start
- **Description:** Starts the application in production mode.
- **Command:** `next start`

### lint
- **Description:** Runs the linter to check for code quality issues.
- **Command:** `next lint`

## Dependencies
The `dependencies` section lists the packages required for the project to run.

### @google/model-viewer
- **Version:** `^3.2.1`
- **Description:** A web component to display interactive 3D models.

### @headlessui/react
- **Version:** `^1.7.18`
- **Description:** Completely unstyled, fully accessible UI components, designed to integrate beautifully with Tailwind CSS.

### @heroicons/react
- **Version:** `^2.1.1`
- **Description:** A set of free MIT-licensed high-quality SVG icons for you to use in your web projects.

### autoprefixer
- **Version:** `10.4.15`
- **Description:** A PostCSS plugin which parses your CSS and adds vendor prefixes.

### axios
- **Version:** `^1.6.5`
- **Description:** Promise-based HTTP client for the browser and Node.js.

### next
- **Version:** `13.4.19`
- **Description:** The React framework for production.

### postcss
- **Version:** `8.4.29`
- **Description:** A tool for transforming CSS with JavaScript.

### react
- **Version:** `18.2.0`
- **Description:** A JavaScript library for building user interfaces.

### react-dom
- **Version:** `18.2.0`
- **Description:** Serves as the entry point to the DOM and server renderers for React.

### swr
- **Version:** `^2.2.2`
- **Description:** React Hooks library for data fetching.

### tailwindcss
- **Version:** `3.3.3`
- **Description:** A utility-first CSS framework for rapidly building custom user interfaces.

## Additional Notes
- Ensure that all dependencies are correctly installed using `npm install` or `yarn install`.
- Use the defined scripts to manage the development workflow efficiently.
- Regularly update the dependencies to their latest versions to benefit from improvements and security fixes.

