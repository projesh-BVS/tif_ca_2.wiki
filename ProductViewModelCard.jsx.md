[Back to Product View Components](../wiki/ProductView)

## Overview
The `ProductViewModelCard.jsx` file defines a React functional component called `ProductViewModelCard`. This component is designed to display a 3D model of a product using the `model-viewer` element, along with interactive features such as augmented reality (AR) support, model variants, and dimension and depth toggles. It is primarily used on product view pages to provide users with an immersive experience of the product.

## Dependencies
- [**React:**](https://react.dev/) The primary library for building user interfaces in a declarative manner. The component uses React hooks like `useEffect` and `useState` to manage state and lifecycle events.
- [**Hero Icons:**](https://heroicons.com/) A set of free MIT-licensed high-quality SVG icons. Specifically, the `CubeTransparentIcon`, `ExclamationTriangleIcon`, `EyeIcon`, and `EyeSlashIcon` are used for various UI elements.
- [**Google Model Viewer:**](https://modelviewer.dev/) A web component library for displaying 3D models in the browser. This library is dynamically imported to handle the heavy operation of initializing the `model-viewer` element. A modified custom version is being used to enable depth API in AR.

## Component: ProductViewModelCard

### Purpose
The `ProductViewModelCard` component is designed to provide an interactive 3D model viewer for a product. It supports features such as AR view, model variant selection, and toggling of model dimensions and depth visibility. This component enhances the user's experience by allowing them to interact with the product in a more detailed and immersive way.

### Props
The `ProductViewModelCard` component accepts the following props:

- `productInfo` (object): An object containing detailed information about the product, including:
  - `data.glb` (string): The URL of the GLB file for the 3D model.
  - `data.poster` (string): The URL of the poster image for the 3D model.
  - `data.productName` (string): The name of the product.
- `analyticsOnVariantChanged` (function, optional): A callback function that is triggered whenever a model variant is changed.
- `analyticsOnARView` (function, optional): A callback function that is triggered whenever the AR view is activated.
- `analyticsOnLoad360` (function, optional): A callback function that is triggered when the 360-degree view of the model is loaded.

### State
The component manages several state variables:

- `showDimensions` (boolean): Controls the visibility of the model's dimensions.
- `showDepth` (boolean): Controls the visibility of the model's depth.
- `showVariantSelector` (boolean): Determines whether the variant selector dropdown should be displayed.
- `showARButton` (boolean): Determines whether the AR view button should be displayed.
- `hasARFailed` (boolean): Tracks whether the AR view failed to activate.
- `modelViewerMode` (string): The mode in which the model viewer operates (e.g., "webxr scene-viewer quick-look").
- `isARInPresentMode` (boolean): Indicates whether the AR view is currently active.

### Example Usage
```javascript
import ProductViewModelCard from './ProductViewModelCard';

const productInfo = {
  data: {
    glb: '/models/product.glb',
    poster: '/images/product-poster.jpg',
    productName: 'Sample Product',
  },
};

const handleVariantChange = () => {
  console.log('Variant changed');
};

const handleARView = () => {
  console.log('AR view activated');
};

const handleLoad360 = () => {
  console.log('360 view loaded');
};

const App = () => {
  return (
    <ProductViewModelCard
      productInfo={productInfo}
      analyticsOnVariantChanged={handleVariantChange}
      analyticsOnARView={handleARView}
      analyticsOnLoad360={handleLoad360}
    />
  );
};

export default App;
```