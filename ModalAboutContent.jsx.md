[Back to Modal About Component](../wiki/ModalAbout)

## Overview
The `ModalAboutContent.jsx` file defines a React functional component called `ModalAboutContent`. This component is designed to display the content within a modal dialog, specifically an "About Us" section for a company. It includes company information such as the company name, logo, and address, and provides a button to close the modal.

## Dependencies
- [**React:**](https://react.dev) The primary library for building user interfaces in a declarative manner.
- [**HeadlessUI:**](https://headlessui.com/) A set of completely unstyled, fully accessible UI components, designed to integrate beautifully with Tailwind CSS.
  - `Dialog`: Used to create the modal dialog.
  - `Transition`: Used to handle the appearance and disappearance of the modal with smooth animations.
- [**@heroicons/react:**](https://heroicons.com/) A set of free MIT-licensed high-quality SVG icons for you to use in your web projects. Specifically, the `BuildingOffice2Icon` is used in this component.
- [**next/image:**](https://nextjs.org/) A built-in Next.js component for optimizing images. Used here to display the company logo with optimized loading and styling.

## Component: ModalAboutContent

### Purpose
The `ModalAboutContent` component is designed to render the content of an "About Us" modal dialog. It displays the company's logo, name, and address, and includes a button that triggers a callback function to close the modal.

### Props
The `ModalAboutContent` component accepts the following props:

- `companyInfo` (object): An object containing information about the company, including:
  - `companyLogo` (string): The URL of the company's logo.
  - `companyName` (string): The name of the company.
  - `companyAddress` (string): The address of the company.
- `onCloseCallback` (function): A callback function that is executed when the "Close" button is clicked to close the modal.

### Returns
A JSX element representing the content of the modal, which includes the company logo, name, and address, along with a button to close the modal.

### Example Usage
```javascript
import ModalAboutContent from './ModalAboutContent';

const companyInfo = {
  companyLogo: '/path/to/logo.png',
  companyName: 'Example Company',
  companyAddress: '123 Example Street, City, Country',
};

const handleClose = () => {
  console.log('Modal closed');
};

const App = () => {
  return (
    <div>
      <ModalAboutContent companyInfo={companyInfo} onCloseCallback={handleClose} />
    </div>
  );
};

export default App;
```