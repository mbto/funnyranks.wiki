**Install on game hosting**
1. Install Java 25 from at [oracle.com/java](https://www.oracle.com/java/technologies/javase-downloads.html) if not installed
2. Install MySQL server 8+ or use existed
Be sure, MySQL server have a default time-zone setting in [mysqld] section, example:
```
[mysqld]
default-time-zone='+03:00' # or yours time zone
group-concat-max-len=4294967295
```
3. Create MySQL schemas:
```
CREATE DATABASE `funnyranks` CHARACTER SET 'utf8mb4' COLLATE 'utf8mb4_unicode_ci'
```
4. Create MySQL user:
```
-- username:funnyranks password:funnyranks (or yours)
-- SET GLOBAL validate_password_check_user_name=OFF;
-- SET GLOBAL validate_password_length=0;
-- SET GLOBAL validate_password_mixed_case_count=0;
-- SET GLOBAL validate_password_number_count=0;
-- SET GLOBAL validate_password_policy=LOW;
-- SET GLOBAL validate_password_special_char_count=0;
CREATE USER `funnyranks`@`%` IDENTIFIED WITH mysql_native_password BY 'funnyranks';

GRANT ALL PRIVILEGES ON `funnyranks`.* TO `funnyranks`@`%` WITH GRANT OPTION;
FLUSH PRIVILEGES;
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
* `funnyranks.datasource.jdbcUrl=jdbc:mysql://127.0.0.1:3306/funnyranks`
* `funnyranks.datasource.schema=funnyranks`
* `funnyranks.datasource.username=funnyranks`
* `funnyranks.datasource.password=funnyranks (or yours)`
* `server.servlet.context-path=/`
* `server.port=8080`
* `maxmind.city.mmdb.filepath=C:\\GeoLite2\\mmdb\\GeoLite2-City.mmdb`
* `#maxmind.city.mmdb.filepath=/etc/nginx/geoip/GeoLite2-City.mmdb`
* `...`
10. Put GeoLite2-City.mmdb (from [MaxMind GeoLite2 database](https://maxmind.com) or "google mirrors"): to /etc/nginx/geoip/GeoLite2-City.mmdb
11. Create launch script:

Unix - launch.sh:
```
#!/bin/bash
/usr/lib/jvm/jdk-25/bin/java -jar /opt/funnyranks/funnyranks.jar --spring.config.location=/opt/funnyranks/application.properties >> /opt/funnyranks/logs/funnyranks.log 2>&1
```
or
```
#!/bin/bash
/usr/lib/jvm/jdk-25/bin/java -jar /opt/funnyranks/funnyranks.jar --spring.config.location=/opt/funnyranks/application.properties --logging.file.name=/opt/funnyranks/logs/funnyranks.log
```
or /etc/systemd/system/funnyranks.service
```
[Unit]
Description=funnyranks java app
After=mysql.service

[Service]
WorkingDirectory=/opt/funnyranks/
ExecStart=/usr/lib/jvm/jdk-25/bin/java -jar /opt/funnyranks/funnyranks.jar --spring.config.location=/opt/funnyranks/application.properties --logging.file.name=/opt/funnyranks/logs/funnyranks.log
Restart=always
RestartSec=2

[Install]
WantedBy=multi-user.target

```
Windows - launch.bat:
```
@echo off
start "funnyranks" "C:\Program Files\Java\jdk-25\bin\java.exe" -jar C:\funnyranks\funnyranks.jar --spring.config.location=C:\funnyranks\application.properties --logging.file.name=C:\funnyranks\logs\funnyranks.log
exit
```
12. Administrate funnyranks broker available in [http://127.0.0.1:8080/](http://127.0.0.1:8080/)
* Login:admin
* Password:admin

Done

For graceful shutdown broker on `Ctrl+C` or signal `kill process_pid` or `systemctl stop funnyranks`