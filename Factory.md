We have some built-in public :factory: methods to use logger, or create you own.

#### createCustom(options, specific)

**options _(Required)_** - [user options](https://github.com/sasd97/logger-utils/wiki/Options#user-opitions)

**specific _(Required)_** - [specific options](https://github.com/sasd97/logger-utils/wiki/Options#specific-options)

#### createDefault(env[, options])

**env _(Required)_** - an [logger level](https://github.com/sasd97/logger-utils/wiki/Levels)

options - [user options](https://github.com/sasd97/logger-utils/wiki/Options#user-opitions)

#### createRequest(env, dirName[, options])

**env _(Required)_** - an [logger level](https://github.com/sasd97/logger-utils/wiki/Levels)

**dirName _(Required)_** - path to the directory, where log files is being store

options - [user options](https://github.com/sasd97/logger-utils/wiki/Options#user-opitions)

#### createError(env, dirName[, options])

**env _(Required)_** - an [logger level](https://github.com/sasd97/logger-utils/wiki/Levels)

**dirName _(Required)_** - path to the directory, where log files is being store

options - [user options](https://github.com/sasd97/logger-utils/wiki/Options#user-opitions)