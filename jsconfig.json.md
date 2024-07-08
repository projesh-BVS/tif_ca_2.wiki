[Go Back to Project Structure](./wiki/Project-Structure)

## Overview
The `jsconfig.json` file is used to configure JavaScript projects by providing compiler options, such as module resolution and paths. This configuration file is especially useful for projects using modern JavaScript frameworks and libraries that support module aliasing.

## Structure

### compilerOptions
The `compilerOptions` section specifies the settings for the JavaScript compiler.

### paths
The `paths` property within `compilerOptions` allows you to set up module aliasing. This makes it easier to import modules without needing to use relative paths.

## Configuration Details

### Paths

#### @/*
- **Description:** The `@/*` path alias is set up to map to the project's root directory. This allows you to import any module from the root directory using the `@` symbol as a prefix.
- **Example Usage:**
  ```javascript
  import myModule from '@/path/to/myModule';
  ```