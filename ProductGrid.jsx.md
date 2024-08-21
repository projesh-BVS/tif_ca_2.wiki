[Back to Product Grid Component](../wiki/ProductGrid)

## Overview
The `ProductGrid.jsx` file defines a React functional component called `ProductGrid`. This component is used to display a grid of products, filtered based on selected categories, outlets, and price ranges. It dynamically renders product cards based on the filtered product list and provides a message if no products are available.

## Dependencies
- [**React:**](https://react.dev/) The primary library for building user interfaces in a declarative manner.
- [**PG_Card:**](../wiki/PG_Card.jsx) A custom sub-component that is used to render individual product cards within the grid. Each card displays details about a specific product.

## Component: ProductGrid

### Purpose
The `ProductGrid` component is designed to display a grid of products filtered by category, outlet, and price range. It also handles cases where no products are available, displaying a message to the user instead of the grid.

### Props
The `ProductGrid` component accepts the following props:

- `productItems` (array): An array of product objects. Each object contains details about a product, such as its ID, category, outlet IDs, and price.
- `category` (string): The name of the currently selected category. Products will be filtered based on this category.
- `outlet` (number): The ID of the selected outlet. Products will be filtered based on this outlet ID.
- `priceRange` (object, optional): An object containing the minimum and maximum price range for filtering products. If not provided, all products within the selected category and outlet will be shown.
- `isDisabled` (boolean, optional): A boolean value that determines whether the grid should be displayed or a "No Products in Catalogue" message should be shown. The default value is `false`.
- `wishlistData` (array): An array of product IDs representing the items in the user's wishlist. This is passed to the `PG_Card` component for rendering.

### Example Usage
```javascript
import ProductGrid from './ProductGrid';

const products = [  
  {
    productID: 'prod1',
    companyID: 'comp1',
    productName: 'Sample Product 1',
    poster: '/images/sample-product-1.jpg',
    currency: 'USD',
    price: 99.99,
    glb: '/models/sample-product-1.glb',
    usdz: '/models/sample-product-1.usdz',
  },
  {
    productID: 'prod2',
    companyID: 'comp1',
    productName: 'Sample Product 2',
    poster: '/images/sample-product-2.jpg',
    currency: 'USD',
    price: 99.99,
    glb: '/models/sample-product-2.glb',
    usdz: '/models/sample-product-2.usdz',
  },
];

const App = () => {
  return (
    <ProductGrid
      productItems={products}
      category="Electronics"
      outlet={1}
      priceRange={{ min: 100, max: 500 }}
      isDisabled={false}
      wishlistData={['prod1', 'prod2']}
    />
  );
};

export default App;
```