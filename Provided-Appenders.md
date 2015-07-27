# Appenders
Appenders are the last object on the processing chain of the log messages. They are responsible for writing the messages to their destination (a file, the terminal, the network, ...).

Here is a list of the different appenders provided by Log4swift, with their properties, and the identifier that should be used when configuring the log system with a dictionary or a file.

## The console appender

This appender will write message to stdout or stderr.

### Configuration parameters

**Class** (to use in configuration dictionary) : ConsoleAppender

| Propery name | Configuration parameter name | description | Default value |
|---|---|---|---|---|
| ThresholdLevel | ThresholdLevel | The [[log level|Log Levels]] bellow which messages will be ignored. | Debug |
| Formatter | FormatterId | The formatter that will apply a format to the log message before sending it to its destination | No formatter |
| ErrorThresholdLevel | ErrorThresholdLevel | The [[log level|Log Levels]] bellow which messages will be sent to stdOut. Messages at this level or above will be sent to stderr. | Error |


### Aditionnal notes

Xcode will only display messages issued to stderr in its console. So when running your program in Xcode, you should set the errorThresholdLevel parameter to Debug, so that all messages are sent to stderr.  
When using this appender for a CLI program, it is a good practice to set this variable to Warning or Error.