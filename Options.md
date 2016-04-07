To configure the logger used substance, named _'Options'_.

Options are of two types: _user_ and _specific_.

### User Opitions

_**fileNamePrefix**_ - file prefix

_**fileNameExtension**_ - extension of files what you stored

_**logIntoConsole**_ - this property asked you if you want to use console

_**logIntoFile**_ - this property asked you if you want to use files _(if this param is enabled, you must add pathToLogsFolder field)_
 
**_pathToLogsFolder_** - path to your logslocation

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