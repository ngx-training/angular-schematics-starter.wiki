## Logging schematic

- create `logger/index.ts`
- create `logger` Rule
- This rule should print log message to console
- Add Logger-Schematic to `collection.json`
- [Test your schematic](./test-schematic)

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

- **@GregorDoroschenko** Hier müssen die Teilnehmer noch ein Angular-Projekt erstellen, indem sie ng-add und später ng-update ausprobieren können. Das sollte in dieser Aufgabe ggf. mit erklärt werden.
- [Test your schematic](./test-schematic)

## ng-update schematic

> We have created a `clean code` template for our components. But we forgot to provide a corresponding template that sets up unit tests. Now, we want to automatically create the missing `spec`-Files. Therefore, we need a `ng-update` schematic that does the migration for us.

- Make sure that `verdaccio` runs on your system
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
- Merge all spec-Templates in the existing `HostTree`
- Increase the version number in your `package.json` to `2.0.0`
- Publish your schematics by executing `npm publish dist`
- In you Angular Application execute `ng update wdc2019`
- The newest version of your schematics should be downloaded. Afterwards, it should create `*.spec.ts` files for those components that have no test-files, yet.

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