**Example select player**

For project with merge type by 'Nick':
```
call PlayerByName('LANCER|RuS|', (select count(*) from `rank`), 'ru');
```
id | kills | deaths | time_secs | rank_id | lastseen_datetime   | last_server_name | gaming_time | rank_name | stars        | kaomoji
---|-------|--------|-----------|---------|---------------------|------------------|-------------|-----------|--------------|---------
12 | 117   | 126    | 2435      | 1       | 2020-05-27 02:39:43 | Public Server    | 40м 35с     | Сынок     | 彡ノノノノノ      |	¯\\_(ツ)_/¯

For project with merge type by 'IP':
```
call PlayerByIp(inet_aton('51.51.50.226'), (select count(*) from `rank`), 'en');
```
id | kills | deaths | time_secs | rank_id | lastseen_datetime   | last_server_name | gaming_time | rank_name | stars   | kaomoji
---|-------|--------|-----------|---------|---------------------|------------------|-------------|-----------|---------|---------
585|24|31|3626163|28|2021-08-27 15:52:27|Public Server|1mo 11d 23h 16m|Director|彡彡彡ノノノ|(ಥ﹏ಥ)

For project with merge type by 'Steam ID':
```
call PlayerBySteamId64(76561202255232977, (select count(*) from `rank`), 'ru');
```
id | kills | deaths | time_secs | rank_id | lastseen_datetime   | last_server_name | gaming_time | rank_name | stars   | kaomoji
---|-------|--------|-----------|---------|---------------------|------------------|-------------|-----------|---------|---------
53|16|9|914499|10|2021-08-27 15:52:27|Public Server|10дн 14ч 1м|Жульбан|彡ノノノノノ|(°‿°)

```
call PlayerBySteamId2('1:2147483624', (select count(*) from `rank`), 'ru');
```
id | kills | deaths | time_secs | rank_id | lastseen_datetime   | last_server_name | gaming_time | rank_name | stars   | kaomoji
---|-------|--------|-----------|---------|---------------------|------------------|-------------|-----------|---------|---------
53|16|9|914499|10|2021-08-27 15:52:27|Public Server|10дн 14ч 1м|Жульбан|彡ノノノノノ|(°‿°)
