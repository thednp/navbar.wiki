You have 3 build tools for building custom builds

* `$ npm run build` - to compile and minify the ES6/ES7 source **navbar.js** and **navbar.min.js**
* `$ npm run compile` - to compile and minify the **navbar.less** and other demo related sources
* `$ npm run bundle` - to execute both the above in paralel
* `$ npm run polyfill` - to build the polyfill

# Custom CSS Builds
You can create your own custom styling, here's a quickie:
* create a new file for instance `src/scss/my-navbar.scss`, 
* include the mixins and variables' values you need (check out the demos for more)
* run the below script

```
node compile.js INPUTFILE:src/scss/my-navbar.scss OUTPUTFILE:path-to/src/css/my-navbar.min.css MIN:true
```