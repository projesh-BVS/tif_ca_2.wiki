[Back to Product View Components](../wiki/ProductView)

## Overview
The `ProductViewInfoCard.jsx` file defines a React functional component called `ProductViewInfoCard`. This component is used to display detailed information about a product on a product view page, including the product name, description, dimensions, weight, and price. Additionally, it allows users to add or remove the product from their wishlist.

## Dependencies
- [**React:**](https://react.dev/) The primary library for building user interfaces in a declarative manner. It uses hooks like `useEffect` and `useState` to manage component state and lifecycle events.
- [**Hero Icons:**](https://heroicons.com/) A set of free MIT-licensed high-quality SVG icons. Specifically, the `HeartIcon` and `TrashIcon` are used to represent adding and removing the product from the wishlist.
- [**productInfoUtils:**](../wiki/productInfoUtils.js) A utility module that provides the `getFormattedPrice` function to format the product's price.
- [**wishlistUtils:**](../wiki/wishlistUtils.js) A utility module that provides the `AddToWishlist`, `DoesWishlistContain`, and `RemoveFromWishlist` functions to manage the user's wishlist.

## Component: ProductViewInfoCard

### Purpose
The `ProductViewInfoCard` component is designed to display all the relevant information about a product on a product view page. It also allows users to add or remove the product from their wishlist with visual feedback.

### Props
The `ProductViewInfoCard` component accepts the following props:

- `productInfo` (object): An object containing detailed information about the product, including:
  - `productID` (string): The unique identifier for the product.
  - `companyID` (string): The unique identifier for the company that sells the product.
  - `productName` (string): The name of the product.
  - `description` (string): A brief description of the product.
  - `productLength` (number): The length of the product.
  - `width` (number): The width of the product.
  - `height` (number): The height of the product.
  - `dimensionUnit` (string): The unit of measurement for the product's dimensions (e.g., cm, inches).
  - `weight` (number): The weight of the product.
  - `weightUnit` (string): The unit of measurement for the product's weight (e.g., kg, lbs).
  - `currency` (string): The currency code for the product's price.
  - `price` (number): The original price of the product.
  - `discountPercent` (number): The discount percentage applied to the product (if any).
  - `discountedPrice` (number): The discounted price of the product (if any).
- `analyticsOnWishlistClick` (function): A callback function that is executed whenever the user adds the product to their wishlist. This can be used to track analytics events.

### State
- `isInWishlist` (boolean): A state variable that tracks whether the product is in the user's wishlist.

### Example Usage
```javascript
import ProductViewInfoCard from './ProductViewInfoCard';

const productInfo = {
  productID: 'prod123',
  companyID: 'comp456',
  productName: 'Sample Product',
  description: 'This is a sample product description.',
  productLength: 30,
  width: 20,
  height: 10,
  dimensionUnit: 'cm',
  weight: 1.5,
  weightUnit: 'kg',
  currency: 'USD',
  price: 100,
  discountPercent: 20,
  discountedPrice: 80,
};

const handleWishlistClick = () => {
  console.log('Product added to wishlist');
};

const App = () => {
  return (
    <ProductViewInfoCard
      productInfo={productInfo}
      analyticsOnWishlistClick={handleWishlistClick}
    />
  );
};

export default App;
```