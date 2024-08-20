[Back to Components](../wiki/components)

## Overview
The `LoadingIndicator.jsx` file defines a React functional component called `LoadingIndicator`. This component is used to display a spinning SVG loader, which can be customized with different background and fill colors. It is typically used to indicate that content is loading.

## Component: LoadingIndicator

### Purpose
The `LoadingIndicator` component is designed to provide visual feedback to users while content is being loaded. It displays a spinning SVG graphic that can be styled using custom colors for the background and fill.

### Props
The `LoadingIndicator` component accepts the following props:

- `colorBG` (string, optional): A Tailwind CSS class to specify the color of the background (the spinner track). The default value is `"text-gray-300"`.
- `colorFill` (string, optional): A Tailwind CSS class to specify the color of the spinner (the spinning part). The default value is `"fill-tif-blue"`.

### Returns
A JSX element representing a spinner graphic that provides a visual indication of loading.

### Example Usage
```javascript
import LoadingIndicator from './LoadingIndicator';

const MyComponent = () => {
  return (
    <div>
      <h1>Loading content...</h1>
      <LoadingIndicator colorBG="text-gray-500" colorFill="fill-blue-500" />
    </div>
  );
};
```