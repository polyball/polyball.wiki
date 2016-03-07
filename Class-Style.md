# Info
The following set of rules should govern the creation of class files in polyball. 

**Rules:**
* The file name should be the same as the class name (like Java)
* 1 Class per file (like Java)
* All classes have a constructor
* Constructors are commented with the following JSDOC
```javascript
    /**
     * Serves files from a directory.
     *
     * @param {{staticDir: string}} spec
     * @constructor
     */
```
* functions are defined with the following format
```javascript
ClassName.prototype.functionName = function () {
    // Function Body
};
```
* All classes must be a valid NodeJS module. That is, the last line in the file should be
```javascript
module.exports = ClassName;
```

# Example 
This is an early example of [FileServer](polyball/polyball/server/FileServer.js)
```javascript
'use strict';

/**
 * Created by kdban on 3/6/2016.
 */

var log4js = require('log4js');
var express = require('express');
var http = require('http');

var loggers = require('polyball/shared/loggers');

/**
 * Serves files from a directory.
 *
 * @param {{staticDir: string}} spec
 * @constructor
 */
function FileServer(spec) {
    var app = express();
    app.use(log4js.connectLogger(loggers.mainLogger));

    app.use(express.static(spec.staticDir));

    this.app = app;
}

/**
 * @return {node.http.Server} A new http server that will serve FileServer's static files.
 */
FileServer.prototype.getHttpServer = function () {
    return http.createServer(this.app);
};

module.exports = FileServer;
```