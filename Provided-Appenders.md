# Appenders
Appenders are the last object on the processing chain of the log messages. They are responsible for writing the messages to their destination (a file, the terminal, the network, ...).

Here is a list of the different appenders provided by Log4swift, with their properties (in the Property name column), and the identifier that should be used when configuring the log system with a dictionary or a file (in the Configuration dictionary parameter column).

All appenders have the following properties in common :

| Propery name | Configuration dictionary parameter | description | Default value |
|---|---|---|---|---|
| thresholdLevel | ThresholdLevel | The [[log level|Log Levels]] bellow which messages will be ignored. | Debug |
| formatter | FormatterId | The formatter that will apply a format to the log message before sending it to its destination | No formatter |

## The StdOut appender

This appender will write messages to stdout or stderr.

### Configuration parameters

**Class** (to use in configuration dictionary) : StdoutAppender

| Propery name | Configuration parameter name | description | Default value |
|---|---|---|---|---|
| errorThresholdLevel | ErrorThresholdLevel | The [[log level|Log Levels]] bellow which messages will be sent to stdOut. Messages at this level or above will be sent to stderr. | Error |


### Additionnal notes

* Xcode will only display messages issued to stderr in its console. So when running your program in Xcode, you should set the errorThresholdLevel parameter to Debug, so that all messages are sent to stderr.
* When using this appender for a CLI program, it is a good practice to set ErrorThresholdLevel to Error : that will allow users to split information messages an error messages, and some CLI client rely on the content of stdErr after execution to know if an error occured.

## The file appender

This appender will write messages to a file.

### Configuration parameters

**Class** (to use in configuration dictionary) : FileAppender

| Propery name | Configuration parameter name | description | Default value |
|---|---|---|---|---|
| filePath | FilePath | The path to the file in which log messages will be sent. Tilde in the path will expand to the home directory of the current user. | **Mandatory**, no default value. |

### Additional notes
* The File appender is ready for log rotation : if the file is deleted or moved, a new file will be created automatically.

## The NSLogger appender

This appender will send the log messages over the network, to an NSLogger viewer. See [[https://github.com/fpillet/NSLogger]] for more information on NSLogger.

### Configuration parameters

**Class** (to use in configuration dictionary) : NSLoggerAppender

| Propery name | Configuration parameter name | description | Default value |
|---|---|---|---|
| bonjourServiceName (init time only) | BonjourServiceName | The name of the bonjour service to which log messages should be sent. | **Mandatory** when using a bonjour configuration, no default value. |
| remoteHost (init time only) | RemoteHost | The IP address to which log messages will be sent. | 127.0.0.1 |
| remotePort (init time only) | RemotePort | The TCP port to which log messages will be sent. | 50000 |
| useLocalCache (init time only) | UseLocalCache | If set to YES, the log messages will be stored in memory if the viewer cannot be reached, to be sent once connected. | true |
| useSSL (init time only) | UseSSL | If set to YES, the connection to the viewer will be secured using SSL. | true |

## The ASL appender

ASL stands for Apple System Log. This logger will send the messages to that service. By default the logs will be visible in the Console.app application, and stored in /var/log/system.log
This appender is a good choice for release versions of most softwares.

### Configuration parameters

**Class** (to use in configuration dictionary) : ASLAppender

The ASL appender has no additional properties.