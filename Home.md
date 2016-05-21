Welcome to the Biggie & SassyPug  wiki!

# Biggie & SassyPug

Biggie is a Javascript application boilerplate based on [Bigwheel](https://github.com/bigwheel-framework), a minimalist framework from [Jam3](http://www.jam3.com/). The project is held and tailored by [Baptiste Briel](https://github.com/baptistebriel/) and can be found [here](https://github.com/baptistebriel/biggie).

SassyPug is derived from [biggie](https://github.com/baptistebriel/biggie), and basically adds a few variations in features. This side-project is held by [Maxence Busson](https://github.com/mbusson) and can be found [here](https://github.com/mbusson/_SassyPug/).

# Features

- [x] Sass preprocessing
- [x] Browserify, babelify and uglify Javascript files (automatically uses `build/app.js` for dev, `build/app.min.js` for prod)
- [x] Optimize all assets (CSS, JS, fonts, and images) for production
- [x] Livereload (refreshes the browser automatically whenever you save a file)
- [x] Offer a stable and simple structure to manage and animate your contents
- [x] Fancy utilities described in Part.3 of the Tutorial

With SassyPug, you also get additional features:
- [x] Pug (formerly Jade) preprocessing
- [x] jQuery and GSAP native implementation
- [x] Automatic Linting of Javascript files

Consider using Biggie instead of SassyPug if you have no use for these features, for the sake of a more lightweight project ;)

## Tutorial

This tutorial will guide you through the use of Biggie & SassyPug. It is quite bulky but lays out the basics in order to get a good grasp on what's actually going on.

Part 2 is broadly based on [bigwheel's documentation](https://github.com/bigwheel-framework/documentation). The third part is about the use of [biggie](https://github.com/baptistebriel/biggie). Fourth part dispenses handy information to make the best out of the framework. Most of these are really helpful if you're not used to frameworks and boilerplates.

##### Part 1:
- [Getting started](https://github.com/mbusson/SassyPug/wiki/Getting-started) (Installing and launching Biggie/SassyPug)
- [Understanding the framework's structure](https://github.com/mbusson/SassyPug/wiki/Biggie's-Structure) (Biggie's organizational overview)

##### Part 2:
- [Managing content with Bigwheel](quickstart.md) [SOON]
  - [Introduction](quickstart.md) [SOON]
  - [Understanding and defining Routes](quickstart.md) [SOON]
  - [Understanding and managing sections](quickstart.md) [SOON]
  - [Good to Know](quickstart.md) [SOON]
      - [Miscellaneous](quickstart.md) [SOON]
      - [Things to look out for](quickstart.md) [SOON]

##### Part 3:
- [Handy template and utilities with Biggie](quickstart.md) [SOON]
  - [CSS GetRect calls](quickstart.md) [SOON]
  - [Javascript utilities](quickstart.md) [SOON]
      - [arrayFrom(opt)](quickstart.md) [SOON]
      - [clamp(min, value, max)](quickstart.md) [SOON]
      - [scrollTop](quickstart.md) [SOON]
  - [Biggie-specific utilities](quickstart.md) [SOON]
      - [getSlug(req)](quickstart.md) [SOON]
      - [createPage(req, slug)](quickstart.md) [SOON]
      - [loadPage(req, view, done)](quickstart.md) [SOON]

##### Part 4:
- [Good to know...](quickstart.md) [SOON]

## TL;DR?

If you don't want to go through the trouble of reading the entire tutorial, or if you want to refer to only a tiny part of Biggie's mechanics, feel free to use the Wiki on the right-hand-side of this page!

We only recommend skipping the Tutorial if you are well-used to all those various frameworks and boilerplates, or have a very quick understanding (you genius, you! ;) ).

## Todo

- [ ] Automatic Linting of Javascript files
- [ ] Finishing documentation

### Examples

- [oursroux.com](http://oursroux.com)
- [flavinsky.com](http://flavinsky.com)
- [pierrelevaillant.me](http://pierrelevaillant.me)
- [bbriel.me](http://bbriel.me)
- [bigwheel-framework/built-with-bigwheel](https://github.com/bigwheel-framework/built-with-bigwheel)
- & more to come!

### License

MIT, see [LICENSE.md]().