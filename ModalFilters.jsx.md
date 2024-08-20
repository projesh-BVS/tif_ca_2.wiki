[Back to Modal Filters Component](../wiki/ModalFilters)

## Overview
The `ModalFilters.jsx` file defines a React functional component called `ModalFilters`. This component is used to display a modal dialog that allows users to filter products by outlet and price range. It leverages the Headless UI library for handling transitions and dialogs, and it includes the `ModalFiltersContent` component to render the filtering options within the modal.

## Dependencies
- [**React:**](https://react.dev/) The primary library for building user interfaces in a declarative manner.
- [**HeadlessUI:**](https://headlessui.com/) A set of unstyled, fully accessible UI components designed to integrate beautifully with Tailwind CSS.
  - `Dialog`: Used to create the modal dialog.
  - `Transition`: Used to handle the appearance and disappearance of the modal with smooth animations.
- [**ModalFiltersContent:**](../wiki/ModalFiltersContent.jsx) A custom component that renders the content within the modal, including outlet selection and price range filters.

## Component: ModalFilters

### Purpose
The `ModalFilters` component is designed to provide users with a modal dialog that allows them to filter products by selecting an outlet and specifying a price range.

### Props
The `ModalFilters` component accepts the following props:

- `doOpen` (boolean, optional): Determines whether the modal should be initially open. The default value is `false`.
- `companyOutlets` (array): An array of objects representing the company's outlets. Each outlet object contains `outletName` and `outletID`.
- `companyProducts` (array): An array of objects representing the company's products. Each product object contains a `price`.
- `activeOutlet` (string): The name of the currently active outlet.
- `activePriceRange` (object): An object representing the currently active price range, with `min` and `max` properties.
- `callback_OnClose` (function, optional): A callback function that is executed when the modal is closed, passing the selected outlet and price range as arguments.

### State
- `isOpen` (boolean): A state variable that tracks whether the modal is currently open.
- `outletNames` (array): A state variable that stores the compiled list of outlet objects.
- `activeOutletName` (string): A state variable that stores the name of the currently active outlet.
- `minProductPrice` (number): A state variable that stores the minimum price of the products.
- `maxProductPrice` (number): A state variable that stores the maximum price of the products.
- `activeProductPriceRange` (object): A state variable that stores the currently active price range.

### Functions

#### OpenModal
- **Purpose:** Opens the modal by setting `isOpen` to `true`.
- **Usage:** Called internally when the modal needs to be displayed.

#### CloseModal
- **Purpose:** Closes the modal by setting `isOpen` to `false` and triggers the `callback_OnClose` function if provided.
- **Usage:** Called internally when the modal needs to be hidden.

#### CompileOutletObjects
- **Purpose:** Compiles a list of outlet objects, including a default "All" option, from the `companyOutlets` prop.
- **Returns:** An array of outlet objects.

#### SetProductPriceRange
- **Purpose:** Determines the minimum and maximum prices from the `companyProducts` prop and updates the state variables `minProductPrice`, `maxProductPrice`, and `activeProductPriceRange`.
- **Usage:** Called internally to initialize the price range.

#### Callback_OnOutletChanged
- **Purpose:** Updates the `activeOutletName` state when the outlet selection changes.
- **Usage:** Passed as a callback to the `ModalFiltersContent` component.

#### Callback_OnPriceRangeChanged
- **Purpose:** Updates the `activeProductPriceRange` state when the price range selection changes.
- **Usage:** Passed as a callback to the `ModalFiltersContent` component.

### Example Usage
```javascript
import ModalFilters from './ModalFilters';

const companyOutlets = [
  { outletName: "Outlet 1", outletID: 1 },
  { outletName: "Outlet 2", outletID: 2 },
];

const companyProducts = [
  { price: 100 },
  { price: 200 },
  { price: 300 },
];

const App = () => {
  const handleModalClose = (selectedOutlet, selectedPriceRange) => {
    console.log('Selected Outlet:', selectedOutlet);
    console.log('Selected Price Range:', selectedPriceRange);
  };

  return (
    <div>
      <ModalFilters
        doOpen={true}
        companyOutlets={companyOutlets}
        companyProducts={companyProducts}
        activeOutlet="Outlet 1"
        activePriceRange={{ min: 100, max: 300 }}
        callback_OnClose={handleModalClose}
      />
    </div>
  );
};

export default App;
```