## Base 
_**There are three basic types in Logger.**_

#### Default logger
This is the simplest of all kinds of data loggers.
By default it is use console to inform you about. 

**Example**


```javascript
const logger = LoggerFactory.createDefault('test');
logger.info('Hello World!'); 
// console writes 'Hello World!'
```


#### Request logger
Request logger relates to loggers for files. It intercepts any message and records into a file specially created for this purpose. Doesn't use the console transport.

_Be careful when dealing with this type, since it requires to pass the file name on initialization._

**Example**

```javascript
const logger = LoggerFactory.createRequests('test', __dirname);
logger.debug('Hello World!'); 
// file writes 'Hello World!'
```


#### Error logger
The most advanced of all standard data loggers. 
It is use a console and the file system to notify you of the status your information system.

_Be careful when dealing with this type, since it requires to pass the file name on initialization._

**Example**

```javascript
const logger = LoggerFactory.createError('test', __dirname);
logger.info('Hello World!');
// file and console writes 'Hello World!'
```

## Advanced
Imagine that the logger setup might be more accurate. Still dreaming about it? Should not ...

#### Custom logger
It allows you to do anything you want! Carefully, it using the [options](https://github.com/sasd97/logger-utils/wiki/Options)
