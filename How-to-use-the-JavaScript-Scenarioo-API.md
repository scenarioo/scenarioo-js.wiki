**scenarioo-js ist still beta. Work is in progress.**

The scenarioo JavaScript API helps you to produce user scenario documentation out of your protractor e2e tests. Implemented as a Jasmine Reporter it integrates nicely into your existing GUI testing process.

### How to use scenarioo-js in your protractor e2e tests

1. Add scenarioo-js as dev dependency to your package.json

```
npm install --save-dev scenarioo-js jasmine-reporters
``` 

 ```javascript
 {
    "name": "mySuperWebapp",
    "version": "0.0.0",
    "dependencies": {},
    "devDependencies": {
        "grunt": "~0.4.1",
        "protractor": "~0.14.0",
 .
 .
 .
        "scenarioo-js": "~0.1.6"
        "jasmine-reporters": "^1.0.1"
    },
    "engines": {
        "node": ">=0.8.0"
    }
 }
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
 grunt nodeunit
 ```

 