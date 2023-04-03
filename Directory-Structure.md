# Directory Structure

This wiki page outlines the directory structure for a NextJS project, explaining where various files and components should be located for optimal organization and maintainability. 

## Components

Components should be stored under `/src/components`. These components should be designed to be used for a single purpose to ensure reusability and separation of concerns. 

## Container and Render Files

Components can be separated into two main types of files: container and render files. 

### Container Files

Container files are responsible for loading data and passing it to render files. These files should be named using the following pattern: `/src/components/ComponentName/ComponentName.container.tsx`. Container files should only handle data fetching and passing, and not directly include UI logic.

### Render Files

Render files are responsible for structuring the data passed to them and rendering the correct user interface. These files should be named using the following pattern: `/src/components/ComponentName/ComponentName.render.tsx`. Render files should not make API calls or handle data fetching, as that is the responsibility of the container files.

## Index Files

Use index files to export the default component function from somewhere in the directory. These files help to keep the component imports clean and organized.

## Types Files

Include types files where needed to avoid circular imports and share types across the component. Types that need to be used by multiple other components or pages should be elevated to the `src` root, ensuring that they are accessible and easy to import.

By following this directory structure, you can keep your NextJS project organized and maintainable, making it easier for developers to understand and work with the codebase.
