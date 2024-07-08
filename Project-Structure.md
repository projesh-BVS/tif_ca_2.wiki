The project structure follows *NextJS 13* conventions.

## app `directory`

- *favicon.ico* `file`
- *globals.css* `file`
- *layout.js* `file`
- *page.js* `file`
- **plugin** `directory`
  - ***[productSKU]*** `slug`
    - *page.js* `file`
- **view** `directory`
  - ***[productID]*** `slug`
    - *page.js* `file`

## components `directory`

- **CategorySlider** `directory`
  - *CategorySlider.jsx* `file`
  - **SubComps** `directory`
    - *CS_Card.jsx* `file`


- **Common** `directory`
  - *LoadingIndicator.jsx* `file`


- **ModalAbout** `directory`
  - *ModalAbout.jsx* `file`
  - **SubComps** `directory`
    - *ModalAboutContent.jsx* `file`


- **ModalFilters** `directory`
  - *ModalFilters.jsx* `file`
  - **SubComps** `directory`
    - *FilterOutletsRadioGroup.jsx* `file`
    - *FilterPriceControls.jsx* `file`
    - *ModalFiltersContent.jsx* `file`


- **ModalWishlist** `directory`
  - *ModalWishlist.jsx* `file`
  - **SubComps** `directory`
    - *ModalWishlistContent.jsx* `file`
    - *WishlistItemCard.jsx* `file`


- **PageHeader** `directory`
  - *PageHeader.jsx* `file`


- **PrimaryNav** `directory`
  - *PrimaryNav.jsx* `file`
  - **SubComps** `directory`
    - *PN_SearchBar.jsx* `file`

- **ProductView** `directory`
  - **ProductViewInfoCard** `directory`
    - *ProductViewInfoCard.jsx* `file`
  - **ProductViewModelCard** `directory`
    - *ProductViewModelCard.jsx* `file`
  - **ProductViewNavBar** `directory`
    - *ProductViewNavBar.jsx* `file`


- **ProductGrid** `directory`
  - *ProductGrid.jsx* `file`
  - **SubComps** `directory`
    - *PG_Card.jsx* `file`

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

