**Example select player**

For project with merge type by 'Nick':
```
call PlayerByName('TSK_3655', 'ru', 1)

place	id	name	kills	deaths	gaming_time	stars	level	rank_name	kaomoji	lastseen_datetime	last_server_name
3	61170	TSK_3655	10895	29008	7мес 20дн 15ч 2м	★★★★★★	56	Непобедимый	（︶︿︶）	2021-11-02 03:25:56	Ito Sakura
```
For project with merge type by 'IP':
```
call PlayerByIp('51.146.22.51', 'ru', 1)

place	id	ip	kills	deaths	gaming_time	stars	level	rank_name	kaomoji	lastseen_datetime	last_server_name
51	31710	51.146.22.51	7625	9782	18дн 2ч 12м	★★★★☆☆	40	Боец	(ﾉ°ヮ°)ﾉ*:･ﾟ✧	2022-07-04 22:23:15	Yamazaki Nanami
```
For project with merge type by 'Steam ID':
```
call PlayerBySteamId64(76561200612795712, 'ru', 1)

place	id	steamid2	kills	deaths	gaming_time	stars	level	rank_name	kaomoji	lastseen_datetime	last_server_name
168	77917	0:1326264992	20716	871	1дн 20ч	★☆☆☆☆☆	4	Кабан	¯\_(ツ)_/¯	2023-02-21 14:27:03	Ando Hina
```
```
call PlayerBySteamId2('STEAM_0:0:36240648', 'ru', 1)

place	id	steamid2	kills	deaths	gaming_time	stars	level	rank_name	kaomoji	lastseen_datetime	last_server_name
69	75905	0:36240648	12963	19409	15дн 14ч 41м	★★★☆☆☆	34	Халявщик	(づ° ³°)づ	2021-08-30 00:16:10	Xiong Jialun
```
```
call Top('nick', 'ru', 0, 15, 1)

place	id	identity	kills	deaths	time_secs	gaming_time	stars	level	rank_name	kaomoji
1	19257	KpyTblLLlKa	8168	12942	30263542	11мес 20дн 6ч 32м	★★★★★★	56	Непобедимый	（︶︿︶）
2	31533	RAFIK	1968	5217	27734765	10мес 21дн 6м	★★★★★★	56	Непобедимый	（︶︿︶）
3	61170	TSK_3655	10895	29008	19926176	7мес 20дн 15ч 2м	★★★★★★	56	Непобедимый	（︶︿︶）
4	31082	KILLER Tesciowej	3715	843	2186423	25дн 7ч 20м	★★★★★☆	55	Старая школа	（︶︿︶）
5	51468	Bandit**	24850	28587	2178247	25дн 5ч 4м	★★★★★☆	55	Старая школа	（︶︿︶）
6	10590	[oFF]ZorroDuck	6197	6117	2170294	25дн 2ч 51м	★★★★★☆	55	Старая школа	（︶︿︶）
7	93570	MARTO	25889	11838	2168881	25дн 2ч 28м	★★★★★☆	55	Старая школа	（︶︿︶）
8	68240	c0sm0?!	28123	14770	2147867	24дн 20ч 37м	★★★★★☆	54	Босс	ლ(ಠ益ಠლ)
9	13449	x4team-m11ok	10655	21305	2136405	24дн 17ч 26м	★★★★★☆	54	Босс	ლ(ಠ益ಠლ)
10	33001	beSt what?	15309	5407	2110498	24дн 10ч 14м	★★★★★☆	54	Босс	ლ(ಠ益ಠლ)
11	41888	ra3upoBka(He nPeT)	16116	14660	2109602	24дн 10ч	★★★★★☆	53	Штурмовой	ლ(ಠ益ಠლ)
12	39383	B!ood_$u(k3r	13809	24836	2086583	24дн 3ч 36м	★★★★★☆	53	Штурмовой	ლ(ಠ益ಠლ)
13	63333	Sweet Cake	20073	1661	2077281	24дн 1ч 1м	★★★★★☆	53	Штурмовой	ლ(ಠ益ಠლ)
14	25108	DuHuCbka	19265	13620	2065448	23дн 21ч 44м	★★★★★☆	52	Фраер	(ノಠ益ಠ)ノ彡
15	54109	|B|DPOBA>>>N@smork	26201	1963	2060375	23дн 20ч 19м	★★★★★☆	52	Фраер	(ノಠ益ಠ)ノ彡
```
```
call Top('nick', 'ru', 15, 15, 1)

place	id	identity	kills	deaths	time_secs	gaming_time	stars	level	rank_name	kaomoji
16	30306	HEYMEXA KPUBOPYKUU*	17407	24074	2058919	23дн 19ч 55м	★★★★★☆	52	Фраер	(ノಠ益ಠ)ノ彡
17	31988	Vladlen	16003	28230	2050095	23дн 17ч 28м	★★★★★☆	52	Фраер	(ノಠ益ಠ)ノ彡
18	75126	[HeBe3yXa]	29080	29920	2021854	23дн 9ч 37м	★★★★★☆	51	Аим	(ノಠ益ಠ)ノ彡
19	3773	mat3	24372	12475	2014806	23дн 7ч 40м	★★★★★☆	51	Аим	(ノಠ益ಠ)ノ彡
20	59619	Shady[ua]	24282	26253	2007637	23дн 5ч 40м	★★★★★☆	51	Аим	(ノಠ益ಠ)ノ彡
21	43939	[Unregistered]PORSP	12670	3870	1993218	23дн 1ч 40м	★★★★★☆	51	Аим	(ノಠ益ಠ)ノ彡
22	89139	B PO}|{Y 6aX	7764	1976	1979179	22дн 21ч 46м	★★★★★☆	50	Здоровяк	(ノಠ益ಠ)ノ彡
23	66290	ko4a	10888	6875	1964734	22дн 17ч 45м	★★★★★☆	50	Здоровяк	(ノಠ益ಠ)ノ彡
24	20361	go6o	9177	14186	1961761	22дн 16ч 56м	★★★★★☆	50	Здоровяк	(ノಠ益ಠ)ノ彡
25	20693	M.i.M. team | Serg	29647	8474	1959844	22дн 16ч 24м	★★★★★☆	50	Здоровяк	(ノಠ益ಠ)ノ彡
26	59680	FBI AG-007 GEO	13261	7349	1958290	22дн 15ч 58м	★★★★★☆	50	Здоровяк	(ノಠ益ಠ)ノ彡
27	79005	[Unregistered]MRHLG	25734	21296	1948681	22дн 13ч 18м	★★★★★☆	49	Каратель	(ノಠ益ಠ)ノ彡
28	4697	GimzO	12618	15040	1931014	22дн 8ч 23м	★★★★★☆	49	Каратель	(ノಠ益ಠ)ノ彡
29	38056	A_L_T_A_I_R	26644	13827	1915956	22дн 4ч 12м	★★★★★☆	49	Каратель	(ノಠ益ಠ)ノ彡
30	59761	PuuPyy	26783	21372	1915388	22дн 4ч 3м	★★★★★☆	49	Каратель	(ノಠ益ಠ)ノ彡
```
```
call Top('ip', 'ru', 0, 15, 1)

place	id	identity	kills	deaths	time_secs	gaming_time	stars	level	rank_name	kaomoji
1	19257	72.131.15.199	8168	12942	30263542	11мес 20дн 6ч 32м	★★★★★★	56	Непобедимый	（︶︿︶）
2	31533	130.12.85.42	1968	5217	27734765	10мес 21дн 6м	★★★★★★	56	Непобедимый	（︶︿︶）
3	61170	52.106.163.232	10895	29008	19926176	7мес 20дн 15ч 2м	★★★★★★	56	Непобедимый	（︶︿︶）
4	31082	133.67.84.193	3715	843	2186423	25дн 7ч 20м	★★★★★☆	55	Старая школа	（︶︿︶）
5	51468	118.91.209.2	24850	28587	2178247	25дн 5ч 4м	★★★★★☆	55	Старая школа	（︶︿︶）
6	10590	1.231.5.250	6197	6117	2170294	25дн 2ч 51м	★★★★★☆	55	Старая школа	（︶︿︶）
7	93570	215.13.11.12	25889	11838	2168881	25дн 2ч 28м	★★★★★☆	55	Старая школа	（︶︿︶）
8	68240	219.139.33.166	28123	14770	2147867	24дн 20ч 37м	★★★★★☆	54	Босс	ლ(ಠ益ಠლ)
9	13449	153.43.179.145	10655	21305	2136405	24дн 17ч 26м	★★★★★☆	54	Босс	ლ(ಠ益ಠლ)
10	33001	190.60.80.159	15309	5407	2110498	24дн 10ч 14м	★★★★★☆	54	Босс	ლ(ಠ益ಠლ)
11	41888	115.223.118.155	16116	14660	2109602	24дн 10ч	★★★★★☆	53	Штурмовой	ლ(ಠ益ಠლ)
12	39383	32.254.32.204	13809	24836	2086583	24дн 3ч 36м	★★★★★☆	53	Штурмовой	ლ(ಠ益ಠლ)
13	63333	134.35.181.135	20073	1661	2077281	24дн 1ч 1м	★★★★★☆	53	Штурмовой	ლ(ಠ益ಠლ)
14	25108	25.182.122.156	19265	13620	2065448	23дн 21ч 44м	★★★★★☆	52	Фраер	(ノಠ益ಠ)ノ彡
15	54109	188.224.39.33	26201	1963	2060375	23дн 20ч 19м	★★★★★☆	52	Фраер	(ノಠ益ಠ)ノ彡
```
```
-- EXAMPLE CALLS PROCEDURES:


-- call PlayerById('nick', 27812, 'ru', 1)
-- call PlayerById('ip', 27812, 'ru', 1)
-- call PlayerById('steamid', 27812, 'ru', 1)
-- call PlayerByName('TSK_3655', 'ru', 1)
-- call PlayerByIp('51.146.22.51', 'ru', 1)
-- call PlayerBySteamId2('STEAM_0:0:36240648', 'ru', 1)
-- call PlayerBySteamId64(76561200612795712, 'ru', 1)

-- call Top('nick', 'ru', 0, 15, 1)
-- call Top('nick', 'ru', 15, 15, 1)
-- call Top('ip', 'ru', 0, 15, 1)
-- call Top('steamid', 'ru', 0, 15, 1)
-- call TopCursor('nick', 'ru', null, null, null, 'next', 15, 1)
-- call TopCursor('ip', 'ru', null, null, null, 'next', 15, 1)
-- call TopCursor('steamid', 'ru', null, null, null, 'next', 15, 1)
-- call TopCursor('nick', 'ru', null, null, null, 'next', 15, 1)
-- call TopCursor('ip', 'ru', null, null, null, 'next', 15, 1)
-- call TopCursor('steamid', 'ru', null, null, null, 'next', 15, 1)
-- call TopCursor('nick', 'ru', 54, 42812035, 87728, 'next', 15, 1)
-- call TopCursor('nick', 'ru', 51, 42835436, 30597, 'next', 15, 1)
-- call TopCursor('nick', 'ru', 50, 43192890, 100564, 'prev', 15, 1)
-- call TopCursor('nick', 'ru', 54, 42812035, 87728, 'prev', 15, 1)
-- call TopCursor('ip', 'ru', 56, 31489471, 59486, 'prev', 15, 1)
-- call TopCursor('steamid', 'ru', 56, 31489471, 59486, 'prev', 15, 1)
-- call TopCursor('nick', 'ru', 56, 31491773, 9100, 'next', 15, 1)

-- CALL HistoryByIdOrAll(27812, 'nick', 'ru', 1, 0, 15);
-- CALL HistoryByIdOrAll(27812, 'ip', 'ru', 1, 0, 15);
-- CALL HistoryByIdOrAll(27812, 'steamid', 'ru', 1, 0, 15);
-- CALL HistoryByIdOrAll(null, 'nick', 'ru', 1, 0, 15);
-- CALL HistoryByIdOrAll(null, 'ip', 'ru', 1, 0, 15);
-- CALL HistoryByIdOrAll(null, 'steamid', 'ru', 1, 0, 15);
-- CALL HistoryByIdOrAllPrettyRanks(null, 'nick', 'ru', 1, 0, 150);
-- CALL HistoryByIdOrAllPrettyRanks(31424, 'nick', 'ru', 1, 0, 15);
-- CALL HistoryByIdOrAllPrettyRanks(null, 'nick', 'ru', 1, 0, 15);

call HistoryByIdOrAll(target_id /*int*/, display_type /*varchar(7)*/, lang /*varchar(5)*/, is_unicode /*tinyint*/, poffset /*int*/, plimit /*int*/);
call HistoryByIdOrAllPrettyRanks(target_id /*int*/, display_type /*varchar(7)*/, lang /*varchar(5)*/, is_unicode /*tinyint*/, poffset /*int*/, plimit /*int*/);
call PlayerById(display_type /*varchar(7)*/, target_id /*int*/, lang /*varchar(5)*/, is_unicode /*tinyint*/);
call PlayerByIp(ip /*varchar(15)*/, lang /*varchar(5)*/, is_unicode /*tinyint*/);
call PlayerByName(name /*varchar(31)*/, lang /*varchar(5)*/, is_unicode /*tinyint*/);
call PlayerBySteamId2(steamId2 /*varchar(22)*/, lang /*varchar(5)*/, is_unicode /*tinyint*/);
call PlayerBySteamId64(steamId64 /*decimal*/, lang /*varchar(5)*/, is_unicode /*tinyint*/);
call Top(display_type /*varchar(7)*/, lang /*varchar(5)*/, poffset /*int*/, plimit /*int*/, is_unicode /*tinyint*/);
call TopCursor(display_type /*varchar(7)*/, lang /*varchar(5)*/, last_level /*int*/, last_time_secs /*int*/, last_id /*int*/, cursor_direction /*varchar(4)*/, plimit /*int*/, is_unicode /*tinyint*/);
```

