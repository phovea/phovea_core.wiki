Currently three datatypes are available. However since a datatype is just another plug-in type, they can be easily extended. See [[Create-a-plug-in]] for more information.

Datatypes are currently developed in TypeScript ensuring type safety and avoiding simple errors. 

# IDataType
In `caleydo-datatype.ts` the generic interface for datatypes are described. Every datatype has to implement the `IDataType` interface. Specific instances of a datatype will be described using a variant of an `IDataDescription` 

```Typescript
/**
 * basic description elements
 */
export interface IDataDescription {
  name: string;
  id: string;
  type: string;
}
/**
 * basic data type interface
 */
export interface IDataType extends events.EventHandler {
  desc: IDataDescription;
  /**
   * dimensions of this datatype
   * rows, cols, ....
   */
  dim: number[];
}
```
# Vector
`caleydo-matrix.ts`

A vector is a 1-dimensional set of elements along with row ids. 

# Matrix
`caleydo-matrix.ts`

A matrix is a 2-dimensional set of elements of the same type. In contrast, a [table](#table) is a set of individual 1-dimensional columns. 


# Table
`caleydo-table.ts`

A table is a set of 1-dimensional vectors having all the same row ids. 