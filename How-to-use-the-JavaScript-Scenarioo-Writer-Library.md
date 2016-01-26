
The Scenarioo Writer Library for Javascript helps you to produce scenarioo documentation out of your WebDriverJS e2e tests. Implemented as a Jasmine Reporter it integrates nicely into your existing GUI testing process.

### How to use scenarioo-js in your e2e tests

1. Add scenarioo-js and jasmine-reporters as dev dependency to your package.json

*NOTE*  this is for jasmine 1.x (on the current master branch of scenarioo-js). The next release will support jasmine2. See below.

```
npm install --save-dev scenarioo-js jasmine-reporters
``` 
 
2. Run npm install

3. Configure scenarioo-js

 Enable recording by adding the scenarioo jasmine reporter in your protractor config file

 ```javascript
 var scenarioo = require('scenarioo-js');

 exports.config = {
 .
 .
 .
 ```
 and 
 ```javascript
    onPrepare: function () {
        require('jasmine-reporters');
        var scenarioo = require('scenarioo-js');
        // pass in the target output directory
        jasmine.getEnv().addReporter(new scenarioo.reporter('./scenariodocu'));
    },
 ```

  It is crucial that `require('jasmine-reporters');` is executed before `var scenarioo = require('scenarioo-js');`.

4. In your protractor/jasmine specs

 ```javascript
 var scenarioo = require('scenarioo-js');

 scenarioo.describeUseCase('MySuperUseCase', function () {

    scenarioo.describeScenario('User can do awesome stuff with my webapp', function () {

        browser.get('some/path/in/my/webapp');
        scenarioo.docuWriter.saveStep('webform in my webapp shown');

        // doing some clicks, enter some date

        scenarioo.docuWriter.saveStep('form filled in');

        // submit form

        scenarioo.docuWriter.saveStep('confirmation page in my webapp shown');
    });
 });
 ```

#### With jasmine2 (upcoming scenarioo-js release)

```
npm install --save-dev scenarioo-js jasmine-reporters@2.0.0
``` 
 
2. Run npm install

3. Configure scenarioo-js

 Enable recording by adding the scenarioo jasmine reporter in your protractor config file

 ```javascript
 var scenarioo = require('scenarioo-js');

 exports.config = {
 .
 .
 .
 ```
 and 
 ```javascript
    onPrepare: function () {
        require('jasmine-reporters');
        var scenarioo = require('scenarioo-js');
        // pass in the target output directory
        jasmine.getEnv().addReporter(scenarioo.reporter('./scenariodocu'));
    },
 ```

  It is crucial that `require('jasmine-reporters');` is executed before `var scenarioo = require('scenarioo-js');`.

4. In your protractor/jasmine specs

 ```javascript
 var scenarioo = require('scenarioo-js');

 scenarioo.describeUseCase('MySuperUseCase', function () {

    scenarioo.describeScenario('User can do awesome stuff with my webapp', function () {

        browser.get('some/path/in/my/webapp');
        scenarioo.saveStep('webform in my webapp shown');

        // doing some clicks, enter some date

        scenarioo.saveStep('form filled in');

        // submit form

        scenarioo.saveStep('confirmation page in my webapp shown');
    });
 });
 ```


### Development Guide

1. Checkout the scenarioo-js code
 ```
 git clone https://github.com/scenarioo/scenarioo-js.git
 ```

2. run npm install
 ```
 cd /path/to/scenarioo-js
 npm install
 ```

3. Run the tests
 ```
 gulp
 ```

 