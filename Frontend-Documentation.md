#Front End Components
**Bower** - Used for javascript dependencies:
	We will have to add our javascript dependencies to the Gruntfile that we create and then use them once we build.

**Grunt** - Used to build, minify, and concat all of our asset files (js, sass/css) and move them into the correct directory

**JS Dependencies** - These are the javascript libraries that we plan on using.
AngularJS

# Directory structure
```bash
app/
    api/
        services.js # this is where our api calls lay
    feed/
        feedController.js #logic for this page
        tipDirective.js # special directive for tags (see tip.html)
        …
    contributors/
        …
    assignments/
        … 
    sass/
        contributors/
            contributor.scss
        ...
        site.scss
        nav.scss
        site-vars.scss
    moderator.app.js # initializes app
    moderator.routes.js # creates routes for each page
assets/ # Build folder (all compiled assets and website go here).
    css/
        styles.css # Compiled css
    js/ # Compiled js
        scripts.js
    templates/
        tip.html # template for our tip directive
        assignment.html
bower_components/ # javascript dependencies
    angular/
        angular.js # this gets compiled and put into scripts.js
index.html
Gruntfile.js
Makefile # this will do all of the compiling for you
```
