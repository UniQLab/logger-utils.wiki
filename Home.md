
This utility allows you to keep track of your executable code.
It is designed to improve errors search-handling process. 

**_Here are just some of the advantages:_**
* Several logging levels that meet all your needs
* Several kinds of loggers, created for your convenience
* Dynamic creation of directories
* Easy to use

### To start
```javascript
'use strict';

const LoggerFactory = require('logger-utils');
const logger = LoggerFactory.createDefault('test');

logger.info('Hello World!');
```

_Bring it, log beautiful._