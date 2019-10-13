## Logging schematic

- Please check the following [Guide](./test-schematic) to see how schematics can be tested locally.

## Prettier schematic

- [Test your schematic](./test-schematic)

## Component schematic

- create `component-generator/schema.json`
- Describe your schematic by adding a schema.

   ```json
   // `component-generator/schema.json`
   {
     "$schema": "http://json-schema.org/schema",
     "id": "...",
     "title": "...",
     "type": "object",
     "description": "...",
     "properties": { ... }
   }
   ```

- Define, that a parameter needs to be passed to define the name of the component that should be created.

  ```json
  // component-generator/schema.json
  ...
  "name": {
    "type": "string",
    "description": "The name of the Component.",
    "$default": {
      "$source": "argv",
      "index": 0
    },
    "x-prompt": "What name would you like to use for the Component?"
  }
  ```

- Create `component-generator/index.ts`
- To save some time, you can reuse a prepared file template for the component
- You will find the template n `assets/component-generator`
- Take the template and merge the options into it
- Finally merge the template in the existing `HostTree`

- [Test your schematic](./test-schematic)

### Hints

```ts
// component-generator/index.ts
apply(url('./files', [ ... ])

applyTemplates({ ...options, ...strings })

chain([mergeWith(templates)]);
```


## ng-add schematic

- [Test your schematic](./test-schematic)

## ng-update schematic

- Open `package.json` and register the migrations file

  ```json
  // package.json
  "ng-update": {
    "migrations": "./src/migrations.json"
  }
  ```

- Create `./src/migrations.json` accordingly and declare a migration schematic

   ```json
   {
     "$schema": "../node_modules/@angular-devkit/schematics/collection-schema.json",
     "schematics": {
       "migration-v2": {
         "version": "2.0.0",
         "description": "Add test file to component",
         "factory": "./ng-update/index#updateToV2"
       }
     }
   }
   ```

- Create `ng-update/index.ts`
- To save some time, you can reuse a prepared file template for the component
- You will find the template n `assets/ng-update`
- Furthermore, you can use the helper provided in `assets/ng-update/lib.ts` to get all components of the respective project.
- Create a list of sources (`Source[]`) for each component file that exist.
- Finally merge all spec-Templates in the existing `HostTree`
- [Test your schematic](./test-schematic)

### Hints

```ts
// ...
import { getAllComponents } from './lib';

// ...

const specFileSources = getAllComponents(tree).map(component => {
  return apply(url('./files'), [
    applyTemplates({ ...component, ...strings }),
    move(component.path),
    forEach(entry => (tree.exists(entry.path) ? null : entry))
  ]);
});

// ...

chain(specFileSources.map(source => mergeWith(source)));
```