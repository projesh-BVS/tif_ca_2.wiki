[Back to Primary Nav Component](../wiki/PrimaryNav)

## Overview
The `PrimaryNav.jsx` file defines a React functional component called `PrimaryNav`. This component is used as the primary navigation bar, providing users with quick access to various functionalities, including viewing the company's logo, accessing the "About Us" modal, filtering products, viewing the wishlist, and navigating between categories.

## Dependencies
- [**React:**](https://react.dev/) The primary library for building user interfaces in a declarative manner.
- [**next/image:**](https://nextjs.org/docs/pages/api-reference/components/image) A built-in Next.js component for optimizing images, used here to display the company's logo.
- [**Hero Icons:**](https://heroicons.com/) A set of free MIT-licensed high-quality SVG icons, specifically the `FunnelIcon` and `HeartIcon`, are used for the filters and wishlist buttons, respectively.
- **[[CategorySlider]]:** A custom component used to display a horizontally scrollable list of categories.

## Component: PrimaryNav

### Purpose
The `PrimaryNav` component is designed to serve as the main navigation bar at the top of the application. It provides branding, category navigation, and quick access to filters and the wishlist. The component is intended to be flexible and responsive, adapting to different screen sizes and user interactions.

### Props
The `PrimaryNav` component accepts the following props:

- `companyInfo` (object): An object containing information about the company, including:
  - `companyLogo` (string): The URL of the company's logo.
  - `companyName` (string): The name of the company.
  - `categories` (array): An array of category objects to be displayed in the `CategorySlider`.
- `activeCategory` (string): The name of the currently active category. This determines which category is highlighted in the `CategorySlider`.
- `activeCategoryCallback` (function): A callback function that is triggered when the user selects a different category.
- `openAboutUsModalCallback` (function): A callback function that is triggered when the user clicks the "About Us" button to open the modal.
- `openFiltersModalCallback` (function): A callback function that is triggered when the user clicks the "Filters" button to open the filters modal.
- `openWishlistCallback` (function): A callback function that is triggered when the user clicks the "My Wishlist" button to open the wishlist modal.
- `isDisabled` (boolean, optional): A boolean value that determines whether the filter and wishlist buttons should be disabled. The default value is `false`.

### Example Usage
```javascript
import PrimaryNav from './PrimaryNav';

const companyInfo = {
  companyLogo: '/images/company-logo.png',
  companyName: 'My Company',
  categories: [
    { name: 'Electronics' },
    { name: 'Clothing' },
    { name: 'Home Appliances' },
  ],
};

const App = () => {
  const handleCategoryChange = (categoryName) => {
    console.log('Selected category:', categoryName);
  };

  const openAboutUsModal = () => {
    console.log('Opening About Us modal');
  };

  const openFiltersModal = () => {
    console.log('Opening Filters modal');
  };

  const openWishlist = () => {
    console.log('Opening Wishlist modal');
  };

  return (
    <PrimaryNav
      companyInfo={companyInfo}
      activeCategory="Electronics"
      activeCategoryCallback={handleCategoryChange}
      openAboutUsModalCallback={openAboutUsModal}
      openFiltersModalCallback={openFiltersModal}
      openWishlistCallback={openWishlist}
      isDisabled={false}
    />
  );
};

export default App;
```