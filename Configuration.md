There are two configuration files in ./src/main/resources

* log configuration file: log4j2.xml
* report configuration: report.properties

### log4j2.xml

Here you can set the log format, log level and file path for the log messages. 
By default a log file will be written to ./log/all.log. 

### report.properties

This file is intended to be used with `ReportProperties`.
Here you can set the path, filename and name of your testapplication.
The application name will be included in the report file.
These arguments are mandatory as they are expected by `JUnitReportCreator`,
which takes an instance of `ReportProperties` as constructor argument. 

However, you are not limited to use `ReportProperties`. `JUnitReportCreator`
is also capable of taking the necessary arguments in a constructor for this purpose.

