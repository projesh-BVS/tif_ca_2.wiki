[Back to Product View Components](../wiki/ProductView)

## Overview
The `ProductViewNavBar.jsx` file defines a React functional component called `ProductViewNavBar`. This component serves as the navigation bar for a product view page, providing a back button and optionally displaying a logo in plugin mode.

## Dependencies
- [**React:**](https://react.dev/) The primary library for building user interfaces in a declarative manner.
- [**next/image:**](https://nextjs.org/docs/pages/api-reference/components/image) A built-in Next.js component for optimizing images. Used here to display the Try It First logo in plugin mode.
- [**Hero Icons:**](https://heroicons.com/) A set of free MIT-licensed high-quality SVG icons. Specifically, the `ChevronLeftIcon` is used for the back button.

## Component: ProductViewNavBar

### Purpose
The `ProductViewNavBar` component is designed to provide navigation functionality on a product view page. It includes a back button that triggers a callback function when clicked. Additionally, in plugin mode, it displays the Try It First logo alongside the back button.

### Props
The `ProductViewNavBar` component accepts the following props:

- `Callback_OnBackButtonClicked` (function): A callback function that is triggered when the back button is clicked. This allows the parent component to define what happens when the user clicks the back button.
- `isPluginMode` (boolean, optional): A boolean that determines whether the component should render in plugin mode. In plugin mode, the Try It First logo is displayed next to the back button. The default value is `false`.

### Example Usage
```javascript
import ProductViewNavBar from './ProductViewNavBar';

const handleBackButtonClick = () => {
  console.log('Back button clicked');
  // Additional logic to handle back navigation
};

const App = () => {
  return (
    <ProductViewNavBar
      Callback_OnBackButtonClicked={handleBackButtonClick}
      isPluginMode={true}
    />
  );
};

export default App;
```