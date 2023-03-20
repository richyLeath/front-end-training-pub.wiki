## Watch mode 

Can set the compiler to watch for saves and automatically run the compiler after

`tsc <filename.ts> --watch (or -w)`

Shouldn’t quit out while developing, save, let it compile then Ctl-C.

## Compile multiple files/project 

In the directory where the project is, from the terminal run: `tcs –init`

This will create tsconfig.json file which setsup the compiler configuration.

If now run `tsc –watch`, the whole projects will be watched for changes and will recompile on a change.

## Exclude/Include files

Can exclude or include files from the compilation by updating the tsconfig.json file. At the end, after all the config options add:
…},
“exclude”: [“filename.ts”, “anotherfilename.ts”],
“include”: [“fileOne.ts”, “fileTwo.ts”, …all other files I want to compile.] // use this when you want to specify all the files you want to include.

## Compilation target

In the tsconfig.json, can set the”target” option, which sets the version of javascript to compile to. So can compile to more modern version.

## Core libs

In the tsconfig.json, can set the”lib” option. If not set, will automatically assume defaults, based on the target e.g. Map object available in es6.

## Source Map

In the tsconfig.json, can set the “sourceMap” option to true, this will generate map files alongside the .js files so that you can debug in typescript files in the browser.

## Rootdir and Outputdir

In the tsconfig.json, the outputdir allows  you to specify a directory (that you should have created) that the .js files are created in. E.g. ./dist.
The rootdir allows you to specify where your source (ts) files should reside. E.g. ./src

## Stop emitting files on error

“noEmitOnError” : true – set this if you don’t want to create the js files if the ts file has an error in it.

## Strict Compilation 
Can set “strict” true/false or can set individual strictness
* noImplicitAny: If true, need to set the type of parameters, can’t assume any.
* strictNullChecks: If true, show error if value could be null
  * need to use ! after value for any value that may be null to show you guarantee it will have a value.
  * If you don’t know it will be present, wrap the code using the value in a scope, based on the presence of the value e.g. if (button) { … }
* strictFunctionTypes: Can impact on working with inheritance of function types.
* strictBindCallApply: When you have an argument to an event handler, ensures you bind a value to that handler for that arguement e.g. onClickHandler.bind(null, “I must include this value”);
* alwaysStrict: ensures the js files always include the using strict tag.

## Code quality
* noUnusedLocalVariables: show error if you don’t use the local variable.
* noUnusedParameters: show error if you don’t use a parameter
* noImplicitReturns: show error if you leave a path in a function that doesn’t have a return when other paths do. Must at least have return;

## Debugging in VS Code
* Enable sourceMap in tsconfig.js
* Go to Run and start debugging
* Select webapp: Chrome
* Should just work. I was given the option to create a launch.json file which I did.
