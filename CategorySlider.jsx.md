[Back to Category Slider Component](../wiki/CategorySlider)

## Overview
The `CategorySlider.jsx` file defines a React functional component called `CategorySlider`. This component is used to render a horizontal slider containing multiple category cards. Users can click on these cards to select a category, which triggers a callback function and updates the active category state.

## Dependencies
- [**React:**](https://react.dev/) The primary library for building user interfaces in a declarative manner.
- [**CS_Card:**](../wiki/CS_Card.jsx) A custom component that renders each category button

## Component: CategorySlider

### Purpose
The `CategorySlider` component is designed to display a list of categories in a horizontally scrollable slider format. It allows users to select a category, which then triggers a callback to update the parent component with the newly selected category.

### Props
The `CategorySlider` component accepts the following props:

- `categoryItems` (array): An array of category objects. Each object represents a category that will be displayed as a card in the slider.
- `id` (string): A unique identifier for the slider, used to generate unique IDs for the category cards.
- `currActiveCategory` (string): The currently active category. This is used to set the initial active category state.
- `activeCategoryCallback` (function): A callback function that is triggered when a category is selected. It receives the selected category as its argument.
- `isDisabled` (boolean, optional): A boolean value that determines whether the category cards are disabled. If `true`, the cards cannot be clicked. The default value is `false`.

### Returns
A JSX element representing a horizontally scrollable section that contains category cards. Each card can be clicked to select a category, and the slider visually indicates the active category.

### Example Usage
```javascript
import CategorySlider from './CategorySlider';

const categories = [
  { Electronics: {} },
  { Furniture: {} },
  { Clothing: {} },
];

const App = () => {
  const handleCategoryChange = (category) => {
    console.log('Selected category:', category);
  };

  return (
    <CategorySlider
      categoryItems={categories}
      id="mainCategorySlider"
      currActiveCategory="Electronics"
      activeCategoryCallback={handleCategoryChange}
    />
  );
};

export default App;
```