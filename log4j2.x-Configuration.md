# THIS PAGE IS UNDER CONSTRUCTION - PLEASE IGNORE IT'S CONTENT FOR THE TIME BEING

### Enable Foundation Logging
As opposed to the log4j 1.x equivalent, there is no need to enable the log4j2 implementation in configuration. The fact that this jar/dependency is in the classpath is sufficient. Just make sure no other slf4j bindings exist in your classpath and voilà it uses the below mentioned configuration scheme.

### How the configuration works
logging-log4j2 is heavily dependent on the semantics illustrated by the configuration support within foundation runtime. This means that:
1. We rely on an existing implementation for commons-logging.
2. We recommend using the configuration-lib that comes with logging-log4j2 for this.
3. Configuration support is based on 2 options: xml based _and/or_ config.properties. We recommend users use the xml configuration for the basic configuration and operators can override and add more configuration in the external properties file. Exmaples Below.
4. The parsing code is fixed on the parameters names. besides from the logger group name / alias and the destination name all the names mentioned below are fixed and should not be changed.

loggin Configuration examples
================================

## xml example - configSchema.xml


## properties file example
**Note:**This is recommended to be used side by side with the above mentioned xml configuration.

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

logging Configuration explained
================================

## Enable Logging Pattern


## Conversion Pattern


## Changing ConversionPattern


## Turn Off Archiving Support


## Configure Reload Period


## Configure Roll on Startup


## Configure Max File Rolling Size


## Configure Max File Rolling Count


## Keeping Files According to their Age


## Control Exception Handling


## How to Write to More than One File


## How to Indent Multi Line Messages


## How to Enable Asynchronous Logging



### How to enable the Java Util Logging support

Application State
-----------------

In order to meet the requirement of "enabling persistent data" which is
to print some logs at the beginning of each file - please use the
ApplicationState class. See java doc for info on the API.
