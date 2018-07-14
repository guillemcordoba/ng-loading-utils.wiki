This directives will show a loading spinner and hide the host component automatically when the given data has not yet been loaded.
They also can receive custom components in the case of error or empty-collection, if not a default component will be shown.

[Demo](https://stackblitz.com/edit/ng-loading-utils-demo?file=src%2Fapp%2Fapp.component.html)

## `syncLoading`
Receives any JS object.
Will show the loading spinner if the object does not exist or is a [falsy value](https://developer.mozilla.org/en-US/docs/Glossary/Falsy).

Input paramameters:
* **\<object\>**: the object to watch in order to shown the component or not.
* **empty** (optional): [custom template, component or string](https://github.com/guillemcordoba/ng-loading-utils/wiki/Directives#error-or-empty-custom-template-component-or-string-parameters) to be renderer in case the object is an empty collection.

Examples:
 
`<div *syncLoading="loadingObject;empty:'The search returned no results'"></div>`

`<div *syncLoading="loadingObject;empty:emptyComponent"></div>` (assuming errorComponent defined in the .ts file)

`<div *syncLoading="loadingObject;empty:emptyTemplate"></div><ng-template #emptyTemplate>...</ng-template>`

## `asyncLoading`
Receives an `Observable` from [rxjs](https://www.learnrxjs.io/).
Will show the loading spinner until the observable emits any value and then show the host component. If the received object is an empty collection, will show the defined empty template. If the observable throws an error, it will show the defined error template.

Input paramameters:
* **\<observable\>**: the observable to subscribe to in order to shown the component or not.
* **empty** (optional): [custom template, component or string](https://github.com/guillemcordoba/ng-loading-utils/wiki/Directives#error-or-empty-custom-template-component-or-string-parameters) to be renderer in case the observable emits an empty collection.
* **error** (optional): [custom template, component or string](https://github.com/guillemcordoba/ng-loading-utils/wiki/Directives#error-or-empty-custom-template-component-or-string-parameters) to be renderer in case the observable throws an error.

Examples:
 
`<div *asyncLoading="object$;error:errorComponent"></div>` (assuming errorComponent defined in the .ts file)

`<div *asyncLoading="collection$;empty:'The search returned an empty collection'"></div>`

`<div *asyncLoading="collection$;empty:emptyTemplate;error:'ERROR'"></div><ng-template #emptyTemplate>...</ng-template>`


## `ngrxLoading`

## 'Error' or 'empty': custom template, component or string parameters
The parameters `error` or `empty` can receive:
* **Custom template**: reference to a defined `ng-template`
* **Custom component**: reference to an external component, referenced in the .ts file
* **`string`**: which will be used as the message for a default template

In case no parameter is specified, a default template will be shown in the 'error' and 'empty' cases.