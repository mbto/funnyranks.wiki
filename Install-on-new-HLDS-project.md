**Install on new Half-Life Dedicated Server (AppID 90) project**
1. Install MySQL server 8+ or use existed

If you have access to MySQL config file `my.ini` it is advisable that you set the default time-zone setting in [mysqld] section, example:
```
[mysqld]
default-time-zone='+03:00' # or yours time zone
```
2. Create MySQL schemas:
```
CREATE DATABASE `funnyranks_stats_project1` CHARACTER SET 'utf8mb4' COLLATE 'utf8mb4_unicode_ci'
```
3. Create MySQL user:
```
-- username:funnyranks_stats_project1 password:funnyranks_stats_project1 (or yours)
-- SET GLOBAL validate_password_check_user_name=OFF;
-- SET GLOBAL validate_password_length=0;
-- SET GLOBAL validate_password_mixed_case_count=0;
-- SET GLOBAL validate_password_number_count=0;
-- SET GLOBAL validate_password_policy=LOW;
-- SET GLOBAL validate_password_special_char_count=0;
CREATE USER `funnyranks_stats_project1`@`%` IDENTIFIED WITH mysql_native_password BY 'funnyranks_stats_project1';

GRANT ALL PRIVILEGES ON `funnyranks_stats_project1`.* TO `funnyranks_stats_project1`@`%`;
FLUSH PRIVILEGES;
```
4. Download tables [https://github.com/mbto/funnyranks/blob/master/funnyranks_stats.sql](https://raw.githubusercontent.com/mbto/funnyranks/master/funnyranks_stats.sql)
5. Import tables:

Unix:
```
mysql -u root --password=root --comments funnyranks_stats_project1 < "/opt/funnyranks/funnyranks_stats.sql"
```
Windows:
```
"C:\Program Files\MySQL\MySQL Server 8.0\bin\mysql.exe" -u root --password=root --comments funnyranks_stats_project1 < "C:\funnyranks_stats.sql"
```
6. Login in broker as project manager [http://provided_by_game_hosting:8080/](http://provided_by_game_hosting:8080/)
(Before this step - broker manager (hosting admin) must add a project manager in [http://provided_by_game_hosting:8080/managers](http://provided_by_game_hosting:8080/managers))
7. Choose your project in [http://provided_by_game_hosting:8080/projects](http://provided_by_game_hosting:8080/projects)
8. Add a ports (determine HLDS port `Execute 'net_address' at HLDS server console or rcon`)
9. Click button 'Apply project changes' for apply all the changes that were in the project
10. Add settings in `server.cfg` file:
```
// sends logs to funnyranks
logaddress 127.0.0.1 27499
log on
sv_logsecret 0 // 0-standard logging, without S2A_LOGKEY.
mp_logdetail 0 // It's optional. Log damage from: 0-off; 1-opponents; 2-of their own; 3-both from opponents and from their own. The funnyranks doesn't need player's damages, so 0.
```
11. Download [plugin funnyranks.amxx](https://github.com/mbto/funnyranks/tree/master/amxx-plugin), move into addons/amxmodx/plugins
12. Add settings to `addons\amxmodx\configs\funnyranks.cfg` file:
```
funnyranks_db_host "ip_of_project_database:3306"
funnyranks_db_username "funnyranks_stats_project1"
funnyranks_db_password "funnyranks_stats_project1"
funnyranks_db_schema "funnyranks_stats_project1"
// nick/ip/steamid. This value should be the one you set in the project settings on the frontend
funnyranks_merge_type "nick"
// supports only 'en' and 'ru'
funnyranks_language "ru"
```

13. Start a HLDS server or changelevel map

Done

![t1](https://github.com/user-attachments/assets/37655d08-82ee-4f90-a026-1f27962d7a4f)
![t2](https://github.com/user-attachments/assets/56055c67-a126-4922-bdeb-e618709abf73)
![t3](https://github.com/user-attachments/assets/d93b9497-dc38-4fab-9663-9a41a29eb5a7)
![t4](https://github.com/user-attachments/assets/9865a88f-a576-452b-9f64-583011b63fcd)

![de_dust20300](https://github.com/user-attachments/assets/1aec4ba1-abc2-4023-93ff-aff8c8b637be)
![de_dust20400](https://github.com/user-attachments/assets/a87780f1-ac6e-4b0e-a3d6-f755bfb340f4)

![de_dust20000](https://user-images.githubusercontent.com/8545291/131224459-b25b24a9-43a0-4a3b-9111-b7107d8bbe97.jpg)
![de_dust20001](https://user-images.githubusercontent.com/8545291/131224460-79f60128-149d-4ac4-90b8-136b0d9fd039.jpg)
![de_dust20003](https://user-images.githubusercontent.com/8545291/131228674-22641f02-bbeb-44de-ab12-4c9dabc894ce.jpg)
![de_dust20002](https://user-images.githubusercontent.com/8545291/131228675-e7da6626-640a-4fd1-a32a-f38cdf583994.jpg)
![de_dust20004](https://user-images.githubusercontent.com/8545291/131224464-55a75722-ca5b-4ec9-9d99-a9a9f1c7a1d5.jpg)
![de_dust20005](https://user-images.githubusercontent.com/8545291/131224465-fa73f2b2-a6bf-42a3-a028-5680f38d1fbb.jpg)

![de_dust20003](https://user-images.githubusercontent.com/8545291/131229909-62f67cb3-1e3c-4784-8955-57bc111bbcd2.jpg)
![de_dust20004](https://user-images.githubusercontent.com/8545291/131229910-a9bc4d30-5c73-4041-8ee2-9ab219cf7688.jpg)
![de_dust20005](https://user-images.githubusercontent.com/8545291/131229905-3827b645-eff5-4850-9ab9-4798083267db.jpg)
![de_dust20006](https://user-images.githubusercontent.com/8545291/131229906-d1870fd4-37d6-4fb9-b1b6-826272fdeed7.jpg)
![de_dust20007](https://user-images.githubusercontent.com/8545291/131229908-83bcee04-ade3-49a9-8753-8020a016e793.jpg)

Example /top15 players:

![de_dust20100](https://github.com/user-attachments/assets/38e65b2e-2c99-4751-924c-77702cb13d74)
![de_dust20200](https://github.com/user-attachments/assets/78e5debd-2525-4708-bf93-cb411f0acf71)
