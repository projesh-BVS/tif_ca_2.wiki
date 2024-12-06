The project structure follows *NextJS 13* conventions.

<details>
<summary><h3>app <code>directory</code></h3></summary>

- *favicon.ico* `file`
- *[[globals.css]]* `file`
- *[[layout.js]]* `file`
- *page.js* `file`
- **[companyURL]** `slug`
  - *page.js* `file`
- **plugin** `directory`
  - ***[productSKU]*** `slug`
    - *page.js* `file`
- **view** `directory`
  - ***[productID]*** `slug`
    - *page.js* `file`
***
</details>

<details>
<summary><h3><a href="../wiki/components">Components</a> <code>directory</code></h3></summary>

* **[[CategorySlider]]** `directory`
  * *[[CategorySlider.jsx]]* `file`
  * **SubComps** `directory`
    * *[[CS_Card.jsx]]* `file`


- **Common** `directory`
  - *[[LoadingIndicator.jsx]]* `file`


* **[[ModalAbout]]** `directory`
  * *[[ModalAbout.jsx]]* `file`
  * **SubComps** `directory`
    * *[[ModalAboutContent.jsx]]* `file`


- **[[ModalFilters]]** `directory`
  - *[[ModalFilters.jsx]]* `file`
  - **SubComps** `directory`
    - *[[FilterOutletsRadioGroup.jsx]]* `file`
    - *[[FilterPriceControls.jsx]]* `file`
    - *[[ModalFiltersContent.jsx]]* `file`


* **[[ModalWishlist]]** `directory`
  * *[[ModalWishlist.jsx]]* `file`
  * **SubComps** `directory`
    * *[[ModalWishlistContent.jsx]]* `file`
    * *[[WishlistItemCard.jsx]]* `file`


- **PageHeader** `directory`
  - *PageHeader.jsx* `file`


* **[[PrimaryNav]]** `directory`
  * *[[PrimaryNav.jsx]]* `file`  

- **[[ProductView]]** `directory`
  - **ProductViewInfoCard** `directory`
    - *[[ProductViewInfoCard.jsx]]* `file`
  - **ProductViewModelCard** `directory`
    - *[[ProductViewModelCard.jsx]]* `file`
  - **ProductViewNavBar** `directory`
    - *[[ProductViewNavBar.jsx]]* `file`


* **[[ProductGrid]]** `directory`
  * *[[ProductGrid.jsx]]* `file`
  * **SubComps** `directory`
    * *[[PG_Card.jsx]]* `file`
***
</details>

<details>
<summary><h3><a href="../wiki/hooks">Hooks</a> <code>directory</code></h3></summary>

- *[[useOwner.js]]* `file`
- *[[useCompany.js]]* `file`
- *[[useProduct.js]]* `file`
- *[[useAllProducts.js]]* `file`
- *[[usePlugin.js]]* `file`

***
</details>

<details>
<summary><h3><a href="../wiki/libs">Libs</a> <code>directory</code></h3></summary>

- *[[fetcher.js]]* `file`
***
</details>

<details>
<summary><h3><a href="../wiki/utils">Utils</a> <code>directory</code></h3></summary>

- *[[productInfoUtils.js]]* `file`
- *[[wishlistUtils.js]]* `file`
***
</details>

- ### *[[jsconfig.json]]* `file`
- ### *[[next.config.js]]* `file`
- ### *[[package.json]]* `file`
- ### *[[package‐lock.json]]* `file`
- ### *[[postcss.config.js]]* `file`
- ### *[[tailwind.config.js]]* `file`