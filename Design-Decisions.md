While building Denali, we encounter many key design decisions that must be made. Often times, these decisions will be revisited in the future as circumstances change, Denali evolves, and new contributors arrive.

The goal of this page is to document some of the rationale for these design decisions to help our future selves remember the relevant discussion points, as well as help contributors get up to speed faster.

## Why doesn't Denali use a bundler (i.e. Rollup, Webpack)?

Bundlers provide a few benefits:

* Build step - many bundlers have turned into full fledged build systems in addition to simple bundling. We use Broccoli for this, which tends to be more robust and fits nicely with our addon system.
* Reduced bundle size via tree shaking - this is nice, but less critical for server applications than browser applications.
* Concatenated output - again, nice, but not crucial for server apps

On the other hand, bundlers introduce a non-trivial amount of complexity to the build process. Note that none of these are impossible to work around, but they add up:

* Denali leans heavily on dynamic imports via the container injections, which cannot be analyzed statically, meaning we miss out on a lot of the benefits of tree shaking
* Bundlers work best if you are dealing with the complete source code at build time. But Denali addons are precompiled before publishing, so the consuming app's bundler would need to consume the precompiled bundle for each addon. This becomes [problematic](https://github.com/rollup/rollup-plugin-commonjs/issues/139) by itself, and even worse with deep imports (i.e. how would the bundler import handle `import 'denali-auth/actions/login'` if denali-auth only shipped with the bundled `addon.js` file).