> Note: These rules might not be strictly followed but following best practices in your contributions will maximize the opportunity for your code to get approved and merged. The reviewer might send back a pull request if they feel that unfollowed rules need to be followed, in some cases they might let some less critical issues pass.

Code contributions will be reviewed by one of Manshar’s committers. We welcome any suggestions for changes or additions to the style guidelines on our [mailing list](https://groups.google.com/d/forum/manshar-core).
## Across Manshar Codebase
Make sure to set up your editors to help you with the following:
* Use soft-tabs with a two space indent
* Never leave trailing whitespace
* End each file with a blank newline

## HTML
Always use double-quotes.
```
# Yes.
<div class=”card”>
  <div ng-class=”{‘no-cover’: !article.cover}”></div>
</div>

# No.
<div class=’card’>
  <div ng-class=’{“no-cover”: !article.cover}’></div>
</div>
```
## Javascript
* Read [AngularJS best practices](https://github.com/angular/angular.js/wiki/Best-Practices)
* Add new packages needed for development using npm install
`$ npm install grunt-contrib-jshint --save-dev`
* Add new libraries needed for the app using bower install (e.g. bower install angular-route)
`$ bower install angular-route --save`
* Use Directives whenever you need access to or manipulate DOM
```
# Yes.
angular.module('webClientApp')
  .directive('highlightCode', [function () {
    return {
      link: function (scope, element, attrs) {
        element.css(‘background-color’, ‘red’);
      }
  }]);

# No.
angular.module('webClientApp')
  .controller('MyCtrl', function () {
     var element = document.getElementById(‘my-element’);
     angular.element(element).css(‘background-color’, ‘red’);
  });
```
* Services own Data (Remote or otherwise). Use the data model name as a service name. e.g. The service that has the articles data is Article
* Use list-function syntax to inject dependencies into functions
```
# Yes.
angular.module('webClientApp')
  .directive('highlightCode', ['$timeout', function ($timeout) {
     // Code.
  }]);

# No. Code might work in development but WILL BREAK in production due to minification of the code and parameters renaming.
angular.module('webClientApp')
  .directive('highlightCode', function ($timeout) {
     // Code.
  });
```
* Always use single-quotes
* Always use [Strict Mode](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Strict_mode)
* Match the naming convention we’re already using in Manshar (e.g. file names...etc). Thought this might change as we progress look for what’s already there when in doubt what to call a function or a file
* Always run grunt jshint:all before send a pull request to make sure your code doesn’t have any lint errors
* Write unit tests for your code
* Run grunt test to make sure test passes

## Stylesheets
* Read [Github Stylesheet Style Guide](https://github.com/styleguide/css)
* Use main.scss file to include mobile-first styles and shared styles
* Use enhanced.scss for desktop-only styles
* Use media queries in enhanced.scss for different screen sizes targeting
  * For more details on mobile-first targeting read [Mobile First Responsive Design](http://www.html5rocks.com/en/mobile/responsivedesign/)
```
# In main.scss
.card {
  box-shadow: 0 1px 5px -2px #000;
  display: block;
}

# In enhanced.scss
.card {
  display: inline-block;
  width: 48%;
  margin-left: 1%;
}

@media (min-width: 1280px) {
  .card {
    width: 30%;
    margin: 2%;
  }
}
```
* Always run grunt jshint:all before send a pull request to make sure your code doesn’t have any lint errors

## Ruby
Moving forward we’ll be using [Github Ruby Style guide](https://github.com/styleguide/ruby) as a reference.
