[Demo](https://stackblitz.com/edit/ng-loading-utils-demo?file=src%2Fapp%2Fapp.component.html)

**ng-loading-utils** is an Angular library built on Angular 6 and [@angular/material](https://material.angular.io/) containing the following utils:

* [**Directives**](https://github.com/guillemcordoba/ng-loading-utils/wiki/Directives) that help show and hide components, loading spinners and error and empty templates.
* **GlobalLoadingService**: used to show and hide a fullscreen overlay for a loading spinner.

Example: 

```
// Show a fullscreen overlay
this.globalLoading.show();

// Hides the fullscreen overlay
this.globalLoading.hide();
```


* **LoadingComponent**: simple loading spinner component which fills all the available space.

Example:

```
<div style="width: 100%; height: 100%;">
  <loading-component></loading-component>
</div>
```