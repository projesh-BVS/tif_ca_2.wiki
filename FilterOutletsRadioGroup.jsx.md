[Back to Modal Filters Component](../wiki/ModalFilters)

## Overview
The `FilterOutletsRadioGroup.jsx` file defines a React functional component called `FilterOutletsRadioGroup`. This component is used to render a group of radio buttons that allow users to select an outlet from a list. It leverages the Headless UI library for managing the radio group and provides a callback function to handle the selection changes.

## Dependencies
- [**React:**](https://react.dev/) The primary library for building user interfaces in a declarative manner.
- [**HeadlessUI:**](https://headlessui.com/) A set of completely unstyled, fully accessible UI components, designed to integrate beautifully with Tailwind CSS.
  - `RadioGroup`: Used to create a group of radio buttons that allow for single selection.
- [**Hero Icons:**](https://heroicons.com/) A set of free MIT-licensed high-quality SVG icons. Specifically, the `CheckCircleIcon` is used to indicate the selected radio button.

## Component: FilterOutletsRadioGroup

### Purpose
The `FilterOutletsRadioGroup` component is designed to allow users to select an outlet from a list of options. It visually indicates the selected outlet and calls a callback function whenever the selection changes.

### Props
The `FilterOutletsRadioGroup` component accepts the following props:

- `outletList` (array): An array of outlet objects. Each object should contain:
  - `id` (string or number): A unique identifier for the outlet.
  - `name` (string): The name of the outlet.
- `activeOutlet` (string or number): The ID of the currently active outlet. This determines which outlet is selected by default.
- `callback_OutletChanged` (function): A callback function that is triggered whenever the selected outlet changes. The new outlet ID is passed as an argument to this function.

### State
- `selected` (string or number): A state variable that tracks the currently selected outlet.

### Example Usage
```javascript
import FilterOutletsRadioGroup from './FilterOutletsRadioGroup';

const outlets = [
  { id: 1, name: "Outlet 1" },
  { id: 2, name: "Outlet 2" },
  { id: 3, name: "Outlet 3" },
];

const App = () => {
  const handleOutletChange = (newOutlet) => {
    console.log('Selected outlet:', newOutlet);
  };

  return (
    <FilterOutletsRadioGroup
      outletList={outlets}
      activeOutlet={1}
      callback_OutletChanged={handleOutletChange}
    />
  );
};

export default App;
```