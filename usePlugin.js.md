[Back to Hooks Directory](../wiki/Hooks)

## Overview
The `usePlugin.js` file defines a custom React hook called `usePlugin`. This hook is used to fetch and manage the state of product data from a remote API using the `swr` library for data fetching and caching. It is specifically designed to fetch product data based on the product SKU and company ID, and is used for Shopify & Magento plugins.

## Dependencies
- [**swr:**](https://swr.vercel.app/) A React Hooks library for data fetching.
- [**fetcher_Plugin:**](../wiki/fetcher.js#fetcher_Plugin) A function from the `fetcher` library used to fetch product data.

## Hook: usePlugin

### Purpose
The `usePlugin` hook is designed to fetch product data based on a given SKU and company ID and manage the state of this data, including loading and error states. It is used for fetching data when Shopify & Magento plugin calls are received.

### Parameters
- `sku` (string): The SKU (Stock Keeping Unit) of the product to be fetched.
- `companyID` (string): The ID of the company to which the product belongs.

### Returns
An object containing the following properties:
- `product`: The fetched product data.
- `isProductLoading`: A boolean indicating whether the data is currently being loaded.
- `isProductError`: Any error that occurred while fetching the data.

### Example Usage
```javascript
import usePlugin from './usePlugin';

const ProductComponent = ({ sku, companyID }) => {
  const { product, isProductLoading, isProductError } = usePlugin(sku, companyID);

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