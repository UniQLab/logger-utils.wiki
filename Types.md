_**There are three basic types in Logger.**_

## Base 

#### Default logger
This is the simplest from all kinds of data loggers.
By default it is use console to inform you about. 

**Example**


```javascript
const logger = LoggerFactory.createDefault('test');
logger.info('Hello World!'); 
// console write 'Hello World!'
```


#### Request logger
Logger relates to loggers for files. It intercepts any message and records in a specially created for this file. Do not use the console.

_Be careful when dealing with this type, since it requires to pass the file name on initialization._

**Example**

```javascript
const logger = LoggerFactory.createRequests('test', __dirname);
logger.debug('Hello World!'); 
// file write 'Hello World!'
```


#### Error logger
This is the simplest from all kinds of data loggers.
By default it is use console to inform you about. 

**Example**

```javascript
const logger = LoggerFactory.createError('test');
logger.info('hello world!');
```

## Advanced