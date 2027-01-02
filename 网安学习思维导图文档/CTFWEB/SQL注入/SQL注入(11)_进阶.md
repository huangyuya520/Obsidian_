
# PostgreSQL RCE手法


## 手法一：CVE-2019-9193高权限命令执行
**CVE-2019-9193** 通常被称为 PostgreSQL 的“已认证远程命令执行（RCE）漏洞”，其本质是滥用 PostgreSQL 自 9.3 版本引入的内置功能 **`COPY ... FROM/TO PROGRAM`**。在拥有数据库超级用户（`SUPERUSER`）权限或被授予内置高危角色 `pg_execute_server_program` 的前提下，攻击者可以直接在数据库服务器操作系统上以 PostgreSQL 服务进程账户的身份执行任意系统命令。


>注：需要特别注意的是，**PostgreSQL 官方明确认定这不是安全漏洞，而是一项按预期设计的功能**。但在 Web 安全与 SQL 注入防护视角下，一旦高权限数据库账号凭证泄露，或者应用存在支持执行多语句（堆叠查询）的高权限 SQL 注入，它就会成为从“数据库层失陷”迈向“服务器操作系统 GetShell”最直接的路径之一。


例：
![](20270102_124954.jpg)





### 技术原理与机制

#### 1. 语法与功能来源

PostgreSQL **9.3.0** 新增了将 `COPY` 命令与外部程序管道对接的能力，原本用于 DBA 在服务端直接做数据压缩、格式转换或拉取外部数据源，省去中转临时文件。官方标准语法如下：

例：
```
-- 将外部程序的标准输出读入数据库表
COPY table_name [ ( column_name [, ...] ) ] FROM PROGRAM 'command' [ ... ];

-- 将表或查询结果通过管道送入外部程序的标准输入
COPY { table_name [ ( column_name [, ...] ) ] | ( query ) } TO PROGRAM 'command' [ ... ];
```


- **服务端执行 vs 客户端执行**：SQL 语句中的 `COPY ... PROGRAM` 始终在**数据库服务器本机**执行，调用方是运行 PostgreSQL 服务的操作系统用户（Linux 下通常为 `postgres`）。这与 `psql` 客户端工具中的 `\copy ... PROGRAM` 元命令不同——后者在客户端本机执行。
    
- **非零退出码约束**：外部命令如果以非零状态码退出，该 `COPY` 语句会报错中止。



#### 2. 权限门槛

- ==**PostgreSQL 9.3 – 10.x**==：仅限 **`SUPERUSER`** 执行 `COPY ... PROGRAM`。
    
- ==**PostgreSQL 11.2 及以上**==：官方新增了三个预定义高危角色——`pg_read_server_files`、`pg_write_server_files` 和 **`pg_execute_server_program`**。管理员可以将 `pg_execute_server_program` 授予非超级用户，使其无需完整的 `SUPERUSER` 权限即可通过 `COPY ... PROGRAM` 运行服务端程序。




#### 3. 典型验证方式
见两种触发形态，防御者需要同时关注：

例：
```
-- 形态 A：FROM PROGRAM（常用于带回显读取命令输出，需要建表承接结果）
CREATE TABLE cmd_exec(cmd_output text);
COPY cmd_exec FROM PROGRAM 'id';
SELECT * FROM cmd_exec;
DROP TABLE cmd_exec;

-- 形态 B：TO PROGRAM（无需建表，直接触发命令执行，常用于盲执行或外带）
COPY (SELECT '') TO PROGRAM 'whoami';
```


>安全规则不能只盯着 `CREATE TABLE` 或 `COPY ... FROM PROGRAM`——`COPY ... TO PROGRAM` 同样能直接拉起系统命令


例：
![](20270102_125400.jpg)









## 手法二：UDF命令执行




































































































































































































