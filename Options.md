Configuring logger used substance named _'Options'_.

Options are of two types: _user_ and _specific_.

### User Opitions

_**fileNamePrefix**_ - file prefix

_**fileNameExtension**_ - file extension

_**logIntoConsole**_ - should be true if you want to log into console

_**logIntoFile**_ - should be true if you want to log into files _(if this param is enabled, you must add pathToLogsFolder field)_
 
**_pathToLogsFolder_** - path to your logs location

#### Example
```javascript
{ 
	fileNamePrefix: 'log-',
	fileNameExtension: '.log',
	logIntoConsole: true,
	logIntoFile: true,
	pathToLogsFolder: __dirname
}
```

### Specific Options

_**env**_ - level of logging

_**logType**_ - type of logger

#### Example
```javascript
{ 
	env: 'test',
	logType: 'log'
}
```