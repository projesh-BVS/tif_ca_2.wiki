[Back to Modal Wishlist Component](../wiki/ModalWishlist)

## Overview
The `ModalWishlistContent.jsx` file defines a React functional component called `ModalWishlistContent`. This component is used to render the content of a wishlist modal dialog. It displays a list of wishlist items and provides functionality for users to remove items from their wishlist or close the modal.

## Dependencies
- [**React:**](https://react.dev/) The primary library for building user interfaces in a declarative manner. It uses React hooks to manage component lifecycle events and state.
- [**HeadlessUI:**](https://headlessui.com/) A set of completely unstyled, fully accessible UI components, designed to integrate beautifully with Tailwind CSS.
  - `Dialog`: Used to create the modal dialog.
  - `Transition`: Used to handle the appearance and disappearance of the modal with smooth animations.
- [**Hero Icons:**](https://heroicons.com/) A set of free MIT-licensed high-quality SVG icons. Specifically, the `HeartIcon` and `ExclamationCircleIcon` are used in this component.
- [**WishlistItemCard:**](../wiki/WishlistItemCard.jsx) A custom component used to render individual wishlist items.

## Component: ModalWishlistContent

### Purpose
The `ModalWishlistContent` component is designed to display the user's wishlist items in a modal dialog. It provides functionality for removing items from the wishlist and closing the modal.

### Props
The `ModalWishlistContent` component accepts the following props:

- `wishlistItems` (array): An array of product objects representing the items in the user's wishlist.
- `onCloseCallback` (function): A callback function that is executed when the "Close" button is clicked to close the modal.
- `onRemoveCallback` (function): A callback function that is executed when an item is removed from the wishlist.

### Example Usage
```javascript
import ModalWishlistContent from './ModalWishlistContent';

const wishlistItems = [
  {
    productID: 'prod1',
    companyID: 'comp1',
    productName: 'Sample Product 1',
    poster: '/images/sample1.jpg',
    currency: 'USD',
    price: 29.99,
  },
  {
    productID: 'prod2',
    companyID: 'comp2',
    productName: 'Sample Product 2',
    poster: '/images/sample2.jpg',
    currency: 'USD',
    price: 49.99,
  },
];

const handleClose = () => {
  console.log('Wishlist modal closed');
};

const handleRemove = () => {
  console.log(`Product removed from wishlist`);
};

const App = () => {
  return (
    <ModalWishlistContent
      wishlistItems={wishlistItems}
      onCloseCallback={handleClose}
      onRemoveCallback={handleRemove}
    />
  );
};

export default App;
```