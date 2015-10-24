Caleydo Web concepts
====================

Basic principles
----------------

 * lazy loaded plugins, load them upon first need <br>
   -> implications: need way to describe plugins -> registry
 * central management of external dependencies <br>
   -> unified way to describe and resolve them
 * several abstraction layers <br>
   -> e.g. dataset is wrapped into an API with common interface

development environment
=======================

creating, managing and enforcing a unified development environment is challenging. Individual tools, such as python virtual environments provide ways to do that. However, creating a unified heterogeneous environment with external dependencies and tools (databases, multiple languages, ...) remains difficult. [Vagrant](http://vagrantup.com/) provides a central management by isolating the dev environment into a virtual machine. This allows that all members use a similar environment and also reduces the tackles handling different operating systems, versions, ... 

Since Caleydo Web is a collection of individual plugins. The Caleydo Web Container project acts as a management and unified container for the collection. This repository contains just of management utilities along with the Vagrantfile for creating the virtual machine. 

deployment
----------

registry.caleydo.org ... published compiled plugins with a specific version

building ... main challenge ... TypeScript dependencies, e.g. if parts of the core are used you need it for compilation in the same directory structure (neighboring) 

TODO

basic client frameworks
=======================

requirejs
---------
common problem in JavaScript: how to depend on other modules? simple approach -> global variables, modules register at one global variable (`$`, `_`, `angular`) and is accessible from everywhere.

pros: 
 * simple

cons: 
 * magic names 
 * assumptions
 * how to handle naming conflicts (e.g. lodash, underscore)
 * all dependencies has to be loaded before hand

alternative approaches:
 * commonjs e.g., node mode and mixed ones, e.g. [browerify](http://browserify.org)
 * amd (asynchronous module loading) e.g., [requirejs](http://requirejs.org/), [systemjs](https://github.com/systemjs/systemjs)

Idea: explicitly import other modules ... e.g. similar to import package in Java

Syntax:
```js
define(['exports', '<list of dependency modules names>'], function('exports', '<list of variables holding the dependencies>') {
 exports.Test = 5;
});
```

magic variable/dependency: `exports` .. used to define the public API of this module. other modules importing this module can access `Test`

example
```js
define(['exports', 'd3', './other'], function(exports, d3, otherone) {
  exports.magic = function(arr) {
    var arr_max = d3.max(arr);
        return Math.max(arr_max, otherone.Test);
  };
});
```
Two kind of dependencies: 
 * by name  (e.g. `d3` ) has to be defined within the config to the actual JS file
 * by path (e.g. `./other`) is a relative path without the `.js` appended. 

mixed mode supported by requirejs

```js
define(['require', 'exports'], function(require, exports) {
  var d3 = require('d3');
  var otherone = require('./other');
  exports.magic = function(arr) {
    var arr_max = d3.max(arr);
        return Math.max(arr_max, otherone.Test);
  };
});

require will scan the code for require call to convert it to the other full format.
```

ES6 Promise
-----------

ES6 defines a standard API for [Promises](http://promisejs.org/). Promises are an alternative way for the commonly used callbacks for asynchronous methods. 

pros (for me): 
 * unified interface, 
 * "return value" has a meaning again, 
 * simple chaining, 
 * parameters can be more flexible (where to put the callback argument?)

cons: 
 * different way of thinking 
 * one time Promise always promise

usage of a returned promise
```js
var r = someAsynFunction();
r.then(function(result) {
  return 5; //or
  return Promise.resolve(5); //or
  return someOtherAsyncFunction(result);
  return new Promise(function(resolve, reject) { //or
    //do my stuff
    resolve(5);
  });
});
```
`then` will be executed after the promise resolved. Promises are a state machine (`init`, `resolved`, `rejected`). `then` handler can return a value or another promise. This allows simple chaining, e.g. `loadData().then(convertData).then(parseData).then(visualize);`

utility functions: 
```js
Promise.all([array of promises]) // returns a promise resolved when all are resolved
Promise.resolve(value) // wrap the value as a resolved promise
Project.reject(error) // wraps the error as rejected promise
```

usage in Caleydo Web: where possible in favor of callbacks, e.g. `ajax.getJSON(url)`, `matrix.data()`, `plugins.list(matrix)`, ...

server basic frameworks
=======================

flask
-----

**Note**: maybe abstracted away soon

Flask is a micro python web framework using annotations for declaring accessible urls. In Caleydo Web the underlying standard WSGI is used as basis with this as default implementation. 

usage (*note: untested*)
```python
app = flask.Flask(__name__)

@app.route('/hello')
def hello_world():
  return 'Hello ' + flask.request.values.get('user', 'World')

@app.route('/mambo/<n:int>')
def mambo_number(n):
  return 'Mambo #'+str(n)

app.run()  
```

The registry
============

The problem: we want lazy loading of modules but which one should we load, if we don't load them?

solution: metadata, aka registry

e.g., a visualization plugin for a matrix. We wanna avoid direct dependency so we query the registry for all vis plugins able to show a matrix. One might be a heatmap. 

where: `package.json`
notation: 
```json
"plugins": {
  "web":  [
    {
      "type": "plugin type, e.g. vis",
      "file": "js/python file name implementing it [main]",
      "factory": "factory method used to instantiate it [create]",
      "extra_fields": "extra fields describing this plugin"
    }
  ]
}
```

how to query? two modules in the client and server using the same API: `plugin.list(<plugintype|filter function>)` see details: https://github.com/Caleydo/caleydo_core/blob/master/plugin.ts

registry resolution
-------------------
Now the list of loaded plugins is determined during **build** time. All the available `package.json` files are parsed and two files generated: `registry.json` and `caleydo_launcher.js`. The former one is used by the server. The latter initializes the client core and launches the JS main app. This ensures that the core is initialized before all other components depending on it. In addition, a file called `caleydo_web.js` is generated that is a simple wrapper hiding the internal requirejs initialization. 

Specific APIs
=============

Range
-----

source files: range.ts, range.py



caledyo_core
------------
 * main.ts ... mainly utilities, e.g. for accessing get parameters
 * event.ts ... event mechanism using global events class inheritance
 * math.ts ... simple stats helper
 * ajax.ts ... wrapper around different ajax provider (JQuery, D3) using a promisified interface
 * geom.ts, 2d.ts ... 2d plane operations and utilities, e.g. bounding boxes
 * range.ts ... range implementation
 * datatype.ts ... datatype definition file
 * (vector|matrix|table|stratification)[_impl].ts, definition and implementation of standard data types
 * data.ts ... data query/filter and convert manager
 * idtype.ts ... id type and selection manager
 * plugin.ts ... unified access to plugins defined in the registry
 * vis.ts ... custom wrapper around plugin.tx for vis plugins
 * multiform.ts ... implementation of the multiform approach, e.g a proxy around different vis types

Datatypes
---------
Datatypes are just a specific plugin type implementing a minimal interface `datatypes.IDataType`

basic principles: 
 * *metadata* 

   the description contains the most important meta data (types, dimensions, value types, ranges,...)

 * *subsetting/views* 

   subsetting a matrix/vector results in another matrix/vector. e.g. a taking just the first half of vector is just another vector, the visualization doesn't have to even know that. A subset is just a special view on the raw data no data is copied unless needed

 * *ids and annotations*

   every annotation (e.g. gene symbol EGFR) is assigned a unique integer id on the sever side (e.g. 5). ids are used for selection since they are more efficient to handle than strings. Actually the ids of a dataset are accessible as a multi-dimensional `range`. 

 * *selection work in the dataset domain* 
   a visualization just selects data within its dataset. e.g. the first row/column is selected nothing more. Similarly the (global) selections are converted to the dataset domain. e.g. the vis will be notified that rows 1 to 3 are selected. Internally the row indices are converted to their corresponding unique id numbers and these are selected within the idtype. 

server side principles

 * datastores

   datastores are plugins that support different types of storage. current ones https://github.com/Caleydo/?utf8=%E2%9C%93&query=caleydo_data + a default one for [CSV files](https://github.com/Caleydo/caleydo_server/blob/master/dataset_csv.py). A datastore is a unified way to list, upload, delete, and modify a datsets. 

 * numpy
   
   matrixes and vectors are accessible as numpy arrays. ranges support conversions to numpy selectors

 * TODO: filter, selection, query



vis.ts
------

visualization `vis.IVisIntance`, factory pattern: `create(data: datatypes.IDataType, parent: DOMElement, options)`

Sample Projects
---------------

--> https://github.com/Caleydo/?utf8=%E2%9C%93&query=sample


