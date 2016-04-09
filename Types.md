## Base 
_**There are three basic types in Logger.**_

#### Default logger
This is the simplest of all kinds of data loggers.
By default it uses console to report about all events occurring in the application. 

**Example**


```javascript
const logger = LoggerFactory.createDefault('test');
logger.info('Hello World!'); 
// console writes 'Hello World!'
```


#### Request logger
Request logger relates to loggers for files. It intercepts any messages and records into a file specially created for this purpose on the fly. Doesn't use the console transport.

_Be careful when dealing with this type, since it requires passing the file name on initialization._

**Example**

```javascript
const logger = LoggerFactory.createRequests('test', __dirname);
logger.debug('Hello World!'); 
// file writes 'Hello World!'
```


#### Error logger
The most advanced of all standard data loggers. 
It uses console and the file system to notify you of your information system status.

_Be careful when dealing with this type, since it requires to pass the file name on initialization._

**Example**

```javascript
const logger = LoggerFactory.createError('test', __dirname);
logger.info('Hello World!');
// file and console writes 'Hello World!'
```

## Advanced
**_Imagine that the logger setup might be more accurate. Still dreaming of it? Now you should not..._**

#### Custom logger
It allows you to do anything you want! Carefully, it uses [options](https://github.com/UndefinedLab/logger-utils/wiki/Options)

**Example**

```javascript
const options = {
	fileNamePrefix: 'custom-',
	fileNameExtension: '.myfile',
	logIntoConsole: true,
	logIntoFile: true,
	pathToLogsFolder: __dirname
};
const specific = {
	env: 'test',
	logType: 'log'
};
const customLogger = LoggerFactory.createCustom(options, specific);
customLogger.error('Hello world');
```