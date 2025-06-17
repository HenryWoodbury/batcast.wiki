# Batcast



## Development Notes

### Using Vite as a Bundler

An enormous hurdle in using [Vite](https://www.npmjs.com/package/rollup) to bundle a Chrome extension is that extension entry points may **not** use dynamic imports. Unlike the underlying Rollup library, Vite does **not** support the use of an array of inputs and outputs.

Multiple input files mapped to an output with `inlineDynamicImports: true` will throw an error.

There is a very informative discussion of this issue here: [Support multiple inputs when "output.inlineDynamicImports" is true](https://github.com/rollup/rollup/issues/5601)

One alternative to the custom scripting described in that thread is to use rollup directly without recourse to Vite's dev server.
