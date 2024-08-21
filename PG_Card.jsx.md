[Back to Product Grid Component](../wiki/ProductGrid)

## Overview
The `PG_Card.jsx` file defines a React functional component called `PG_Card`. This component is used to render individual product cards within a product grid. Each card displays essential product information such as the product image, name, and price. The component also integrates with a wishlist feature, visually indicating if a product is in the user's wishlist.

## Dependencies
- [**React:**](https://react.dev/) The primary library for building user interfaces in a declarative manner. It uses hooks like `useEffect` and `useState` to manage component state and lifecycle events.
- [**next/image:**](https://nextjs.org/docs/pages/api-reference/components/image) A built-in Next.js component for optimizing images, used here to display the product image with optimized loading and styling.
- [**next/link:**](https://nextjs.org/docs/pages/api-reference/components/link) A built-in Next.js component for creating links between pages, allowing users to click on a product card and navigate to the product's detailed view page.
- [**Hero Icons:**](https://heroicons.com/) A set of free MIT-licensed high-quality SVG icons, specifically the `HeartIcon`, which is used to indicate if a product is in the wishlist.
- [**productInfoUtils:**](../wiki/productInfoUtils.js) A utility module that provides the `getFormattedPrice` function to format the product's price.
- [**wishlistUtils:**](../wiki/wishlistUtils.js) A utility module that provides the `DoesWishlistContain` function to check if a product is in the user's wishlist.

## Component: PG_Card

### Purpose
The `PG_Card` component is designed to display a single product in a grid format. It shows the product's image, name, and price, and it optionally displays a 3D model of the product. The component also checks if the product is in the user's wishlist and displays a heart icon if it is.

### Props
The `PG_Card` component accepts the following props:

- `productInfo` (object): An object containing details about the product, including:
  - `productID` (string): The unique identifier for the product.
  - `companyID` (string): The unique identifier for the company that sells the product.
  - `productName` (string): The name of the product.
  - `poster` (string): The URL of the product's image.
  - `glb` (string, optional): The URL of the 3D model file in `.glb` format.
  - `usdz` (string, optional): The URL of the 3D model file in `.usdz` format for iOS devices.
  - `currency` (string): The currency code for the product's price.
  - `price` (number): The price of the product.
- `wishlistData` (array): An array of product IDs representing the items in the user's wishlist.
- `show3D` (boolean, optional): A boolean that determines whether to display a 3D model of the product. If `false`, the product image is displayed instead. The default value is `false`.

### State
- `isInWishlist` (boolean): A state variable that tracks whether the product is in the user's wishlist. This is determined by the `DoesWishlistContain` function.

### Example Usage
```javascript
import PG_Card from './PG_Card';

const product = {
  productID: 'prod1',
  companyID: 'comp1',
  productName: 'Sample Product',
  poster: '/images/sample-product.jpg',
  currency: 'USD',
  price: 99.99,
  glb: '/models/sample-product.glb',
  usdz: '/models/sample-product.usdz',
};

const wishlistData = ['prod1', 'prod2'];

const App = () => {
  return (
    <PG_Card
      productInfo={product}
      wishlistData={wishlistData}
      show3D={false}
    />
  );
};

export default App;
```