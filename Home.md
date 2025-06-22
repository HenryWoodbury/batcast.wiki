# Batcast



## Development Notes

After some experimentation I've built the app with the following tools:

* [Rollup](https://www.npmjs.com/package/rollup) for bundling
* [Vitest](https://www.npmjs.com/package/vitest) for unit testing

My original goal was to use Vite as a bundler and Jest as a test frameworks, but found problems with both as described in the following sections.

### Rollup vs. Vite

An enormous hurdle in using [Vite](https://www.npmjs.com/package/rollup) to bundle a Chrome extension is that extension entry points may **not** use dynamic imports. Unlike the underlying Rollup library, Vite does **not** support the use of an array of inputs and outputs.

There is a very informative discussion of this issue here: [Support multiple inputs when "output.inlineDynamicImports" is true](https://github.com/rollup/rollup/issues/5601)

One alternative to the custom shell scripting described in that thread is to use Rollup directly without recourse to Vite's dev server.

Rollup utilizes standard ES module imports and exports to optimize library bundling. Ironically its value in the case of bundling an extension is not its ESM support, but its support for inline bundling for an array of individual input and output entry points (each set to `inlineDynamicImports: true`).

The actual implementation utilizes several plugins, including the [@rollup-extras/plugin-copy](https://www.npmjs.com/package/@rollup-extras/plugin-copy) for copying over html, css, and binary files.

The input files that directly import JSON require [@rollup/plugin-json](https://www.npmjs.com/package/@rollup/plugin-json) as a plugin.

On `npm run build` Rollup throws a warning:

`(!) [plugin typescript] @rollup/plugin-typescript TS5096: Option 'allowImportingTsExtensions' can only be used when either 'noEmit' or 'emitDeclarationOnly' is set.`

This is a known issue internal to Rollup. The warning is incorrect. There's a long discussion here: [allowImportingTsExtensions warning](https://github.com/rollup/plugins/discussions/1536).

### Vitest as a Standalone

The advantage of Vitest over Jest is its native support for ESM and Typescript. It was very easy to set up Vitest for my initial unit tests focused on pure functions, mostly in the `src\lib` folder.

Vitest uses the Jest API so it is also very easy to translate Jest tests into Vitest tests.

While Vitest is designed to be used with Vite and utilize the `vite.config.ts` file, Vite is not a necessary dependency. Instead, a `vitest.config.ts` file can be used to manage test configuration.

Install Vitest:

`npm install -D vitest`

Install types for the Jest API:

`npm i --save-dev @types/jest`

A very simple `vitest.config.ts` file:

```
import { defineConfig } from 'vitest/config'

export default defineConfig({
  test: {
    globals: true
  }
});
```

The `globals: true` property sets Jest API test functions globally so they don't have to be declared in each test.