# THIS PAGE IS UNDER CONSTRUCTION - PLEASE IGNORE IT'S CONTENT FOR THE TIME BEING

### Enable Foundation Logging



### Enable Logging Pattern


### Conversion Pattern


### Changing ConversionPattern


### Turn Off Archiving Support



### Configure Reload Period



### Configure Roll on Startup



### Configure Max File Rolling Size



### Configure Max File Rolling Count



### Keeping Files According to their Age



### Control Exception Handling



### How to Write to More than One File


### How to Indent Multi Line Messages


### How to Enable Asynchronous Logging



### How to enable the Java Util Logging support


Application State
-----------------

In order to meet the requirement of "enabling persistent data" which is
to print some logs at the beginning of each file - please use the
ApplicationState class. See java doc for info on the API.

log4j sample Configuration File
================================

## xml example
configSchema.xml sample.


## properties file example
``` {.ini}
logging.logger.uhe-infra.prefix.1=com.sun
logging.logger.uhe-infra.prefix.2=com.oracle
logging.logger.uhe-infra.prefix.3=audit.com
logging.logger.uhe-infra.level=info

logging.logger.root.level=error
logging.logger.root.prefix.1=root
logging.logger.root.destinations.1=logfile
logging.logger.root.destinations.2=console

logging.logger.logging-marker.prefix.1=com.cisco.oss.foundation.logging.structured
logging.logger.logging-marker.prefix.2=org.springframework
logging.logger.logging-marker.level=debug



logging.destination.logfile.type=ROLLING_RANDOM_ACCESS_FILE
logging.destination.logfile.fileName=./log/logging-log4j2.log
logging.destination.logfile.rollingPolicy.1.type=ON_STARTUP
logging.destination.logfile.rollingPolicy.2.type=SIZE
logging.destination.logfile.rollingPolicy.2.unit=100 MB
logging.destination.logfile.rollingPolicy.3.type=TIME
logging.destination.logfile.rollingPolicy.3.unit=1
logging.destination.logfile.archive=true

logging.destination.console.type=CONSOLE
logging.destination.console.logPattern=%d{yyyy/MM/dd HH:mm:ss.SSS}{UTC} %-5p: %X{flowCtxt} %sl{pretty}%n

configuration.dynamicConfigReload.enabled=true
configuration.dynamicConfigReload.refreshDelay=3000
```