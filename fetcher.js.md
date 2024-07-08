[Back to Libs Directory](../wiki/Libs)

## Overview
The `fetcher.js` file provides utility functions for fetching data from various endpoints related to owners, companies, products, and plugins. These functions use asynchronous fetch calls to retrieve data from specified APIs.

## Endpoints

### owner_baseURL
- **URL:** `https://0zwhtezm4f.execute-api.ap-south-1.amazonaws.com/TryItFirst/owner_companies?ownerID=`
- **Description:** Base URL for fetching owner data.

### company_baseURL
- **URL:** `https://0zwhtezm4f.execute-api.ap-south-1.amazonaws.com/TryItFirst/company?companyID=`
- **Description:** Base URL for fetching company data.

### product_baseURL
- **URL:** `https://0zwhtezm4f.execute-api.ap-south-1.amazonaws.com/TryItFirst/product?productID=`
- **Description:** Base URL for fetching product data.

### plugin_baseURL
- **URL:** `https://0zwhtezm4f.execute-api.ap-south-1.amazonaws.com/TryItFirst/product/sku`
- **Description:** Base URL for fetching plugin data.

## Functions

### fetcher_Owner

**Purpose:**  
Fetches data for a specified owner based on the owner ID.

**Parameters:**
- `ownerID` (string): The ID of the owner whose data is to be fetched.

**Returns:**  
(object): Returns the data for the specified owner.

**Example Usage:**
```javascript
import { fetcher_Owner } from './fetcher';

const ownerData = await fetcher_Owner('owner123');
console.log(ownerData);
```
***

### fetcher_Company

**Purpose:**  
Fetches data for a specified company based on the company ID.

**Parameters:**
- `companyID` (string): The ID of the company whose data is to be fetched.

**Returns:**  
(object): Returns the data for the specified company.

**Example Usage:**
```javascript
import { fetcher_Company } from './fetcher';

const companyData = await fetcher_Company('companyABC');
console.log(companyData);
```
***

### fetcher_AllCompanies

**Purpose:**  
Fetches data for all specified companies based on a list of company IDs.

**Parameters:**
- `companyList` (array): An array of company objects, each containing a companyID property.

**Returns:**  
(array): Returns an array of data for all specified companies.

**Example Usage:**
```javascript
import { fetcher_AllCompanies } from './fetcher';

const companyList = [{ companyID: 'company1' }, { companyID: 'company2' }];
const allCompaniesData = await fetcher_AllCompanies(companyList);
console.log(allCompaniesData);
```
***

### fetcher_Product

**Purpose:**  
Fetches data for a specified product based on the product ID.

**Parameters:**
- `productID` (string): The ID of the product whose data is to be fetched.

**Returns:**  
(object): Returns the data for the specified product.

**Example Usage:**
```javascript
import { fetcher_Product } from './fetcher';

const productData = await fetcher_Product('productXYZ');
console.log(productData);
```
***

### fetcher_Plugin

**Purpose:**  
Fetches product data based on the product SKU and company ID.

**Parameters:**
- `apiData` (array): An array containing the product SKU as the first element and company ID as the second element.

**Returns:**  
(object): Returns the product data based on the product SKU and company ID.

**Example Usage:**
```javascript
import { fetcher_Plugin } from './fetcher';

const apiData = ['sku123', 'companyABC'];
const pluginData = await fetcher_Plugin(apiData);
console.log(pluginData);
```