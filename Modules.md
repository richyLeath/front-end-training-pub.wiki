## Namespaces
Can namespace code so will only be available by using the namespace

Use the namespace keyword and an actual name for the namespace to wrap your code.
Add export to all the code you want to be available outside of the namespace
```
namespace App {
  // Drag & Drop Interfaces
  export interface Draggable {
    dragStartHandler(event: DragEvent): void;
    dragEndHandler(event: DragEvent): void;
  }
```

To use the namespace code elsewhere, you need to add the following to the top of the file using the namespace
`///<reference path="a-filename-and-path.ts" />`

Then the code that uses it also needs to be in a namespace with the same name

```
namespace App {
   ... uses Draggable }
```

Also need to go in to the tsconif.js file and set the outFile to a javascript file that will bundle together all the namespaces e.g **"outFile":"./dist/bundle.js"**. May also need to set the "module" to "amd".

## Using ES Modules

This is just using the **import** we use in REACT.

`import {Draggable, Droppable} from './drag-and-drop.js';`

Note: It needs to be the js file you are importing.

Also, for the code you want to export (classes, interfaces, consts, functions etc), you still need the export keyword in front of each code item.

For this to work, need to set module to "es2015" and comment out the outfile entry.
Also in the index.html class, where you are importing the script add type="module" e.g. <script type="module" src="...></script>

### Different forms of import

Can group imports where you have a file containing multiple things to import using "* as"

`import * as DragDrop from './drag-and-drop.js';`

Then when you need to use code from the file, you use the alias:

```
DragDrop.Draggable = ...
DragDrop.Droppable 
```

Can also use aliases when only importing one.

`import {Draggable as Draggy} from './drag-and-drop.js';`

Can also set something as default in the file e.g. could set Draggable as export default Draggable.

Then to import:

`import Draggable from  './drag-and-drop.js;'`

### importing constants

When you import a constant in to multiple files, the actual code to containing the constant is only run once.