[Back to Category Slider Component](../wiki/CategorySlider)

## Overview
The `CS_Card.jsx` file defines a React functional component called `CS_Card`. This component is used to render a category card as a button, which can be clicked to trigger a callback function. The card visually indicates whether it is the currently active category and can be disabled based on the provided props.

## Component: CS_Card

### Purpose
The `CS_Card` component is designed to display a category name as a clickable button. It visually distinguishes the active category and is used by the [[CategorySlider.jsx]] component.

### Props
The `CS_Card` component accepts the following props:

- `catName` (object): The name of the category to be displayed on the card. This prop is typically an object with a single key-value pair.
- `catID` (string): A unique identifier for the category card. This ID is used to identify the button element in the DOM.
- `catActive` (string): The name of the currently active category. This is used to determine whether the card should be highlighted as active.
- `onClickCallback` (function): A callback function to be executed when the card is clicked. The `catName` is passed as an argument to this function.
- `isDisabled` (boolean, optional): A boolean value that determines whether the card is disabled. If `true`, the card cannot be clicked. The default value is `false`.

### Returns
A JSX element representing a button styled to display the category name. The button's appearance changes based on whether it is the active category or disabled.

### Example Usage
```javascript
import CS_Card from './CS_Card';

const CategorySlider = ({ categories, activeCategory, onCategoryChange }) => {
  return (
    <div className="category-slider">
      {categories.map((category, index) => (
        <CS_Card
          key={index}
          catName={category.name}
          catID={`category-${index}`}
          catActive={activeCategory}
          onClickCallback={onCategoryChange}
        />
      ))}
    </div>
  );
};
```