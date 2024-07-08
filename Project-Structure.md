The project structure follows *NextJS 13* conventions.


## app

- layout.js
- page.js
- plugin
  - [productSKU]
    - page.js
- view
  - [productID]
    - page.js
</details>

## components
- CategorySlider
  - CategorySlider.jsx
  - SubComps
    - CS_Card.jsx
- Common
  - LoadingIndicator.jsx
- ModalAbout
  - ModalAbout.jsx
  - SubComps
    - ModalAboutContent.jsx
- ModalFilters
  - ModalFilters.jsx
  - SubComps
    - FilterOutletsRadioGroup.jsx
    - FilterPriceControls.jsx
    - ModalFiltersContent.jsx
- ModalWishlist
  - ModalWishlist.jsx
  - SubComps
    - ModalWishlistContent.jsx
    - WishlistItemCard.jsx
- PageHeader
  - PageHeader.jsx
- PrimaryNav
  - PrimaryNav.jsx
  - SubComps
    - PN_SearchBar.jsx
- ProductView
  - ProductViewInfoCard
    - ProductViewInfoCard.jsx
  - ProductViewModelCard
    - ProductViewModelCard.jsx
  - ProductViewNavBar
    - ProductViewNavBar.jsx
- ProductGrid
  - ProductGrid.jsx
  - SubComps
    - PG_Card.jsx

## hooks
- useAllProducts.js
- useBrand.js
- useCompany.js
- useOwner.js
- usePlugin.js
- useProduct.js

## libs
- fetcher.js

## utils
- helpers.js

