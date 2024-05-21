`ssg-api` is a provided as a native ESM package, so:

- you may want to enable them in your node version, using the `--experimental-vm-modules` option;
- it may [not be supported by all test frameworks out of the box](https://stackoverflow.com/a/66279352/650104).

For instance, [Jest will require some specifics](https://jestjs.io/fr/docs/ecmascript-modules) in its `jest.config.js` to transform the package code (here as ts-jest config):

```ts
/** @type {import("ts-jest/dist/types").InitialOptionsTsJest} */
export default {
  preset: "ts-jest/presets/default-esm",
  modulePaths: ["node_modules", "src", "."],
  testEnvironment: "node",
  modulePathIgnorePatterns: ["dist\/.*", "node_modules/(?!@googlemaps)/"]
}
```

or if you want to avoid test framework headaches, just use [testscript](https://github.com/Javarome/testscript) ;) 
