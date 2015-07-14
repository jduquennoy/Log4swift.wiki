# The logger
A logger is an object you will use to log messages.
It is associated with three parameters :
* a UTI-style identifier (for exemple _project.feature1.loggerName_)
* a [[Threshold level|Log Levels]], below which messages will be ignored
* a list of [[appenders|Appenders]], to which messages will be sent

## Real logger vs generated loggers
When you register a logger to the factory, either using a configuration dictionary or a runtime-defined, you can get this logger by requesting it by its UTI identifier. You will then get a "real" logger, that will live its life on its own.

If you request a logger to the factory with a UTI that does not exist, the factory will generate a logger based on the closest one (see the [[logger factory|LoggerFactory]] page for more details on how the closest logger is found).
**This closest logger will be the parent logger of the generated logger.**

The generated logger will use the same parameter as its parent, the only difference being its UTI.

If you change a setting of the parent logger, this change will also apply to the generated logger. For exemple, if you change the threshold level of the parent, or if you add a new appender to the parent, the generated logger will also use the new values.

if you change a setting of the generated logger, the relationship with the parent is broken. Changes to the settings of the former parent logger will no longer affect generated logger.
