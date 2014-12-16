# Architecture  

## SDI-core  

provides the application runner, including features like:  
  - sophisticated configuration concept
  - collecting data on each step for compiling a final report
  - custom annotations (for pluggable components)
 
provides some core technologies which can be used for all target platforms:
  - fully featured FTP client (incl. redirecting its console output to the log4j2 framework)
  - simple SSH client (for executing shell commands on the target platform)
  - generic data converters for collecting data from CSV files (date, image, number list), including the possibility to plug in custom converters by annotation
  - mail client: Full featured for all SMTP connection kinds (SSL, StartTLS), but currently only capable of plain text mails
  - a configurable CSV parser
  - a report engine which collects the report data by a custom log4j2 appender
  - 

## SDI-plugins-oxwall

Implements all business rules on how to interact with the oxwall community software platform:
  - password generation
  - DB inserts (including joins to avatar table, custom profile answers, group and role membership)
  - FTP upload of avatar picture files
  - SSH access to change the access rights of these uploaded files

  
## SDI-parent

A maven parent project for managing the core and the plugin modules:
  - Dependency management
  - assembly descriptor
  
  
## SDI-example-customer

This is a blueprint
  
    