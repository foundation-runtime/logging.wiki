
## Enable Foundation Logging
As opposed to the log4j 1.x equivalent, there is no need to enable the log4j2 implementation in configuration. The fact that this jar/dependency is in the classpath is sufficient. Just make sure no other slf4j bindings exist in your classpath and voilà it uses the below mentioned configuration scheme.

## How the configuration works
logging-log4j2 is heavily dependent on the semantics illustrated by the configuration support within foundation runtime. 

This means that:

1. We rely on an existing implementation for commons-logging.

2. We recommend using the configuration-lib that comes with logging-log4j2 for this.

3. Configuration support is based on 2 options: xml based _and/or_ config.properties. We recommend users use the xml configuration for the basic configuration and operators can override and add more configuration in the external properties file. Examples Below.

4. The parsing code is fixed on the parameters names. besides from the logger group name / alias and the destination name all the names mentioned below are fixed and should not be changed.

### Minimum Required configuration
Configuration is separated into 2 main sections: loggers and destinations.

####Loggers

All logger info (besides logger packages) are inherited from root or a top level package (like log4j 1.x). [Read here to learn more](http://logging.apache.org/log4j/2.0/manual/architecture.html#Logger_Hierarchy) - LoggerConfig maps to a logger package within a group/alias in our terminology.


For Loggers config section, the minimum basic required parameters is the 'packages' list ( you must specify at least 1). 

Level, destinations etc. are inherited as per the above.

Exception to the above is the root logger definition. You have to at least specify a level for and destination for root.

The below examples illustrate how you can set optionally destination for some logger groups or a different level for others.

**_Note: We support grouping of different java packages under the same logger (see alias in the example) so we can set the level and/or destinations once. This makes the configuration more readable and robust._**

####Destinations
Currently we support 2 destinations: Console and File (random access file only).

For each destination you must at least specify the destination type. Patterns are optional.

For File destination you must least specify the log file path. It is recommended to state the rolling file policy. The below example illustrated the defaults to be used if no rolling policy is defined.

logging Configuration examples
================================

## xml example - configSchema.xml
``` {.xml}
<Parameter name="logging" type="STRUCTURE" base="logger.base" description="logger structure definition"
                   advanced="true" requiresRestart="false">
            <DefaultValue>
                <StructureValue>
                    <StructureMemberValue name="loggerName1">
                        <StructureValue index="alias1">
                            <StructureMemberValue name="prefix" index="1" value="com.cisco"/>
                            <StructureMemberValue name="prefix" index="2" value="audit.com"/>
                            <StructureMemberValue name="prefix" index="3" value="org.springframework"/>
                            <StructureMemberValue name="level" value="info"/>
                        </StructureValue>
                        <StructureValue index="rootLoggerName">
                            <StructureMemberValue name="prefix" index="1" value="root"/>
                            <StructureMemberValue name="level" value="error"/>
                            <StructureMemberValue name="destinations" index="1" value="logfile"/>
                            <StructureMemberValue name="destinations" index="2" value="console"/>
                        </StructureValue>
                        <StructureValue index="logging-marker">
                            <StructureMemberValue name="prefix" index="1"
                                                  value="com.cisco.oss.foundation.logging.structured"/>
                            <StructureMemberValue name="level" value="debug"/>
                        </StructureValue>
                    </StructureMemberValue>
                    <StructureMemberValue name="destination">
                        <StructureValue index="logfile">
                            <StructureMemberValue name="type" value="ROLLING_RANDOM_ACCESS_FILE"/>
                            <StructureMemberValue name="fileName" value="./log/logging-log4j2.log"/>
                            <StructureMemberValue name="archive" value="true"/>
                            <StructureMemberValue name="rollingPolicy">
                                <StructureValue index="1">
                                    <StructureMemberValue name="type" value="ON_STARTUP"/>
                                </StructureValue>
                                <StructureValue index="2">
                                    <StructureMemberValue name="type" value="SIZE"/>
                                    <StructureMemberValue name="unit" value="100 MB"/>
                                </StructureValue>
                                <StructureValue index="3">
                                    <StructureMemberValue name="type" value="TIME"/>
                                    <StructureMemberValue name="unit" value="1"/>
                                </StructureValue>
                            </StructureMemberValue>
                        </StructureValue>
                        <StructureValue index="console">
                            <StructureMemberValue name="type" value="CONSOLE"/>
                            <StructureMemberValue name="logPattern"
                                                  value="%d{yyyy/MM/dd HH:mm:ss.SSS}{UTC} %-5p: %X{flowCtxt} %sl{pretty}%n"/>
                        </StructureValue>
                    </StructureMemberValue>
                </StructureValue>
            </DefaultValue>
        </Parameter>
```

## properties file example
**Note:**It is recommended to be used side by side with the above mentioned xml configuration.

``` {.ini}
logging.logger.alias1.prefix.1=com.sun
logging.logger.alias1.prefix.2=com.oracle
logging.logger.alias1.prefix.3=audit.com
logging.logger.alias1.level=info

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

## Conversion Pattern
The default one set by the library itself is:
``` {.ini}
%d{yyyy/MM/dd HH:mm:ss.SSS}{UTC} [%c{1}] [%t]:  %audit %p: %X{flowCtxt} %sl %errorcode %throwable{full} %n
```

## Changing ConversionPattern
You can set any log4j 2 compatible pattern on any destination. For example:
``` {.ini}
logging.destination.console.logPattern=%d{yyyy/MM/dd HH:mm:ss.SSS}{UTC} %-5p: %X{flowCtxt} %sl{pretty}%n
```

## Turn Off Archiving Support
By default logs are archived as tar.gz files. You can turn this off using teh destination section. Example:
```  {.ini}
logging.destination.logfile.archive=true
```

## Configure Reload Period
The logging-log4j inherits the reload mechanism from configuration-lib. You control this period the same as you would for any other application configuration. [Read here for more info.](https://github.com/foundation-runtime/configuration/wiki#configuration)

## Configure Roll on Startup
As per the above you see there is a ON_STARTUP policy which you can enable. Enabled by default.

## Configure Max File Rolling Size
If the rolling policy SIZE is enables you can change the 100 MB default like this:
``` {.ini}
logging.destination.logfile.rollingPolicy.2.type=SIZE
logging.destination.logfile.rollingPolicy.2.unit=100 MB
```

## Configure Max File Rolling Count
Currently the max file number before files are deleted is 100 files and it can't be changed.


## How to Enable Asynchronous Logging
logging-log4j2 uses the AsyncLogger by default. [Read here for more info](http://logging.apache.org/log4j/2.0/manual/async.html)


Application State
-----------------

In order to meet the requirement of "enabling persistent data" which is
to print some logs at the beginning of each rolling file - please use the
ApplicationState class. See java doc for info on the API.

***
