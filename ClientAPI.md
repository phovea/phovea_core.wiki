Notes:
==================
* problems: 
 * currently just synchronous stuff -> mapper, accessors, slices, ...
   -> almost everything should return a **promise** (P!)

missing:
 * undo, provenance support, should cover: -> cmd pattern (do + undo cmd)
   * selection?
   * add/remove components
   * move components
 * color management .. or part of the metadata
 * multi tab support
   how to communicate, how to sync, how to handle closing
 * computation: clustering,...
 * projection: aggregate a range using the mean, map based on columns, rows,...

Core
==================
## Traits

We treat traits as contracts on what certain things should do and which interface they should follow. 

### Selection trait
Anything that is selectable, must implement the selection trait. You can use the SelectAble class to do that. The trait defines: 

    s.on("select", function(range, type))
    s.on("deselect", function(range, type))
    s.select(range, type="select")
    s.deselect(range, type="select")
    s.select(type="select") ... P! return the selected range


### 2ddata trait
    s() = s(range.all)
    s(range) -> [][] P! 
    s.view(range) 2ddata ... return a view of the matrix for the given range
    s(i,j) ... P! return the specific item
    s.nrow .. number of rows
    s.ncol
    s.dim .. [nrow, ncol]

## range
desc: 1d range, 2d range (cells), or n-d?

    range.toString ... encodes the range into a short string
    range.parse ... decodes the toString code
    static range.all

missing:
 * accessor
 * creator
 * idtypes

possible notation 

    range = drange { ',' drange }
    drange = selection | union | all
    selection = id | xrange
    union = '(' selection { ',' selection} ')'
    all = ''
    id = string | number
    xrange = from [ ':' to [ ':' step ] ]
    from = number
    to = number
    step = number

examples

    assuming length = 10
    1:5     ... 1,2,3,4
    1:5:2   ... 1,3
    (1,2,4) ... 1,2,4
    1:-2    ... 1,2,3,4,5,6,7 - FIXME find out what numpy does
    8:1:-2  ... 8,6,4,2

what about: 
 * negative indices (numpy (2:-5) ..2 to length-5)
 * negations  (in R: -3 ... all but 3)
 * should it be the union of the selected ids or the list of ids (1:3, 2) = 1,2,2 or 1,2

## idtype
traits: ```selection```

    idtype.name
    idtype.color
    idtype.description
    idtype.mapto(idtype) -> P! mapper ... returns a mapper to a given idtype


## valuetype

    valuetype.name
    valuetype.type

types: real, int, category, category_ordinal, string, 

## categorical valuetype

    valuetype.categories -> [category]


## category

    category.name
    category.color
    category.value ... number representation


## mapper

    mapper.from -> idtype
    mapper.to -> idtype
    mapper(id...) -> [] P!
    mapper([id]) -> [] P!

Data
==================

## matrix
traits: ```selection, 2ddata```

    matrix.cols ... P! array of column ids
    matrix.rows ... P! array of row ids
    matrix.colidtype -> idtype
    matrix.rowidtype -> idtype
    matrix.type -> valuetype
    matrix.map(f, valuetype) -> matrix
    matrix.flat(order: "row")  -> vector ... return a flat vector view array of all the data in the given order, row or column major
    matrix.clone() -> matrix P! ... deep clone
    matrix.t -> matrix ... transpose view

## vector 
traits: ```selection```

    vector.idtype -> idtype
    vector.type -> valuetype
    vector.length
    vector.map(f, valuetype) -> vector P!
    vector() = vector(range.all)
    vector(i) -> P!
    vector(range) -> [] P!
    vector.view(range) -> vector ... returns a view

## table 
traits: ```selection, 2ddata```
desc: a bunch of vectors

    table.colidtypes -> [idtype]
    table.rowidtype -> idtype
    table.col(i) -> vector

## sequence 
traits: ```selection```
desc: what is the difference to a vector?

    sequence.idtype -> idtype

## graph
traits: `selection`

    graph.nodes -> [Node]
    graph.edges -> [Edge]
    graph.nodeidtype -> idtype
    graph.edgeidtype -> idtype

### Node
TODO

### Edge
TODO   

## set
traits: selection
desc: similar to vector, without direct access

    set.idype

TODO

## stratification
traits: selection
desc: a set of sets + per set a name,color

TODO

Visualizations
==================

## vis
desc: similar to GLElementFactory features

    vis.data(vector|table|matrix)
    vis.dim -> [width, height]
    vis.on('event', function) ... event handler
    vis.option('option'[, value]) ... set/get options
    vis.option({ ... }) ... set a bunch of options
    vis.option() ... return an object with all options and their values and descriptions    
    vis.name
    vis.icon ... data encoded icon ... alternative a small svg snippet factory
    vis.description

possible features: 
 * locators ... where polygon, box, circle is a given id shown
 * lookups ... inverse locators .. what ids are shown at the given position
 * canRepresent(data) ... whether the given data can be represented using this vis

Layouts
==================
e.g. grid, Entourage, free, force -> can d3 layouts, bootstrap grid be used?

Services
==================
suggestion AMD compatible + global name: `C` and `Caleydo` if needed

idea is that it completely wraps the server api and that the core classes will be asynchronous and lazy. i.e. it load the matrix meta data (sizes, types) at the beginning but not dynamic data (colids, rowids, data) - they will be loaded lazily -> may result in a sparse vectors / matrices to handle. Similar with the vis -> just a proxy is loaded with: label, icon, descriptions, but not the actual code to show stuff. 


 * data

 data accessors, list dataset of specific types + data getters

 * metadata

 idtype management + mapping services

 * vis 

 vis registry: list, query, and select individual visualizations

 * layout

 layout registry for vis components

 * io

 import / export things

 * 
