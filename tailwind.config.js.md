[Back to Project Structure](../wiki/Project-Structure)

## Overview
The `tailwind.config.js` file is the configuration file for Tailwind CSS, a utility-first CSS framework. This file allows you to customize the default Tailwind CSS settings, define the content paths for purging unused styles, extend the default theme, and add custom plugins.

## Configuration Details

### content
The `content` property specifies the paths to all template files in your project. Tailwind CSS will scan these files for class names and purge any unused styles in production builds.

**Paths:**
- `./pages/**/*.{js,ts,jsx,tsx,mdx}`
- `./components/**/*.{js,ts,jsx,tsx,mdx}`
- `./app/**/*.{js,ts,jsx,tsx,mdx}`

### theme
The `theme` property allows you to customize the default Tailwind CSS theme. You can extend the theme by adding custom colors, fonts, spacing, and more.

#### extend
The `extend` property within `theme` is used to add custom values to the default Tailwind CSS theme.

**Custom Colors:**<br>
TryItFirst brand colors have been added to the tailwind configuration.
- `tif-logo-blue`: `#0997D5`
- `tif-logo-black`: `#000000`
- `tif-blue`: `#899CFA`
- `tif-lavender`: `#8A79FE`
- `tif-pink`: `#B78B9F`
- `tif-grey`: `#F2F2F3`

### plugins
The `plugins` property allows you to add custom Tailwind CSS plugins. These plugins can add new utilities, components, or any other functionality you need.

**Custom Plugin:**<br>
A custom plugin has been added to hide scrollbars across different browsers.
- **IE and Edge:** `-ms-overflow-style: none`
- **Firefox:** `scrollbar-width: none`
- **Safari and Chrome:** Hides the scrollbar using `&::-webkit-scrollbar: { display: none }`

## Recommended Configuration
The following is the content of the `tailwind.config.js` file:

```javascript
/** @type {import('tailwindcss').Config} */
const plugin = require("tailwindcss/plugin");

module.exports = {
  content: [
    "./pages/**/*.{js,ts,jsx,tsx,mdx}",
    "./components/**/*.{js,ts,jsx,tsx,mdx}",
    "./app/**/*.{js,ts,jsx,tsx,mdx}",
  ],
  theme: {
    extend: {
      colors: {
        "tif-logo-blue": "#0997D5",
        "tif-logo-black": "#000000",
        "tif-blue": "#899CFA",
        "tif-lavender": "#8A79FE",
        "tif-pink": "#B78B9F",
        "tif-grey": "#F2F2F3",
      },
    },
  },
  plugins: [
    plugin(function ({ addUtilities }) {
      addUtilities({
        ".scrollbar-hide": {
          /* IE and Edge */
          "-ms-overflow-style": "none",

          /* Firefox */
          "scrollbar-width": "none",

          /* Safari and Chrome */
          "&::-webkit-scrollbar": {
            display: "none",
          },
        },
      });
    }),
  ],
};
```