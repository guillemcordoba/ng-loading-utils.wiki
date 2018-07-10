**ng-loading-utils** contains the following:

# Directives
This directives will show a loading spinner and hide the host component automatically when the given data has not yet been loaded.
They also can receive custom components in the case of error or empty-collection, if not a default component will be shown.

## `syncLoading`
Receives any JS object.
Will show the loading spinner if the object does not exist or is a [falsy value](https://developer.mozilla.org/en-US/docs/Glossary/Falsy).

Input paramameters:
* **\<object\>**: the object to watch in order to shown the component or not.
* **empty** (optional): custom template, component or string to be renderer in case the object is an empty collection.

Examples:
 
`<div *syncLoading="loadingObject;empty:'The search returned no results'"></div>`

`<div *syncLoading="loadingObject;empty:emptyComponent"></div>` // Where the emptyComponent is defined in the .ts

`<div *syncLoading="loadingObject;empty:emptyTemplate"></div><ng-template #emptyTemplate>...</ng-template>`

## `asyncLoading`
Receives an `Observable` from [rxjs](https://www.learnrxjs.io/).
Will show the loading spinner until the observable emits any value and then show the host component.

Input paramameters:
* **\<object\>**: the object to watch in order to shown the component or not
* **empty** (optional): custom template, component or string to be renderer in case the object is an empty collection.

Examples:
 
`<div *syncLoading="loadingObject;empty:'The search returned no results'"></div>`

`<div *syncLoading="loadingObject;empty:emptyComponent"></div>` // Where the emptyComponent is defined in the .ts

`<div *syncLoading="loadingObject;empty:emptyTemplate"></div><ng-template #emptyTemplate>...</ng-template>`


## `ngrxLoading`