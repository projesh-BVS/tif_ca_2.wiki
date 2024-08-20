[Back to Hooks Directory](../wiki/Hooks)

## Overview
The `useProduct.js` file defines a custom React hook called `useProduct`. This hook is used to fetch and manage the state of product data from a remote API using the `swr` library for data fetching and caching.

## Dependencies
- [**swr:**](https://swr.vercel.app/) A React Hooks library for data fetching.
- [**fetcher_Product:**](../wiki/fetcher.js#fetcher_Product) A function from the `fetcher` library used to fetch product data.

## Hook: useProduct

### Purpose
The `useProduct` hook is designed to fetch product data based on a given product ID and manage the state of this data, including loading and error states.

### Parameters
- `id` (string): The ID of the product whose data is to be fetched.

### Returns
An object containing the following properties:
- `product`: The fetched product data.
- `isProductLoading`: A boolean indicating whether the data is currently being loaded.
- `isProductError`: Any error that occurred while fetching the data.

### Example Usage
```javascript
import useProduct from './useProduct';

const ProductComponent = ({ productId }) => {
  const { product, isProductLoading, isProductError } = useProduct(productId);

  if (isProductLoading) return <div>Loading...</div>;
  if (isProductError) return <div>Error loading product data</div>;

  return (
    <div>
      <h1>{product.data.productName}</h1>
      <p>{product.data.description}</p>
    </div>
  );
};
```