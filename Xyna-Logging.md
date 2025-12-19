Xyna factory uses the log4j logging library. Configuration is stored in an xml file log4j2.xml located in the server directory. Which configuration file is used, is set in `/etc/opt/xyna/environment/black_edition_001.properties` 
```bash
xyna.syslog.file=/var/log/xyna/xyna_001/xyna.log
```
Virtual machine installations use the `local0` facility of rsyslog as output, while xyna containers print to stdout. Xyna defines appenders in xynautils-logging and these are used in the provided log4j2.xml. However, you are free to modify the file according to your needs. This page provides some pointers for configuration changes and configuration snippets with explanations.

The fastest way to modify the default log level is by changing the level attribute in the <Root>-tag. All loggers, that don't have more
specific configuration, will use this level.

## xyna cli
While the factory is running, you can print the current logger configuration by calling ./xynafactory.sh listlogger. This will print all
explicitely configured loggers with their level.

You can also change logger configuration, without restarting the factory, by calling 
```bash
./xynafactory.sh setloglevel (-logger <> -level <>)
```
Changes will take effect immediately, but keep in mind that this configuration change is not persisted and will be lost when you restart
the factory.

Finally, you can reload the configuration file with 
```bash
./xynafactory.sh loadlogproperties.
```

## Configuration examples
Loggers can have multiple Appender references. The following config snippet writes all log messages of level info and higher to stdout and
pipes log messages of level warn and higher to syslog. It assumes the appenders present in the default xyna factory log4j2.xml
```xml
<Root level="info">
  <AppenderRef ref="STDOUT" level="info" />
  <AppenderRef ref="SYSLOG" level="warn" />
</Root>
```

You can also add appenders to specific loggers:
```xml
<Logger name="com.gip.xyna.xprc.XynaProcessing" level "info">
  <AppenderRef ref="SYSLOG" />
</Logger>
```
All maching loggers are triggered, so if you have the root logger set to info with the STDOUT appender set and this snippet for the XynaProcessing processing logger as well,
then you will see logging output both on STDOUT and SYSLOG.

## Default configuration
You can find the current default configuration in the [xyna-factory repository](https://github.com/Xyna-Factory/xyna-factory/blob/main/server/log4j2.xml). It is included in all xyna images.