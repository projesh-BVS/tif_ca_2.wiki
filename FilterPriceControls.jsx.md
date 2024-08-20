[Back to Modal Filters Component](../wiki/ModalFilters)

## Overview
The `FilterPriceControls.jsx` file defines a React functional component called `FilterPriceControls`. This component is designed to allow users to filter products by setting a minimum and maximum price range using both input fields and range sliders. It provides visual feedback for the selected price range and supports callback functions to handle changes.

## Dependencies
- [**React:**](https://react.dev/) The primary library for building user interfaces in a declarative manner. It utilizes hooks such as `useState`, `useEffect`, and `useRef` to manage component state and lifecycle events.

## Component: FilterPriceControls

### Purpose
The `FilterPriceControls` component is designed to allow users to select a price range for filtering products. It features both numeric input fields and range sliders, and it visually displays the selected range on a progress bar. The component also triggers a callback function whenever the price range changes.

### Props
The `FilterPriceControls` component accepts the following props:

- `minPrice` (number): The minimum price value that can be selected.
- `maxPrice` (number): The maximum price value that can be selected.
- `activePriceRange` (object): An object containing the current active price range with `min` and `max` properties.
- `callback_PriceChanged` (function): A callback function that is executed whenever the price range changes. The updated price range is passed as an argument.

### State
- `currActivePriceRange` (object): A state variable that holds the current active price range.
- `minValue` (number): A state variable that holds the current minimum value of the price range.
- `maxValue` (number): A state variable that holds the current maximum value of the price range.

### Example Usage
```javascript
import FilterPriceControls from './FilterPriceControls';

const App = () => {
  const [priceRange, setPriceRange] = useState({ min: 10000, max: 50000 });

  const handlePriceChange = (newRange) => {
    console.log('Price range updated:', newRange);
    setPriceRange(newRange);
  };

  return (
    <FilterPriceControls
      minPrice={5000}
      maxPrice={100000}
      activePriceRange={priceRange}
      callback_PriceChanged={handlePriceChange}
    />
  );
};

export default App;
```