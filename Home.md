## Logging schematic

- create `logger/index.ts`
- create `logger` Rule
- This rule should print log message to console
- Add Logger-Schematic to `collection.json`
- [Test your schematic](./test-schematic)

### Hints

```ts
// logger/index.ts
export function logger(): Rule {
  return (_tree: Tree, context: SchematicContext) => {
    // do some outputs
  }
}
```

## Prettier schematic

- create `prettier/schema.json`
- Describe your schematic by adding a schema.

   ```json
   // `prettier/schema.json`
   {
     "$schema": "http://json-schema.org/schema",
     "id": "...",
     "title": "...",
     "type": "object",
     "description": "...",
     "properties": { ... }
   }
   ```

- Define a parameter that allows the user to specify the path to create the `.prettierrc`-file.
- This parameter should be not required and should have an alternative behavior for empty parameter

  ```json
  // prettier/schema.json
  ...
  "path": {
    "type": "string",
    "description": "Path for prettier generation",
    "$default": {
      "$source": "argv",
      "index": 0
    },
    "x-prompt": "Where should be prettier file generated?"
  }
  ```

- create `prettier/index.ts`
- create `PrettierOptions`-interface for matching argv parameters
- create default content for `.prettierrc` file

   ```ts
   // prettier/index.ts
   const PRETTIER_DEFAULT = `{
      "printWidth": 80,
      "singleQuote": true,
      "arrowParens": "avoid"
   }`;
   ```

- create `prettier` rule
- read argv parameter
- create `.prettierrc`-file with default content
- check if `.prettierrc`-file already exists and write an error in log
- [Test your schematic](./test-schematic)

### Hints

```ts
// prettier/index.ts
tree.exists();

tree.create();
```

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

### Description

> In this task we will create an `ng add`-schematic. The goal is to automate some recurring tasks like: 
> * Add dependencies to `package.json`
> * Run `npm install` and install new added dependencies
> * Create starter component (optional)

### Pre-requirements

#### Help tools

- Install helper tools for angular: `@schematics/angular`

```
npm install @schematics/angular
```

#### Verdaccio

- Check if `verdaccio` is installed
- If not, install:

```
npm install --global verdaccio
```

- Open separate shell window and start verdaccio server:

```
verdaccio
```

### Task

#### Part 1: Create ng-add schematic

- Create directory for new schematic `ng-add`
- Create schema definition `ng-add/schema.json`

```json
   // ng-add/schema.json
   {
     "$schema": "http://json-schema.org/schema",
     "id": "...",
     "title": "...",
     "type": "object",
     "description": "...",
     "properties": { ... }
   }
```

- Define `areYouSure` property of type boolean with x-prompt message, making the user confirm the action:

```json
    // ng-add/schema.json
    "areYouSure": {
      "type": "boolean",
      "x-prompt": "Are you sure?"
    }
```

- Create `ng-add/index.ts`
- Create new factory `ngAdd` and read `options`. Check if property `areYouSure` is true, then run helper functions. If `areYouSure`-property is false, then abort the action.

```ts
// ng-add/index.ts
export function ngAdd(options: Option): Rule {
  return (tree: Tree, _context: SchematicContext) => {
    return options.areYouSure ? chain([
      addPackageJsonDependencies(),
      installDependencies()
    ]) : tree;
  }
}
```

- Create factory with name `addPackageJsonDependencies` for adding custom library(`wdc2019`) to `package.json`.

```ts
// ng-add/index.ts
function addPackageJsonDependencies(): Rule {
  return (tree: Tree, context: SchematicContext) => {
    const dependency: NodeDependency = {
      type: NodeDependencyType.Default,
      version: '>=0.0.0',
      name: 'wdc2019'
    };

    addPackageJsonDependency(tree, dependency);
    context.logger.info(`Added "${dependency.name}" into ${dependency.type}`);

    return tree;
  }
}

function installDependencies(): Rule {
  return (tree: Tree, context: SchematicContext) => {
    context.addTask(new NodePackageInstallTask());
    context.logger.info(`🔍 Installing packages...`);

    return tree;
  }
}
```

- Create factory with name `installDependencies` for running new `NodePackageInstallTask()`. This task run `npm install` command.

```ts
// Example: How to run a task
context.addTask(new NodePackageInstallTask());
```

- Add ng-add schematic to `collection.json`

#### Part 2: Build and publish to verdaccio

- Start verdaccion in shell

```
verdaccio
```

- Build your schematic with `npm run build`
- Publish your library with:

```
NPM_CONFIG_REGISTRY=http://localhost:4873 npm publish dist
```

#### Part 3: Use your library in angular project

- Create new Angular Project with `ng new <projectNameHere>` or use an existing

- Go into angular project folder and add our schematic


### In your Angular project

-  add `.npmrc` specifying `verdaccio`

```
registry=http://localhost:4873
```

- Execute ng add

```
ng add wdc2019
```


- Test your schematic

```
schematics wdc2019:logger
```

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