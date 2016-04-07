
This utility allows you to keep track of your executable code.
It is designed to improve search-handling errors process. 

**_Here are just some of the advantages:_**
* Several logging levels that meet all your needs
* Several kinds of loggers, created for your convenience
* Dynamic creation of directories
* Easy to use

### Simple example
```javascript
'use strict';

const LoggerFactory = require('logger-utils');

const logger = LoggerFactory.createError('test', { pathToLogsFolder: __dirname, logIntoFile: true, logIntoConsole: true });
logger.info('hello world!');
```

_Bring it, log beautiful._