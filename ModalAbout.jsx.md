[Back to Modal About Component](../wiki/ModalAbout)

## Overview
The `ModalAbout.jsx` file defines a React functional component called `ModalAbout`. This component is used to display a modal dialog with information about a company. It leverages the Headless UI library for handling transitions and dialogs, and it includes a `ModalAboutContent` component to render the content of the modal.

## Dependencies
- [**React:**](https://react.dev) The primary library for building user interfaces in a declarative manner.
- [**HeadlessUI:**](https://headlessui.com/) A set of completely unstyled, fully accessible UI components, designed to integrate beautifully with Tailwind CSS.
  - `Dialog`: Used to create the modal dialog.
  - `Transition`: Used to handle the appearance and disappearance of the modal with smooth animations.
- [**ModalAboutContent:**](../wiki/ModalAboutContent.jsx) A custom component that renders the content within the modal, taking in `companyInfo` and `callback_OnClose` as props.

## Component: ModalAbout

### Purpose
The `ModalAbout` component is designed to display a modal dialog that provides details about a company. It can be controlled via props to open or close the modal, and it supports custom callback functions when the modal is closed.

### Props
The `ModalAbout` component accepts the following props:

- `doOpen` (boolean, optional): Determines whether the modal should be initially open. The default value is `false`.
- `companyInfo` (object): An object containing information about the company to be displayed in the modal.
- `callback_OnClose` (function, optional): A callback function that is executed when the modal is closed.

### State
- `isOpen` (boolean): A state variable that tracks whether the modal is currently open.

### Functions

#### OpenModal
- **Purpose:** Opens the modal by setting `isOpen` to `true`.
- **Usage:** Called internally when the modal needs to be displayed.

#### CloseModal
- **Purpose:** Closes the modal by setting `isOpen` to `false` and triggers the `callback_OnClose` function if provided.
- **Usage:** Called internally when the modal needs to be hidden.

### Example Usage
```javascript
import ModalAbout from './ModalAbout';

const App = () => {
  const [isModalOpen, setIsModalOpen] = useState(false);
  const companyInfo = {
    companyLogo: "https://www.someserver.com/examplelogo.png",
    companyName: "Example Company",
    companyAddress: "123, Example Street.",
  };

  const handleClose = () => {
    console.log("Modal closed");
    setIsModalOpen(false);
  };

  return (
    <div>
      <button onClick={() => setIsModalOpen(true)}>Open About Modal</button>
      <ModalAbout doOpen={isModalOpen} companyInfo={companyInfo} callback_OnClose={handleClose} />
    </div>
  );
};

export default App;
```