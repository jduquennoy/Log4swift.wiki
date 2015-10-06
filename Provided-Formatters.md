# Formatters
Formatters are in charge of transforming the message to make it fit a pre-defined format.

There is currently only one formatter available : the pattern formatter.

## The pattern formatter

This formatter will add textual elements around the message, following a pattern provided at creation time.

The descriptive format is composed of text, markers, and marker options.

* **A marker** is a single character that forwards a '%'. This marker is case sensitive. For example : %d, %m, %n ...
* **A marker option** appears just after a marker, in the form of text between brackets : {options}
* Everything that is neither a marker nor a marker option is considered as text, that will be copied in the formatted message

### Available markers
| Letter | Options | Description |
|---|---|---|
| l | - | The [[level|Log Levels]] of the message. |
| n | - | The name (the identifier) of the logger to which the message has been sent |
| d | A date format using [[the strftime format|http://man7.org/linux/man-pages/man3/strftime.3.html]]. | The date at which the message was sent |
| L | - | the number of the line where the log was issued. Require use of specific log methods with file and line parameters when calling from Objective-C code. |
| F | - | the name of the file where the log was issued. Require use of specific log methods with file and line parameters when calling from Objective-C code. |
| m | - | The log message itself |
| % | - | The '%' character |

### Configuration parameters

**Class** (to use in configuration dictionary) : PatternFormatter

| Propery name | Configuration dictionary parameter | description | Default value |
|---|---|---|---|---|
| no property, provided at init time | Pattern | The pattern to use to format a message | No default value, this parameter is mandatory. |

### Example patterns

| Pattern | Result |
|---|---|
| %d{%F %H:%M:%S} - %l # %m | 2015-07-31 23:55:15 - Debug # The log message |
| %F:%L:1: %l: %m | /path/to/sourceFile.swift:85:1: error: The error message |
