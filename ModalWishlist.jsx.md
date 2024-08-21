[Back to Modal Wishlist Component](../wiki/ModalWishlist)

## Overview
The `ModalWishlist.jsx` file defines a React functional component called `ModalWishlist`. This component is used to display a modal dialog that shows the user's wishlist items. It integrates with other components like `ModalWishlistContent` to render the wishlist items and provides callback functions for handling actions like closing the modal and removing items from the wishlist.

## Dependencies
- [**React:**](https://react.dev/) The primary library for building user interfaces in a declarative manner. It utilizes hooks such as `useState` and `useEffect` to manage component state and lifecycle events.
- [**HeadlessUI:**](https://headlessui.com/) A set of completely unstyled, fully accessible UI components, designed to integrate beautifully with Tailwind CSS.
  - `Dialog`: Used to create the modal dialog.
  - `Transition`: Used to handle the appearance and disappearance of the modal with smooth animations.
- [**ModalWishlistContent:**](../wiki/ModalWishlistContent.jsx) A custom component used to render the content of the wishlist within the modal.

## Component: ModalWishlist

### Purpose
The `ModalWishlist` component is designed to display a modal dialog that contains a list of wishlist items. It manages the modal's open/close state and provides callback functions to handle the removal of items from the wishlist and the closing of the modal.

### Props
The `ModalWishlist` component accepts the following props:

- `doOpen` (boolean, optional): Determines whether the modal should be initially open. The default value is `false`.
- `wishlistData` (array): An array of product IDs representing the items in the user's wishlist.
- `companyProducts` (array): An array of product objects representing all products available from the company. This is used to match wishlist items to their corresponding product details.
- `callback_OnClose` (function, optional): A callback function that is executed when the modal is closed.
- `callback_OnRemove` (function, optional): A callback function that is executed when an item is removed from the wishlist.

### State
- `isOpen` (boolean): A state variable that tracks whether the modal is currently open.
- `wishlistProducts` (array): A state variable that stores the product details of the items in the wishlist.

### Functions

#### OpenModal
- **Purpose:** Opens the modal by setting `isOpen` to `true`.
- **Usage:** Called internally when the modal needs to be displayed.

#### CloseModal
- **Purpose:** Closes the modal by setting `isOpen` to `false` and triggers the `callback_OnClose` function if provided.
- **Usage:** Called internally when the modal needs to be hidden.

#### CompileWishlistItems
- **Purpose:** Compiles the list of wishlist items by matching product IDs from the `wishlistData` array with the corresponding product details in the `companyProducts` array.
- **Returns:** An array of product objects that are in the wishlist.

### Example Usage
```javascript
import ModalWishlist from './ModalWishlist';

const App = () => {
  const [wishlist, setWishlist] = useState(['prod1', 'prod2']);
  const companyProducts = [
    { productID: 'prod1', name: 'Product 1', price: 100 },
    { productID: 'prod2', name: 'Product 2', price: 200 },
    // more products...
  ];

  const handleClose = () => {
    console.log('Modal closed');
  };

  const handleRemove = (productID) => {
    setWishlist(wishlist.filter(id => id !== productID));
  };

  return (
    <div>
      <button onClick={() => setIsModalOpen(true)}>Open Wishlist</button>
      <ModalWishlist
        doOpen={isModalOpen}
        wishlistData={wishlist}
        companyProducts={companyProducts}
        callback_OnClose={handleClose}
        callback_OnRemove={handleRemove}
      />
    </div>
  );
};

export default App;
```