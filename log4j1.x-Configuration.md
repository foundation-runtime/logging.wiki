### Enable Foundation Logging

In order to enable Foundation Logging you need to add this row in your
config file:

``` {.ini}
log4j.loggerFactory=com.cisco.oss.foundation.logging.FoundationLogFactory
```

### Enable Logging Pattern

In order to use the Foundation Logging logging pattern as detailed in
the requirements, you need to use the "LogFileAppender" appender for
logfile. This appender is tailored specific to meet the different
requirements of foundation logging (utc log, common pattern, archiving
to name a few) with nearly zero configuration needed.

There are some parameters that have default values passed to these
appenders but they can all be overridden in the config file.

Mandatory parameter in the config file is:

file - file name including path of the base file.

Sample of minimum appender definition:

``` {.ini}
log4j.appender.logfile=com.cisco.oss.foundation.logging.appender.LogFileAppender
log4j.appender.logfile.file=./log/stat_rolling.log
```

Optional parameters in the config file are:

-   DatePattern - the date pattern that will appear in the log file name
    after rolling the file.
-   MaxFileSize - the size of the file that when reached will cause file
    rolling.
-   MaxRollFileCount - the maximum number of rolling files to be create.
    It is highly recommended to use default values here as wrong values
    may cause data loss.

Override this property only if you want to omit part of the Foundation
Logging default parts. Note that is not recommended. For an explanation
about the pattern different parts please see the requirements document.

Sample of full appender definition:

``` {.ini}
log4j.appender.logfile=com.cisco.oss.foundation.logging.appender.LogFileAppender
log4j.appender.logfile.file=./log/stat_rolling.log
log4j.appender.logfile.DatePattern=.yyyy-MM-dd
log4j.appender.logfile.MaxFileSize=100MB
log4j.appender.logfile.MaxRollFileCount=100
```

### Conversion Pattern

The LogFileAppender automatically sets the ConversionPattern:

In LogFileAppender the pattern is:

``` {.ini}
%d{yyyy/MM/dd HH:mm:ss.SSS}{UTC} [%c{1}] [%t]: %audit %p: %X{flowCtxt} %sl %errorcode %throwable{full} %n.
```

### Changing ConversionPattern

Example of changing LogFile ConversionPattern:

``` {.ini}
log4j.appender.logfile=com.cisco.oss.foundation.logging.appender.FoundationFileRollingAppender
log4j.appender.logfile.file=./log/stat_rolling.log
log4j.appender.logfile.layout=com.cisco.oss.foundation.logging.FoundationLoggingPatternLayout
log4j.appender.logfile.layout.ConversionPattern=%d{yyyy/MM/dd HH:mm:ss.SSS}{UTC} [%c{1}] [%t]: %p: %X{flowCtxt} %m%n
```

### Turn Off Archiving Support

By default the Foundation Loggger supports archiving of files after they
are rolled. The default is to archive where a zip file is created in
Windows OS and a gzip file is created in Linux or HP-UX. You can
override this by adding the following property to the log4j.properties
file:

``` {.ini}
FoundationLogger.archiveFiles=false
```

### Configure Reload Period

By default the Foundation Loggger will reload the properties if a change
to configuration file was done - every 10 seconds. You can override this
by adding the following property to the log4j.properties file:

``` {.ini}
FoundationLogger.fileReloadDelay=60000 // value is in milliseconds
```

### Configure Roll on Startup

By default each time you start your program a rolling will occur and the
existing file will be rolled over and a new empty file will be created.
In order to disable this feature you can into your log4j.properties the
following:

``` {.ini}
FoundationLogger.rollOnStartup=false
```

### Configure Max File Rolling Size

By default Foundation logging sets rolling to be a maximum of 100mb. You
can override this on any specific file appender instance like this:

``` {.ini}
log4j.appender.logfile.MaxFileSize=100MB
```

### Configure Max File Rolling Count

By default Foundation logging sets number of rolling files to 100 files.
this is to reduce the possibility of loosing logs dues to rolling. You
can override this on any specific file appender instance like this:

``` {.ini}
log4j.appender.logfile.MaxRollFileCount=100
```

### Keeping Files According to their Age

There is an option to keep files according to their age instead of
keeping a given number of files.

To apply this:

``` {.ini}
log4j.appender.logfile.LogFileScavenger=com.cisco.oss.foundation.logging.appender.HistoryLogFileScavenger
#The number of days it keeps files can also be configured. By default maxFileAge=7.
log4j.appender.logfile.MaxFileAge=10
```

### Control Exception Handling

Use the new pattern layout (instead if the EnhancedPatternLayout):

``` {.ini}
com.cisco.oss.foundation.logging.FoundationLoggingPatternLayout
```

To enable new pattern features:

-   %throwable{none} - remove any exception logging when using the log4j
    API that received Throwable in it's method signature.
-   %throwable{short} - Display only short abbreviation of the exception
    stack trace. I.e. "Cause by: <exception class name>
    <exception message>" - repeasred for exception in the trace.
-   %throwable{full} - Display full exception stack trace.
-   %errorcode - Display the error code in case throwable is of type:
    Application Exception. See Application Exception
    ({color:red}TODO:Add link{color})

### How to Write to More than One File

If you want to write to more than one file, you need to add another
appender and point to that new appender from one or more loggers:

``` {.ini}
log4j.rootCategory=error, logfile
log4j.logger.otherLogger=info, logfile2
log4j.loggerFactory=com.cisco.oss.foundation.logging.FoundationLogFactory

# "logfile" is just a suggested name, you can rename as needed.
# of course you can add as many as file appenders you may need

log4j.appender.logfile=com.cisco.oss.foundation.logging.appender.LogFileAppender
# the file is a sample and of course could be any name you want.
log4j.appender.logfile.file=./log/stat_rolling.log

# "logfile2" is just a suggested name, you can rename as needed.
# This is an example of adding a new appender

#log4j.appender.logfile2=com.cisco.oss.foundation.logging.appender.LogFileAppender
# the file is a sample and of course could be any name you want.
#log4j.appender.logfile2.file=./log/stat_rolling2.log
```

### How to Indent Multi Line Messages

If you have in your messages more than one line (e.g. you use 'n'), you
can format them so they all start aligned and start on the same
position.

To enable this, we now support using "%sl[pretty](pretty "wikilink")" in
the conversion pattern instead of "%sl" (in the past we used %pm for
pretty messagem, and %m for regular message - which still works but does
not support StrecturedLogging).

Example of use:

``` {.ini}
log4j.appender.logfile.layout.ConversionPattern=%d[yyyy/MM/dd HH:mm:ss.SSS][UTC] %p: %sl[pretty] %n
```

### How to Enable Asynchronous Logging

It is quite common that logging every request can have a performance
burden - for high load components this can be a problem. When using
Asynchronous logging, the logging thread does not do the brunt of the
logging work itself, instead it is delegated to a different thread to
complete, without blocking the main application sequence.

To enable Asynchronous logging you need to add a new parameter in the
log4j.properties file that will point to the appenders you wish to wrap
with Asynchronous calls. The way it works is that you define appenders
as you are used to and you can wrap any one of them Asynchronously.

Usage example (The square braces are a must and are NOT place holders):

``` {.ini}
FoundationLogger.asyncAppenderReferences=[rollingfile]
```

### How to enable the Java Util Logging support
Since the slf4j jul bridge is highly costly we support a simplified approach to bridge java util logging and log4j. You can optionally add the following to your log4j config file:

``` {.ini}
#First off enable the support by setting this flag. By default it is shut down.
FoundationLogger.julSupportEnabled=true
 
#Second thing to do is point java util logging to an '''existing''' log4j appender. Only File or Console appenders are supported.
FoundationLogger.julAppenderRef=logfile
 
#Set the java util logger level. Note: you need to use java util levels and not log4j levels
jul.logger.org.glassfish=FINEST
 
#In some cases, the java util logger may have been initialized with the wrong parent.
#If you see the above level setting does not work, try setting the level using standard java util logging standards:
org.glassfish.level=FINEST
```
Application State
-----------------

In order to meet the requirement of "enabling persistent data" which is
to print some logs at the beginning of each file - please use the
ApplicationState class. See java doc for info on the API.

log4j Default Configuration File
================================

Following is the Foundation headend default log4j.properties
configuration file. As a rule this sample should be used as is (except
for changes to log file names as appropriate).

    ###################################################################################
    #NEVER ERASE OR EDIT THE FOLLOWING LINE.

    log4j.loggerFactory=com.cisco.oss.foundation.logging.FoundationLogFactory


    ###################################################################################
    #Root logger definition:
    #Defines the default logging level, and should be set to "error" (not "info")
    #and overridden for Cisco application specific logs as below.
    #Root logger should be assigned one appender only: "logfile" (and not "console")

    log4j.rootLogger=error, logfile


    ###################################################################################
    #NDS - functionality - specific logger section:
    #By default NDS functionality specific logging should occur from the "info" level.
    #For more detailed logging 'log4j.logger.com.nds' can be assigned "debug" or "trace"

    log4j.logger.com.nds=info

    ###################################################################################
    #Handle noisy third party software modules:
    #Although root logger has a level of "error" by default, the following lines
    #guarantee that even if this level is changed, a few very noisy internal libraries
    #will remain quiet.

    #communication utils
    log4j.logger.com.nds.ch.utils.tsocket=error

    #spring logs
    log4j.logger.org.springframework=error

    #connection pool component
    log4j.logger.com.mchange=error

    ###################################################################################
    #'logfile' appender settings:
    #The logfile appender is of type 'LogFileAppender' which is automatically d
    #with the UHE standard layout for log files.
    #'log4j.appender.logfile.file' defines the log file path, which should
    # be:/var/log/cisco/<appname>/<appname>.log (make sure that "appname" is instantiated
    # as appropriate).

    log4j.appender.logfile=com.cisco.oss.foundation.logging.appender.LogFileAppender
    log4j.appender.logfile.file=/var/log/cisco/<appname>/<appname>.log

    ###################################################################################
    # Additional logging settings:
    # By default should be commented out, and appear as place holders.
    # default set to true - archiving enabled
    #FoundationLogger.archiveFiles=false

    #default set to true - log is rolled after restart of process.
    #(Use ‘tail –F’ and not ‘tail –f’ to get tail to show the new file after rollover.)
    #FoundationLogger.rollOnStartup=false
