**Install on game hosting**
1. Install Java 11 from at [adoptopenjdk.net](https://adoptopenjdk.net/releases.html?variant=openjdk11&jvmVariant=hotspot) or [github.com/raphw/raphw.github.io](https://github.com/raphw/raphw.github.io/blob/master/openjdk/openjdk.csv) or [oracle.com/java](https://www.oracle.com/java/technologies/javase-downloads.html) if not installed
2. Install MySQL server 8+ or use existed

Be sure, MySQL server have a default time-zone setting in [mysqld] section, example:
```
[mysqld]
default-time-zone='+03:00' # or yours time zone
```
3. Create MySQL schemas:
```
CREATE DATABASE `funnyranks` CHARACTER SET 'utf8mb4' COLLATE 'utf8mb4_unicode_ci'
CREATE DATABASE `funnyranks_maxmind_country` CHARACTER SET 'utf8mb4' COLLATE 'utf8mb4_unicode_ci'
```
4. Create MySQL user:
```
-- username:funnyranks password:funnyranks (or yours)
CREATE USER `funnyranks`@`%` IDENTIFIED WITH mysql_native_password BY 'funnyranks';
GRANT Alter, Alter Routine, Create, Create Routine, Create Temporary Tables, Create View, Delete, 
Drop, Event, Execute, Grant Option, Index, Insert, Lock Tables, References, Select, Show View, 
Trigger, Update ON `funnyranks`.* TO `funnyranks`@`%`;
GRANT Alter, Alter Routine, Create, Create Routine, Create Temporary Tables, Create View, Delete, 
Drop, Event, Execute, Grant Option, Index, Insert, Lock Tables, References, Select, Show View, 
Trigger, Update ON `funnyranks_maxmind_country`.* TO `funnyranks`@`%`;
```
5. Download tables [https://github.com/mbto/funnyranks/blob/master/funnyranks.sql](https://raw.githubusercontent.com/mbto/funnyranks/master/funnyranks.sql)
6. Import tables:

Unix:
```
mysql -u root --password=root --comments funnyranks < "/opt/funnyranks/funnyranks.sql"
```
Windows:
```
"C:\Program Files\MySQL\MySQL Server 8.0\bin\mysql.exe" -u root --password=root --comments funnyranks < "C:\funnyranks\funnyranks.sql"
```
7. Download broker from [releases](https://github.com/mbto/funnyranks/releases) (.jar)
8. Download config file `application.properties` from [https://github.com/mbto/funnyranks/blob/master/src/main/resources/application.properties](https://raw.githubusercontent.com/mbto/funnyranks/master/src/main/resources/application.properties)
9. Configure values in `application.properties` as you need:
* `funnyranks.broker.name=broker_1` - **unique broker name**. Each broker instance must have unique broker name per hosting.
* `funnyranks.datasource.jdbcUrl=jdbc:mysql://127.0.0.1:3306/`
* `funnyranks.datasource.username=funnyranks`
* `funnyranks.datasource.password=funnyranks (or yours)`
* `server.servlet.context-path=/`
* `server.port=8080`
* `...`
10. Create launch script:

Unix - launch.sh:
```
#!/bin/bash
java -jar /opt/funnyranks/funnyranks.jar --spring.config.location=/opt/funnyranks/application.properties >> /opt/funnyranks/logs/funnyranks.log 2>&1
```
or
```
#!/bin/bash
java -jar /opt/funnyranks/funnyranks.jar --spring.config.location=/opt/funnyranks/application.properties --logging.file=/opt/funnyranks/logs/funnyranks.log
```
Windows - launch.bat:
```
@echo off
start "funnyranks" "C:\Program Files\Java\jdk-11.0.11\bin\java.exe" -jar C:\funnyranks\funnyranks.jar --spring.config.location=C:\funnyranks\application.properties --logging.file=C:\funnyranks\logs\funnyranks.log
exit
```
11. Administrate funnyranks broker available in [http://127.0.0.1:8080/](http://127.0.0.1:8080/)

Done

For graceful shutdown broker on `Ctrl+C` or signal `kill process_pid` or from [http://127.0.0.1:8080/brokers](http://127.0.0.1:8080/brokers)