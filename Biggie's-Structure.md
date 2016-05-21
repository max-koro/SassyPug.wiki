# How is Biggie structured?

When you open biggie's folder, you will see something like this:

> assets/
> > js/
> > > sections/

> > scss/
> > > modules/
> > >
> > > partials/
> > >
> > > vendor/

> build/

> gulp/
> > tasks/
> >
> > utils/

> node_modules
> > /...

> pug/
> > section/

> templates/
> > section/

> index.html
> gulpfile.js
> package.json

---

That's a bit bulky, innit? Well don't worry, we'll take it step by step!

If you are used to structured projects, you probably understood everything about it anyway, but for the sake of clarity let's go all over this structure again.

---


#### Assets

> assets/
> > js/
> > > sections/

> > scss/
> > > modules/
> > >
> > > partials/
> > >
> > > vendor/



So we have our `assets` folder, containing `js` and `scss`.
This is where we will write all our Javascript and Sass code. It will then automatically be compiled and processed, and sent to two files in our `build` folder. More about the `build` folder in the next paragraph.

The `sections` part of `js` is only here to help us organize our javascript files. This is usually where we put our section-specific code.

**Scss folders**

In `scss`, there are slightly more folders. (I like my code to be organized, OCD you know)

> modules/

Modules is the folder reserved to contain Sass code that doesn't output CSS.

_i.e. Functions, variables, mixins,..._

> partials/

Partials is the core of your Sass. Here you can break up your code in order to organize it. Don't forget to add a reference to your new or renamed pages in main.scss!

_i.e. header.scss, footer.scss, content.scss, nav.scss, sidebar.scss,..._

> vendor/

Vendor is where you put all your third-party code. This directory is meant to be static, it is all the side components you use to enhance your coding experience.

_i.e. jQuery (not recommended, CDN links are usually better), jQueryUI,..._

---


#### Build

Right after `assets`, we have this pretty folder here:

> build/

To make it short: **You won't use it.**

`build` is where all your compiled sass and javascript it output. This is where your final `.js` and `.css` files are stored for distribution once your code is compiled by biggie.

---


#### Gulp

Now let's get to an interesting folder if you want to edit biggie's features yourself.

> gulp/
> > tasks/
> > utils/

You probably know that gulp uses `gulpfile.js` (in our main folder) to give him instructions.

Well not in biggie. Not directly anyway.


In biggie, `gulpfile.js` will `require` our `index.js` file in our [gulp folder](https://github.com/mbusson/SassyPug/tree/master/gulp) to give him the necessary instructions. 

Our [index.js[(https://github.com/mbusson/SassyPug/blob/master/gulp/index.js) file will then start a `forEach` loop to read all the files in our [tasks folder](https://github.com/mbusson/SassyPug/tree/master/gulp/tasks).

It is **this** `tasks` folder that will contain our gulp instructions. Manipulate it at your own risk! ;)


`utils/` contains various utilities from biggie.

---


#### Node Modules

> node_modules
> > /...

This folder contains all of our node modules, generated [when we first installed gulp](https://github.com/mbusson/SassyPug/wiki/Getting-started).

Usually, we would recommend you leave this folder alone and execute all your plugin additions / removal from the console. Here are handy commands for this:


Example: installing LESS.

`npm install gulp-less --save-dev`

(You will then need to modify `gulp/tasks/` files accordingly.)


Example: removing Sass.

`npm uninstall gulp-sass --save`

(You will then again need to modify `gulp/tasks/` files accordingly.)

---


#### Pug (formerly Jade)

**(SassyPug only! Skip if you are using vanilla Biggie)**

> pug/
> > section/

In this section, you will find your `.pug` files. 

You can use, modify and add files here. This folder is where you can operate all the coding you want. Your `.pug` files will then automatically be compiled and sent to `templates`. If you are using SassyPug, you should never need to use the `templates` folder.

---


#### Templates

**(Biggie only! Skip if you are using SassyPug)**

> templates/
> > section/

This folder is where you can use, modify and add `.html` files.

---


## Miscellaneous

> index.html

This is your index. It will call the Templates and build up your web app accordingly.

> gulpfile.js

As stated a few lines ago, this is where the gulp-magic takes place. Refer to the Gulp section (scroll up this page :D ) for more details.

> package.json

Listing all the gulp plugins biggie is using, as stated previously. Again, refer to the Gulp section for more details.