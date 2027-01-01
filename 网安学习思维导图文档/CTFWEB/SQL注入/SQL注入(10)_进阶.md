
# PostgreSQL数据库相关sql注入知识点


## 补：PostgreSQL数据库介绍
==**PostgreSQL** 是一款开源的对象-关系型数据库管理系统（ORDBMS），默认监听 **5432** 端口。==在网络安全与 SQL 注入防护领域，它以**严格的 SQL 标准合规性、强类型检查、原生支持堆叠查询**以及**强大的扩展机制**著称：对防御者而言，它的权限颗粒度和强类型校验提供了扎实的底层防线；但一旦因配置不当或高权限运行而遭遇 SQL 注入，其内置的命令执行与文件操作特性也会使危害迅速扩大至操作系统层。



例：

![](20270101_142505.jpg)



### 一、底层架构与逻辑层级

PostgreSQL 采用**多进程架构**（而非 MySQL 的多线程架构）。下图展示了其核心运行结构：主控进程 **Postmaster** 监听连接请求，每接入一个客户端便派生独立的 **Backend Process** 进行处理，多个后端进程共享 **Shared Memory**，并由 **Logging Collector** 等后台工具进程（Utility Processes）统一管理日志（**Log files**）与底层磁盘数据文件（**Data Files**、**Physical Files**）。



==从安全视角看，这一架构带来两个关键特征：==

- **操作系统级强制降权**：PostgreSQL 禁止以 Linux 的 `root` 身份启动，所有 `Backend Process` 默认运行在低权限的系统账号（通常是 `postgres`）下，天然限制了数据库被攻破后的直接 OS 权限。
    
- **严格的逻辑隔离层级**：其数据组织结构为 **Database Cluster（实例） → Database（数据库） → Schema（模式，默认 `public`） → Table / View / Function（对象）**。与 MySQL 不同，PostgreSQL **不支持单连接直接跨库查询**（除非显式安装并授权 `dblink` 或 `postgres_fdw` 外部数据封装扩展），这使得注入攻击的默认影响面被收敛在当前连接的数据库内部。




在信息收集与元数据审计中，核心依赖两套系统视图：

- **`information_schema`**：遵循 ANSI SQL 标准的视图（如 `information_schema.tables`、`information_schema.columns`）。
    
- **`pg_catalog`**：PostgreSQL 原生底层系统目录，包含更丰富的安全元数据，例如 `pg_database`（库列表）、`pg_tables`（表列表）、`pg_roles`（角色与权限）、`pg_shadow`（含密码哈希，仅超级用户可读）以及 `pg_stat_activity`（当前活跃会话与执行语句）。


例：
![](20270101_143020.jpg)









### PostgreSQL数据库中的存储结构和相关表
PostgreSQL 的核心特征在于“==逻辑上强隔离、物理上基于 OID 映射、元数据双轨并存==”。理解它的存储布局与系统表结构，能帮助防御者准确评估 SQL 注入的横向影响范围（Blast Radius）、识别针对原生目录的探测流量，并完成数据库与操作系统层的联动加固。


#### 一、逻辑存储结构：多层级隔离与安全边界

PostgreSQL 的逻辑组织呈严格的四级树状结构：**Database Cluster（数据库集簇） → Database（数据库） → Schema（模式） → Database Objects（表、视图、索引、函数等）**。

- **Database Cluster（数据库集簇 / 实例）**：由单个 PostgreSQL 服务进程统一管理的一组数据库集合，共享同一套全局角色（Role）和表空间（Tablespace）定义。
    
- **Database（数据库）与默认内置库**：每个新建实例默认包含三个数据库：
    
    - `postgres`：默认的管理与连接用数据库。
        
    - `template1`：新建数据库时的默认模板。**安全风险在于**：若高权限攻击者向 `template1` 植入恶意函数或触发器，后续所有新建的业务库都会自动继承该后门。
        
    - `template0`：只读的纯净原始模板，用于恢复或创建不同字符集的新库。
        
    - **天然隔离边界**：客户端每次连接只能绑定到一个具体 Database，原生 SQL **无法直接跨库查询**（不同于 MySQL 的 `db_name.table_name`）。这意味着在未启用 `dblink` 或 `postgres_fdw` 扩展的情况下，SQL 注入默认无法直接读取同实例下的其他业务库数据。
    
- **Schema（模式）与 `search_path`**：Schema 是数据库内部的命名空间，用于逻辑分组。每个库默认包含三个关键模式：存放业务表的 **`public`**、存放原生系统目录的 **`pg_catalog`** 以及存放标准元数据视图的 **`information_schema`**。
    
    - 当 SQL 语句未显式指定模式前缀（如只写 `SELECT * FROM users`）时，引擎按 `search_path` 参数顺序依次查找对象。如果未收紧低权用户对 `public` 模式的创建权限，就可能诱发 **Schema 劫持（特洛伊木马对象攻击）**。
    
- **Tablespace（表空间）**：连接逻辑对象与物理磁盘路径的桥梁，允许管理员将特定数据库或表存放到主数据目录之外的指定挂载点。


例：

![](20270101_143259.jpg)






#### 二、物理存储结构：`$PGDATA` 目录与 OID 映射

在操作系统磁盘上，整个 ==**database cluster**== 对应一个主数据目录 **`$PGDATA/`**（即 `base directory`）。下图展示了其核心物理布局：PostgreSQL 不直接以库名或表名命名磁盘文件，而是为每个数据库和表分配唯一的数字标识符 **OID（Object Identifier）**，并将各数据库存放在 `base/` 下对应的 OID 子目录中（如 `1/(template0)`、`12891/(template1)`、`12896/(postgres)`），每个数据表在磁盘上由对应 OID 的数据文件以及空闲空间映射（free-space maps）与可见性映射（visibility maps）等附属文件组成。


例：
![](Pasted%20image%2020270101143750.png)



从安全审计与应急响应角度，`$PGDATA/` 下的关键目录与文件各具高敏价值：

|**路径 / 文件**|**核心存储内容**|**安全审计与攻防关注点**|
|---|---|---|
|**`postgresql.conf`**|实例全局运行参数（端口、监听地址、日志、SSL 等）|审计暴露面与日志策略的基准文件|
|**`postgresql.auto.conf`**|由 `ALTER SYSTEM` 命令动态写入的参数（**优先级高于 `postgresql.conf`**）|**隐蔽持久化点**：高权限注入可能通过 `ALTER SYSTEM` 修改动态加载库或日志路径|
|**`pg_hba.conf`**|基于主机的客户端访问控制与认证方式|决定内网信任网段与认证算法（应排查是否存在 `trust` 或弱 `md5`）|
|**`base/<DB_OID>/`**|各业务数据库的表、索引、FSM 与 VM 文件（单文件默认 1GB 切分，页大小 8KB）|数据库最核心的资产落盘区；未加密时若 OS 权限失守可直接提取原始数据页|
|**`global/`**|跨库共享的全局系统表数据（如角色、密码哈希、数据库列表）|包含 `pg_authid` 等高敏元数据，属于最高保护级别目录|
|**`pg_wal/`**（旧版 `pg_xlog/`）|预写式日志（Write-Ahead Logging）|记录所有数据修改操作，既可用于入侵后取证回溯，也需防备份泄露导致敏感数据外泄|
|**`pg_tblspc/`**|指向自定义外部 **`tablespace`** 的符号链接|审计非默认存储路径，防范将数据库写入目录错误指向 Web 根目录|
|**`pg_stat/` & `pg_logical/`**|运行统计信息与逻辑复制状态数据|用于排查异常数据同步（逻辑复制通道可能被滥用于隐蔽数据外带）|


>注：**与文件读取注入的关联**：PostgreSQL 内置的 `pg_read_file()` 等函数默认仅限超级用户或 `pg_read_server_files` 角色调用，且早期版本曾限制仅读取 `$PGDATA` 目录内文件。一旦高权限账号发生注入，读取 `pg_hba.conf` 和 `postgresql.conf` 往往是攻击者摸清内网拓扑与安全配置的第一步。






#### 三、核心系统表与视图（SQL 注入审计重点）

在 SQL 注入中，攻击者必须先探测数据库结构与权限状态才能进一步利用。PostgreSQL 提供了两套并行的元数据查询入口：

1. **`information_schema`**：遵循 ANSI SQL 标准的只读视图集合，字段名与 MySQL、SQL Server 高度兼容，是自动化注入工具（如 SQLMap）的首选。它会自动过滤掉当前角色无权访问的对象。
    
2. **`pg_catalog`**：PostgreSQL 原生底层系统目录，性能更高且信息更全，包含角色属性、密码哈希、全局运行参数及实时会话 SQL。需要注意的是，**`pg_catalog` 中大部分目录表对普通低权限用户默认可读**（仅 `pg_shadow`、`pg_authid` 等极少数凭据表强制要求 `SUPERUSER`）。
    

下表按安全审计与攻防阶段梳理了最关键的系统表与视图：


|**审计维度**|**核心系统表 / 视图**|**关键字段与信息价值**|**权限要求与防御重点**|
|---|---|---|---|
|**库与模式探测**|`pg_catalog.pg_database`|`datname`（实例内所有数据库名）、`datdba`（所有者）|默认对普通用户可读；WAF 应监控对其的异常枚举|
||`information_schema.schemata` / `pg_catalog.pg_namespace`|`schema_name` / `nspname`（当前库内所有 Schema）|用于定位非 `public` 的隐藏业务 Schema|
|**表与列探测**|`information_schema.tables` / `pg_catalog.pg_tables`|`table_schema`、`table_name` / `schemaname`、`tablename`|审计时常结合 `schemaname = 'public'` 排除系统表干扰|
||`pg_catalog.pg_class`|`relname`（表/视图/索引名）、`relkind`（`'r'` 为普通表）|绕过常规 `information_schema` 关键字拦截的常见替代目标|
||`information_schema.columns` / `pg_catalog.pg_attribute`|`column_name`、`data_type` / `attname`（字段名）|强类型特性下，注入必须同时获知列名与类型才能构造 `UNION`|
|**角色与提权审计**|`pg_catalog.pg_roles` / `pg_catalog.pg_user`|`rolname`、`rolsuper`（是否超管）、`rolcreaterole`、`rolbypassrls`|用于判断当前注入点权限级别；`pg_user` 中密码字段已脱敏为 `********`|
||`pg_catalog.pg_auth_members`|`roleid`、`member`（角色继承关系）|**极易被忽略的检查项**：排查业务账号是否间接继承了 `pg_execute_server_program` 等高危内置角色|
||`pg_catalog.pg_shadow` / `pg_catalog.pg_authid`|`usename`/`rolname`、`passwd`/`rolpassword`（`md5` 或 `SCRAM-SHA-256` 哈希）|**仅 `SUPERUSER` 可读**；若日志出现针对这两张表的查询，通常意味着攻击者已怀疑拿到超管权限|
|**配置与会话监控**|`pg_catalog.pg_settings`|`name`、`setting`（对应 `SHOW ALL`，可查 `data_directory`、`log_directory` 等）|敏感环境配置泄露源头，部分敏感参数仅限超管或 `pg_read_all_settings` 查看|
||`pg_catalog.pg_stat_activity`|`datname`、`usename`、`client_addr`、`query`（正在执行的 SQL）|普通用户仅能看自身会话；超管或 `pg_read_all_stats` 可窥探全实例明文 SQL 与内网客户端 IP|
|**扩展与文件风险**|`pg_catalog.pg_extension` / `pg_catalog.pg_proc`|已安装扩展（如 `dblink`）与自定义函数定义|用于排查危险扩展、不信任过程语言（如 `plpythonu`）及 `SECURITY DEFINER` 提权函数|
||`pg_catalog.pg_largeobject`|`loid`、`pageno`、`data`（二进制大对象切片数据）|高权限注入利用 `lo_import`/`lo_export` 写恶意 `.so` 动态库或文件的底层落脚表|



例：
![](20270101_144155.jpg)












## 补：PostgreSQL数据库基本操作

### 增删改查
**==（略，增删改查功能方式和语法与mysql数据库的操作基本相同）==**


例：
![](20270101_144811.jpg)






### 基本信息查询


#### 一、基础环境与身份权限查询
这类语句用于识别数据库指纹（判断是否存在已知 CVE 漏洞）以及评估当前连接账号的权限边界。

例：
```
-- 1. 查询数据库版本、编译环境及底层操作系统架构
SELECT version();

-- 2. 查询当前连接的数据库名称
SELECT current_database();

-- 3. 查询当前执行上下文的用户与原始登录会话用户
SELECT current_user;      -- 当前有效权限角色（受 SET ROLE 或 SECURITY DEFINER 影响）
SELECT session_user;      -- 最初建立连接时的认证用户

-- 4. 检查当前账号是否为超级用户（返回 'on' 表示拥有最高权限，安全风险极高）
SELECT current_setting('is_superuser');

-- 5. 查询服务端与客户端的 IP 及端口信息
SELECT inet_server_addr(), inet_server_port();
SELECT inet_client_addr(), inet_client_port();

-- 6. 查询数据存储目录路径（通常需要超级用户或特定监控角色权限）
SELECT current_setting('data_directory');
```

>注：**安全关注点**：在 PostgreSQL 中，如果 Web 应用连接账号具备超级用户（`Superuser`）或 `pg_execute_server_program` 权限，SQL 注入漏洞极易通过 `COPY ... TO PROGRAM` 直接升级为操作系统命令执行。



例：


![](20270101_145452.jpg)





#### 二、库、模式与表结构查询（元数据枚举）

PostgreSQL 提供两套主要的元数据查询途径：遵循 SQL 标准的 `information_schema` 视图，以及 PostgreSQL 原生的 `pg_catalog` 系统目录（如 `pg_database`、`pg_tables`）。


1. 查询所有数据库
例：
```
-- 列出所有非模板数据库（排除 template0 和 template1）
SELECT datname FROM pg_database WHERE datistemplate = false;
```


2. 查询当前数据库中的所有 Schema（模式）
例：
```
-- 方式一：通过标准视图 information_schema
SELECT schema_name FROM information_schema.schemata;

-- 方式二：通过原生系统目录 pg_namespace（过滤系统内置模式）
SELECT nspname FROM pg_namespace 
WHERE nspname NOT LIKE 'pg_%' AND nspname != 'information_schema';
```




3. 查询指定 Schema 下的所有表名

业务表默认存放在 `public` 模式中，部分架构会使用自定义 Schema。

例：
```
-- 方式一：使用 information_schema（最常见于自动化扫描工具）
SELECT table_name 
FROM information_schema.tables 
WHERE table_schema = 'public';

-- 方式二：使用原生视图 pg_tables（语句更简短，常被用来绕过简单的关键字过滤）
SELECT tablename 
FROM pg_tables 
WHERE schemaname = 'public';
```




4. 查询指定表的字段（列）信息

例：
```
-- 方式一：使用 information_schema 查询字段名及数据类型
SELECT column_name, data_type 
FROM information_schema.columns 
WHERE table_schema = 'public' AND table_name = 'users';

-- 方式二：使用原生系统表 pg_attribute 与 pg_class 关联查询（过滤系统隐藏列与已删除列）
SELECT a.attname AS column_name
FROM pg_attribute a
JOIN pg_class c ON a.attrelid = c.oid
WHERE c.relname = 'users' 
  AND a.attnum > 0 
  AND NOT a.attisdropped;
```



![](20270101_153349.jpg)








#### 三、角色权限、扩展与会话审计查询

这类查询常用于安全基线核查，确认是否存在过度授权、危险插件或异常活跃连接。


例：
```
-- 1. 查询所有数据库角色及其关键高危权限标志
SELECT rolname, rolsuper, rolcreaterole, rolcreatedb, rolcanlogin 
FROM pg_roles;

-- 2. 查看当前用户对各业务表的具体操作权限
SELECT table_schema, table_name, privilege_type 
FROM information_schema.role_table_grants 
WHERE grantee = current_user;

-- 3. 查看已安装的数据库扩展（如 dblink、file_fdw 等可能扩大攻击面的扩展）
SELECT extname, extversion FROM pg_extension;

-- 4. 查看当前活跃会话及正在执行的 SQL（非超级用户通常只能看到自己的查询详情）
SELECT pid, usename, datname, client_addr, state, query 
FROM pg_stat_activity;
```



![](20270101_150715.jpg)








### 常用函数与使用

#### 一、字符串处理与数据聚合函数

这类函数常用于数据提取、盲注逐字符探测以及在不使用单引号的情况下构造字符。

例：
```
-- 1. 字符串拼接（标准拼接符为 ||，也支持 concat / concat_ws）
SELECT 'user:' || current_user;
SELECT concat_ws(':', usename, usesysid) FROM pg_user;

-- 2. 多行结果聚合为单行（类似 MySQL 的 group_concat，注意字段需为文本类型或强转）
SELECT string_agg(tablename, ',') FROM pg_tables WHERE schemaname = 'public';

-- 3. 字符串截取与长度计算
SELECT length(current_database());
SELECT substr(current_user, 1, 1);
-- 无逗号写法（常用于绕过对逗号的过滤）
SELECT substring(current_user FROM 1 FOR 1);

-- 4. ASCII 转换（盲注核心及无引号字符构造）
SELECT ascii('a');                          -- 返回 97
SELECT chr(97) || chr(100) || chr(109);     -- 返回 'adm'

-- 5. 编码与解码（支持 hex、base64、escape）
SELECT encode('postgres'::bytea, 'hex');
SELECT convert_from(decode('706f737467726573', 'hex'), 'UTF8');
```


![](20270101_152331.jpg)







#### 二、报错注入与盲注常用函数

PostgreSQL 没有 MySQL 中的 `updatexml()`、`extractvalue()` 或 `IF()` 函数，因此报错与盲注依赖截然不同的原生机制。


##### 1. 报错注入：利用强类型转换冲突

PostgreSQL 对数据类型检查极为严格，将非数字字符串强制转换为整数（`INT`）或数值（`NUMERIC`）时，引擎会直接抛出包含原始字符串内容的报错信息。

例：
```
-- 方式一：标准 CAST 强转
SELECT CAST((SELECT version()) AS INT);

-- 方式二：PostgreSQL 特有的 :: 强转运算符（语法更隐蔽，常用于绕过关键字检测）
SELECT (SELECT current_user)::int;

-- 方式三：结合除零错误触发报错（常用于条件判断）
SELECT 1 / (CASE WHEN (SELECT current_user) = 'postgres' THEN 0 ELSE 1 END);
```



##### 2. 布尔盲注：条件表达式

PostgreSQL 使用标准的 `CASE WHEN` 替代 MySQL 的 `IF()`：

例：
```
SELECT CASE 
         WHEN ascii(substring(current_user FROM 1 FOR 1)) = 112 THEN 1 
         ELSE 0 
       END;
```





##### 3. 时间盲注：延时函数与重负载替代

例：
```
-- 1. 标准延时函数（参数单位为秒，支持小数）
SELECT pg_sleep(5);
SELECT pg_sleep_for('5 seconds');

-- 2. 结合布尔条件触发延时
SELECT CASE WHEN (1=1) THEN pg_sleep(5) ELSE pg_sleep(0) END;

-- 3. 重负载计算替代（当 WAF 拦截 pg_sleep 关键字时，通过大数据量循环制造响应延迟）
SELECT count(*) FROM generate_series(1, 5000000) AS x;
```




#### 三、高危文件读写与系统交互函数（重点审计面）

以下函数属于 PostgreSQL 的高危敏感能力。在安全运维中，一旦发现普通业务查询或日志中出现这些调用，基本可判定为高危入侵尝试或权限配置严重失当。

|**功能类别**|**核心函数 / 语句**|**所需权限（PostgreSQL 11 及以上）**|**安全风险说明**|
|---|---|---|---|
|**读取文件与目录**|`pg_read_file()`、`pg_read_binary_file()`、`pg_ls_dir()`|`SUPERUSER` 或 `pg_read_server_files` 角色|可读取服务器配置文件（如 `pg_hba.conf`、系统密钥等）|
|**大对象读写**|`lo_import()`、`lo_export()`、`lo_get()`|`SUPERUSER` 或对应服务端文件读写角色|支持二进制文件的导入导出，历史上常被用于落地恶意文件|
|**数据导入导出**|`COPY table FROM '/path'` / `COPY ... TO '/path'`|`SUPERUSER` 或 `pg_read/write_server_files`|可读写数据库服务器本地文件系统|
|**系统命令执行**|`COPY table FROM PROGRAM 'cmd'`|`SUPERUSER` 或 `pg_execute_server_program` 角色|直接在操作系统层以 `postgres` 进程身份执行命令|
|**外部网络连接**|`dblink()` / `dblink_connect()`（需启用 `dblink` 扩展）|扩展执行权限（取决于配置）|可用于内网探测或数据外带（OOB）|



例：
![](20270101_153921.jpg)










































































































