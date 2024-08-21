[Back to Modal Filters Component](../wiki/ModalFilters)

## Overview
The `ModalFiltersContent.jsx` file defines a React functional component called `ModalFiltersContent`. This component is used to render the content within a modal dialog that allows users to filter products based on outlets and price ranges. It integrates other components like `FilterOutletsRadioGroup` and `FilterPriceControls` to manage the filtering options.

## Dependencies
- [**React:**](https://react.dev/) The primary library for building user interfaces in a declarative manner. It utilizes hooks such as `useState` to manage component state.
- [**HeadlessUI:**](https://headlessui.com/) A set of completely unstyled, fully accessible UI components, designed to integrate beautifully with Tailwind CSS.
  - `Dialog`: Used to create the modal dialog.
  - `Transition`: Used to handle the appearance and disappearance of the modal with smooth animations.
- [**Hero Icons:**](https://heroicons.com/) A set of free MIT-licensed high-quality SVG icons. Specifically, the `BuildingStorefrontIcon`, `CreditCardIcon`, and `FunnelIcon` are used in this component.
- [**FilterOutletsRadioGroup:**](../wiki/FilterOutletsRadioGroup.jsx) A custom component used to render a group of radio buttons for selecting an outlet.
- [**FilterPriceControls:**](../wiki/FilterPriceControls.jsx) A custom component used to render input fields and range sliders for selecting a price range.

## Component: ModalFiltersContent

### Purpose
The `ModalFiltersContent` component is designed to provide users with the ability to filter products by selecting an outlet and setting a price range. The component displays these filtering options within a modal dialog and triggers callback functions when the filters are applied.

### Props
The `ModalFiltersContent` component accepts the following props:

- `outletNameList` (array): An array of outlet objects, each containing information about an outlet (e.g., `id`, `name`).
- `activeOutletName` (string): The name of the currently active outlet, which is selected by default.
- `productPriceMin` (number): The minimum price available for filtering.
- `productPriceMax` (number): The maximum price available for filtering.
- `activePriceRange` (object): An object containing the current active price range with `min` and `max` properties.
- `onOutletChangedCallback` (function): A callback function that is executed when the user selects a different outlet.
- `onPriceRangeChangedCallback` (function): A callback function that is executed when the user changes the price range.
- `onCloseCallback` (function): A callback function that is executed when the "Set Filters" button is clicked, typically used to close the modal.

### State
- `currActiveOutlet` (string): A state variable that tracks the currently selected outlet.
- `currActivePriceRange` (object): A state variable that tracks the currently selected price range.

### Example Usage
```javascript
import ModalFiltersContent from './ModalFiltersContent';

const App = () => {
  const outletList = [
    { id: 1, name: "Outlet 1" },
    { id: 2, name: "Outlet 2" },
  ];

  const activeOutlet = "Outlet 1";
  const priceRange = { min: 10000, max: 50000 };

  const handleOutletChange = (newOutlet) => {
    console.log('Selected outlet:', newOutlet);
  };

  const handlePriceRangeChange = (newRange) => {
    console.log('Price range updated:', newRange);
  };

  const handleClose = () => {
    console.log('Filters applied');
  };

  return (
    <ModalFiltersContent
      outletNameList={outletList}
      activeOutletName={activeOutlet}
      productPriceMin={5000}
      productPriceMax={100000}
      activePriceRange={priceRange}
      onOutletChangedCallback={handleOutletChange}
      onPriceRangeChangedCallback={handlePriceRangeChange}
      onCloseCallback={handleClose}
    />
  );
};

export default App;
```