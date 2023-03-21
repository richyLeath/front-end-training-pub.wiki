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
```///<reference path="a-filename-and-path.ts" />```

Then the code that uses it also needs to be in a namespace with the same name

```
namespace App {
   ... uses Draggable }
```

Also need to go in to the tsconif.js file and set the outFile to a javascript file that will bundle together all the namespaces e.g **"outFile":"./dist/bundle.js"**. May also need to set the "module" to "amd".
