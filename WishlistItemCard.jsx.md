[Back to Modal Wishlist Component](../wiki/ModalWishlist)

## Overview
The `WishlistItemCard.jsx` file defines a React functional component called `WishlistItemCard`. This component is used to render individual items in a wishlist. It displays product details, such as the product image, name, and price, and includes functionality to remove the item from the wishlist.

## Dependencies
- [**React:**](https://react.dev/) The primary library for building user interfaces in a declarative manner.
- [**next/image:**](https://nextjs.org/docs/pages/api-reference/components/image) A built-in Next.js component for optimizing images. Used here to display the product image with optimized loading and styling.
- [**next/link:**](https://nextjs.org/docs/pages/api-reference/components/link) A built-in Next.js component for creating links between pages. Used to link the product name to its detailed view page.
- [**Hero Icons:**](https://heroicons.com/) A set of free MIT-licensed high-quality SVG icons. Specifically, the `TrashIcon` is used as a button icon for removing items from the wishlist.
- [**productInfoUtils:**](../wiki/productInfoUtils.js) A utility module that provides the `getFormattedPrice` function to format the product's price.
- [**wishlistUtils:**](../wiki/wishlistUtils.js) A utility module that provides the `RemoveFromWishlist` function to handle the removal of items from the wishlist.

## Component: WishlistItemCard

### Purpose
The `WishlistItemCard` component is designed to display a single wishlist item, showing the product's image, name, and price. It also includes a button that allows the user to remove the item from the wishlist.

### Props
The `WishlistItemCard` component accepts the following props:

- `productInfo` (object): An object containing details about the product, including:
  - `productID` (string): The unique identifier for the product.
  - `companyID` (string): The unique identifier for the company that sells the product.
  - `productName` (string): The name of the product.
  - `poster` (string): The URL of the product's image.
  - `currency` (string): The currency code for the product's price.
  - `price` (number): The price of the product.
- `showSeperator` (boolean, optional): A boolean that determines whether a separator line should be displayed below the card. The default value is `false`.
- `OnRemoveCallback` (function): A callback function that is executed when the product is removed from the wishlist.

### Example Usage
```javascript
import WishlistItemCard from './WishlistItemCard';

const wishlistItem = {
  productID: 'prod123',
  companyID: 'comp456',
  productName: 'Sample Product',
  poster: '/path/to/image.jpg',
  currency: 'USD',
  price: 99.99,
};

const handleRemove = () => {
  console.log('Item removed from wishlist');
};

const App = () => {
  return (
    <WishlistItemCard
      productInfo={wishlistItem}
      showSeperator={true}
      OnRemoveCallback={handleRemove}
    />
  );
};

export default App;
```