## Logging schematic

- Please check the following [Guide](./test-schematic) to see how schematics can be tested locally.

## Prettier schematic

- [Test your schematic](./test-schematic)

## Component schematic

- create `component-generator/schema.json`
- Describe your schematic by adding a schema.

   ```json

   ```

- create `component-generator/index.ts`
- To save some time, you can reuse a prepared file template for the component
- You will find the template n `assets/component/generator`
- Take the template and merge the options into it
- Finally merge the template in the existing `HostTree`

- [Test your schematic](./test-schematic)

### Hints

```ts
apply(url('./files', [ ... ])

applyTemplates({ ...options, ...strings })

chain([mergeWith(templates)]);
```


## ng-add schematic

- [Test your schematic](./test-schematic)

## ng-update schematic

- [Test your schematic](./test-schematic)