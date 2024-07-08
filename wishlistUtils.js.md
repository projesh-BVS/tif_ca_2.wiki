[Back to Utils Directory](../wiki/Utils)

## Overview
The `wishlistUtils.js` file provides utility functions for managing a user's wishlist. This includes functions to check if a product is in the wishlist, add or remove products, and load or save the wishlist from local storage.

## Functions

<details>
<summary><h3>DoesWishlistContain</h3></summary>

**Purpose:**  
Checks if a given product is in the wishlist for a specified company.

**Parameters:**
- `productID` (string): The ID of the product to check.
- `companyID` (string): The ID of the company whose wishlist to check.

**Returns:**  
(boolean): Returns `true` if the product is in the wishlist, otherwise `false`.

**Example Usage:**
```javascript
import { DoesWishlistContain } from './wishlistUtils';

const isInWishlist = DoesWishlistContain('product123', 'company456');
console.log(isInWishlist); // Output: true or false
```
***
</details>

<details>
<summary><h3>AddToWishlist</h3></summary>

**Purpose:**  
Adds a given product to the wishlist for a specified company.

**Parameters:**
- `productID` (string): The ID of the product to add.
- `companyID` (string): The ID of the company whose wishlist to check.
- `onAddCallback` (function): A callback function to execute after adding the product.

**Returns:**  
None.

**Example Usage:**
```javascript
import { AddToWishlist } from './wishlistUtils';

AddToWishlist('product123', 'companyABC', () => {
  console.log('Product added to wishlist');
});
```
***
</details>

<details>
<summary><h3>LoadWishlist</h3></summary>

**Purpose:**  
Loads the wishlist for a specified company from local storage.

**Parameters:**
- `companyID` (string): The ID of the company whose wishlist to check.

**Returns:**  
(array): The wishlist array, or `null` if not found.

**Example Usage:**
```javascript
import { LoadWishlist } from './wishlistUtils';

const wishlist = LoadWishlist('companyABC');
console.log(wishlist); // Output: Array of product IDs or null
```
***
</details>

<details>
<summary><h3>SaveWishlist</h3></summary>

**Purpose:**  
Saves the updated wishlist for a specified company to local storage.

**Parameters:**
- `updatedWishlist` (array): The updated wishlist array.
- `companyID` (string): The ID of the company whose wishlist to check.
- `onSaveCallback` (function): A callback function to execute after saving the wishlist.

**Returns:**  
None.

**Example Usage:**<br>
None. This is a helper function intended to be used by the *AddToWishlist* function.
</details>
