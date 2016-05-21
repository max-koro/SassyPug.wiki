# Getting Started

> ## TL;DR
> 
> `git clone https://github.com/baptistebriel/biggie.git folder-name` to install Biggie
> 
> `git clone https://github.com/mbusson/SassyPug folder-name` to install SassyPug
> 
> `cd folder-name && npm i && gulp`
> 
> Your site will be at `http://localhost:3000` by default using [browser-sync](http://www.browsersync.io)


## First installation of Biggie & SassyPug

Both frameworks are very easy to install. 

First-off, download the project from GitHub. Open your command prompt (I personally use Power Shell on Windows), navigate to your destination folder with `cd` commands _(e.g. on Windows, `cd Git/Project` if you want to download Biggie or SassyPug in your username/Git folder. 

You should then be in `C:\Users\YourName\Git\Project`)_ and enter the following command:


To install biggie:

`git clone https://github.com/baptistebriel/biggie.git folder-name`


To install SassyPug:

`git clone https://github.com/mbusson/SassyPug folder-name`


In this command line, replace `folder-name` by the desired name for your project.


Then you will need to install NPM, which is rather straightforward.


`npm i`


Make sure you are in biggie's folder when you enter this last command.

As you are still in the same folder, you should then install Gulp, which will read biggie's gulpfile.js and install all the needed Gulp Plugins accordingly.


`npm i gulp`


No errors? Good! If you get any error please Google it, we cannot cover these extensively. :)


## Every time you work on your project


_Every time you work on your project_, you will need to launch gulp in order for your default browser to automatically open a tab on localhost:3000 and perform all of Biggie / SassyPug's designed tasks. (Such as livereload or Sass / Gulp preprocessing). In order to do this, simply use the console to navigate to your projects folder. **In our example**, this would give:


**On Windows**
`cd Git/folder-name`


Once you are in your project folder, run gulp with:

`gulp`


That's it! Simple as!

Your console should then prompt you all of it's actions and open the tab in your default browser.
**/!\ If there is any error, this is when your console would prompt it. Sass compilation errors for instance. /!\**

There you go, ready to work with Biggie / SassyPug!