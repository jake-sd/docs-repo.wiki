### Why Grunt?
Grunt tasks do a lot of hard work so you don't have to. Some examples include: 
- Compile Sass and Less files 
- Concatenate Javascript files 
- Minify CSS files 
- Help create SVG sprite sheets 

The best thing is there is a lot of documentation already written to help you get up and running quickly. This is one basic example we use here at work to start most projects. Find out more at: http://gruntjs.com/getting-started

### Base Installs
(Using Terminal) Get it installed globally (don't have NPM installed? Get it here https://www.npmjs.com/):
```
npm install -g grunt-cli
```

Next go to your project directory and get Grunt set up, for Wordpress this could be wp-content/theme/themefoldername

Below installs Grunt and creates a package.json file (npm init)

```
npm install
npm init
npm install grunt --save-dev
```

### Install Packages
The sample Gruntfile.js in this repo uses all of these packages, you can find more by searching in cyberspace.

```
npm install grunt-contrib-uglify --save-dev
npm install grunt-contrib-sass --save-dev
npm install grunt-contrib-cssmin --save-dev
npm install grunt-contrib-watch --save-dev
```

### Save Gruntfile.js to project folder
Grab the file from this repo and save it in your project folder

### Folder setup
You should create these if they aren't created already, Gruntfile.js is set up to minify CSS and JS files into same folder but adding .min to the file name (style.min.css, scriptz.min.js). --Does not concatenate them--
```
css/
js/
sass/
```

### Running Grunt
```
grunt // typing this will run all Grunt tasks
grunt watch // will watch folders like sass for changes you can add items to watch
grunt cssmin // will only run the cssmin task
grunt uglify // will only run the uglify task
```

### Notes
The concat task is commented out in the Gruntfile.js, it works but we have found that concatenating JS files can sometimes cause issues. Didn't want to put it as a default setup. 