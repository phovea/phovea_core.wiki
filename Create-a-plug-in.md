# Introduction

Plug-ins are [require.js](http://requirejs.org/) modules with an additional meta-data description as section within its `package.json` file.

The [package.json](https://www.npmjs.org/doc/files/package.json.html) is the one from node-js. The dependencies should list the [bower.io](http://bower.io) compatible dependencies. In addition, there is a new section `caleydo` for customizing and defining the actual plug-in within Caleydo.

`package.json`:
```JSON
{
  "name" : "..."
  "peerDependencies" : {
    "caleydo_core": "*"
  }
  "caleydo" : {
    "plugins" : {
      "web : [{
         "type": "<plugin type>",
         "id": "<plugin id same as directory>",
         "name" : "human readable name",
         "file" : "<module name>"
      }],
      "python": [...]
    },
    "dependencies": {
        "web": {
           "d3": ">=3.5.5"
        },
        "python": { ... }
    }
  }
}
```

## plug-ins

A list of caleydo plug-ins which this "physical" plug-in provides. 

Every plug-in is described by the following entries: 

```typescript
export interface IPluginDesc {
  /**
   * type of plug-in, a name by convention for identifying different plug-in types
   */
  type : string;
  /**
   * name of the plug-in, should be unique within a type
   */
  id: string;
  /**
   * human readable name
   */
  name : string;
  /**
   * name of the require.js module to load
   * @default <name>/main
   */
  module : string;
  /**
   * name of the method, which is the entry point of this plug-in
   * @default create
   */
  factory: string;
  /**
   * version of this plug-in
   * @default 1.0
   */
  version: string;
  /**
   * optional description of this plug-in
   * @default ''
   */
  description: string;
}
```

Every plug-in has to have an entry method for creating the plug-in related content. Multiple plug-ins are possible file by specifying the same module but different factory methods. 

Besides this generic description, specify plug-in types can require additional fields, as it is done by the vis plug-in type.


***

**Note**: you may want to include some functions within the plug-in description. For example, within a vis plug-in you can specify a filter function. However, plain JSON doesn't support functions. Therefore a small wrapper is available using the `"eval!<code>"` pattern. During generation all entries of this kind are replaced by `<code>`. Since the final configuration is JavaScript file, you can include functions by this adapter.

***

## requirejs-config

You may want to customize the requirejs configuration, i.e. in case you have to shim a dependency, since it doesn't support AMD loading. The elements of this entry are deeply merged in the final requirejs config. 

***

**Note**: you may want to use the path to the installed bower dependencies. The magic variable: `${baseUrl}` will be automatically replaced by the path during generation

*** 

## requirejs-bower

By default, all dependencies are collected, installed using bower, and further processed to include them in requirejs. For each dependency the main entry in the corresponding `.bower.json` file is used to create a requirejs config entry. However, you might want to disable processing for specific dependencies, and configure it by your own, using the previous `requirejs-config` section. In the `ignore` property a list of bower components can be defined, which should be ignored during processing.

# Create a Vis Plug-in
A visualization plugin is used to create a visualization for a [[DataTypes]]. 

## Description Extensions
Besides the generic description, two additional optional fields are possible. 

```Typescript
/**
 * @param dim array containing the data dimensions returned by IDataType.dim
 * @returns {*[]}
 * @default: () => NaN
 */
size: number[]
size: (dim : number[]) => number[]
/**
 * optional filter for which datatypes this vis can be applied to
 * @param data
 * @returns {boolean}
 * @default: () => true
 */
filter: string
filter: (data : datatypes.IDatatype) => boolean

/**
 * optional the icon of this plugin, it should be an url relative to the plugin dir, which can be used as css background-image argument 
 */
icon: string


/**
 * optional alternative variant of defining a background by specifying a css class, e.g. a fontawesome css class
 */
iconcss: string
```

The `template` folder contains a template for creating a new vis plugin.

 * `style.scss`
   the optional style file of this vis plugin. By convention every vis plugin should restrict its style to a namespace, i.e. a CSS class. The CSS file will be referenced within the module using [require-css](https://github.com/guybedford/require-css).
 * `main.js`
   the main module file of this plugin
  
[[Plug-in-Design-Guidelines]] contain a set of best practices to create a reusable plug-in. 

## Main.js



# Create a Datatype Plug-in

`template-datatype.ts`

see [[DataTypes]]

Typescript for improved security