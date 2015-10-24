Caleydo Web is a framework for data visualization on the web. 

 * [Caleydo Web Concepts](Caleydo-Concepts)
 * [Client API](ClientAPI)
 * [How to create a plugin](Create-a-plug-in.md)
 * [Plug-in design guidelines](Plug-in-Design-Guidelines.md)
 * [Server API](ServerAPI)
 * [Plugin List](repositories)


# Basics

## The Plugin System

TODO

## The Registry

Differences registry / directly from repository 

## Asyncronous Module Loading

TODO
 
# Getting Started

Use the [container](https://github.com/Caleydo/caleydo_web_container) repository to sets up the basic caleydo web platform. See the readme in the repository on how to install. 


# Creating an App

To create an app add a new folder that follows a specific structure to the plugin directory. 

What do the files in the app do:

  * index.html - standard html
  * main.js - this is where your custom javascript goes 
  * data - put data in this directory, define the data format via json in 
     * index.json defines the data
     * other files - contain the data
  * style.scss - contains your styles

# Data Structures 

The data structures are contained in the [core plugin](https://github.com/Caleydo/caleydo_core)/

## Retrieving Datasets

### list

### get



## Range


## Matrix

## Table


# Selections


# Parsing

Json definition of a file.

Example:
```
[
  {
    "name": "Anscombe II",
    "path": "anscombe_II.csv",
    "type": "matrix",
    "size": [12, 2],
    "rowtype": "row",
    "coltype": "dimension",
    "separator": ";",
    "value": {
      "type": "real",
      "range": [0, 12]
    }
  }
]

```
### Required Attributes

`name`: Any string
`path`: the path to the data, TODO: relative to what? 
`type`: matrix|table - TODO what else?
`size`: an array with the rows and columns, TODO: can we do auto?

### Opional Attributes
`separator`: default:, any legal string

