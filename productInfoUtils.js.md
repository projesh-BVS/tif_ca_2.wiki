[Back to Utils Directory](../wiki/Utils)

## Overview
The `productInfoUtils.js` file provides utility functions for handling product information. The current implementation includes a function to format prices according to a specified currency.

## Functions

<details>
<summary><h3>getFormattedPrice</h3></summary>

**Purpose:**  
Formats a price amount into a localized currency string.

**Parameters:**
- `currencyID` (string): The currency code (e.g., "USD", "EUR", "INR").
- `priceAmt` (number): The price amount to be formatted.

**Returns:**  
(string): A localized string representing the formatted price.

**Example Usage:**
```javascript
import { getFormattedPrice } from './productInfoUtils';

const price = 1234.56;
const formattedPrice = getFormattedPrice('USD', price);
console.log(formattedPrice); // Output: $1,234.56
```
</details>
