[Back to Libs Directory](../wiki/Libs)

## Overview
The `fetcher.js` file provides utility functions for fetching data from various endpoints related to owners, companies, products, and plugins. These functions use asynchronous fetch calls to retrieve data from specified APIs.

## Endpoints

<details>
<summary><h3>owner_baseURL</h3></summary>

- **URL:** `https://0zwhtezm4f.execute-api.ap-south-1.amazonaws.com/TryItFirst/owner_companies?ownerID=`
- **Description:** Base URL for fetching owner data.
***
</details>

<details>
<summary><h3>company_baseURL</h3></summary>

- **URL:** `https://0zwhtezm4f.execute-api.ap-south-1.amazonaws.com/TryItFirst/company`
- **Description:** Base URL for fetching company data.
***
</details>

<details>
<summary><h3>product_baseURL</h3></summary>

- **URL:** `https://0zwhtezm4f.execute-api.ap-south-1.amazonaws.com/TryItFirst/product?productID=`
- **Description:** Base URL for fetching product data.
***
</details>

<details>
<summary><h3>plugin_baseURL</h3></summary>

- **URL:** `https://0zwhtezm4f.execute-api.ap-south-1.amazonaws.com/TryItFirst/product/sku?=[ENTER SKU HERE]&companyID=[ENTER COMPANY ID HERE]`
- **Description:** Base URL for fetching plugin data.
***
</details>

<br>

## Functions

<details>
<summary><h3>fetcher_Owner</h3></summary>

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
</details>

<details>
<summary><h3>fetcher_Company</h3></summary>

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
</details>

<details>
<summary><h3>fetcher_CompanyURL</h3></summary>

**Purpose:**  
Fetches data for a specified company based on the company URL.

**Parameters:**
- `companyURL` (string): The URL of the company whose data is to be fetched.

**Returns:**  
(object): Returns the data for the specified company.

**Example Usage:**
```javascript
import { fetcher_CompanyURL } from './fetcher';

const companyData = await fetcher_CompanyURL('companyABC');
console.log(companyData);
```
***
</details>

<details>
<summary><h3>fetcher_AllCompanies</h3></summary>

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
</details>

<details>
<summary><h3>fetcher_Product</h3></summary>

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
</details>

<details>
<summary><h3>fetcher_Plugin</h3></summary>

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
</details>