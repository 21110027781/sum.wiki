```js
angular
  .module('gensApp')
  .config(function($stateProvider) {
    $stateProvider
      .state('product', {
        url: '/product',
        templateUrl: 'app/components/product/productView.html',
        controller: 'productCtrl'
      });
});
```


```js
angular.module('gensApp', [
  '720kb.datepicker'
]);
```


```js
angular.module('gensApp', [
  'productModule'
]);
```


```html
<!DOCTYPE HTML>
<html ng-app="gensApp" ng-controller="gensCtrl">
<head>
  //....
</head>
<body>
  //.....
  <script src="app/components/product/productController.js"></script>
</body>
</html>
```

```html
<h1 ng-bind="component"></h1>
<div>Hello, World!</div>
```


```js
var productApp = angular.module('productModule', []);
productApp.controller('productCtrl',['$scope', function ($scope) {
  $scope.component = 'Product Component';
}]);
```