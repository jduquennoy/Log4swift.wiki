Log4swift defines 5 log levels :

* Fatal
* Error
* Warning
* Info
* Debug

Fatal is the highest log level, Debug is the lowest log level.

When a threshold level is defined, all logs below the threshold are ignored. For exemple, if you define a threshold level of Warning, Fatal Error and Warning messages will be processed, while Info and Debug messages will be ignored.

In configuration files, log levels are defined by their textual values, ignoring case.