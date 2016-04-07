### Migrate from 0.X.X versions to 1.X.X

Please note that the following methods signatures have been changed in version 1.0.0 and higher

| 0.X.X | 1.X.X+ |
| ------------- | ------------- |
| createCustomLogger(options, specific) | createCustom(options, specific) |
| createDefaultLogger(env, options) | createDefault(env, options) |
| createRequestsLogger(env, dirName, options) | createRequests(env, dirName, options) |
| createErrorLogger(env, options) | createError(env, dirName, options) |