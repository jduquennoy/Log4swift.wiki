Welcome to the Log4swift wiki!

# General architecture
Log4swift's architecture that is similar in many points to log4j's one. It is base on a reduced set of objects :

See the dedicated pages for detailed explanation of how each object works :
* [[The logger|Logger]]
* [[The logger factory|LoggerFactory]]

## The logger
The logger is the object you will use to log messages.
It is associated with three parameters :
* a UTI-style identifier (for exemple _project.feature1.loggerName_)
* a Threshod level, below which 

## The logger factory
This object holds the configuration of the logging system.
As such, it is the main entry point when using log4swift, and most projects will only use one instance of it.
As a result, it is the only object that proposes a shared instance.

### How the logger factory builds 
The logger 


