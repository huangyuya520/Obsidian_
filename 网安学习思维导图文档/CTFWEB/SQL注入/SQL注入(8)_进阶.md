
# SQL注入getshell关键配置项


## 配置项1：使用文件进行读取
攻击者必须依赖特定的数据库配置与权限，才能利用 SQL 语句读取服务器本地文件；同样，防护者只要切断这些配置条件，就能大幅压缩注入漏洞的危害边界。




### 1. “文件读取”是 GetShell 的关键环节
向服务器写入 ==WebShell==（如通过 `INTO OUTFILE`）通常面临一个硬性前提：==**必须知道网站的可写绝对路径**==。文件读取能力主要在以下两个场景中打通 GetShell 链路：

- **定位网站绝对路径：** 通过读取 Web 中间件配置文件（如 Nginx 的 `/etc/nginx/nginx.conf`、Apache 的 `httpd.conf` 或 `vhosts.conf`），直接获取网站根目录（例如 `/var/www/html`）及解析规则。
    
- **窃取敏感凭证与源码：** 读取应用配置文件（如 `config.php`、`.env`）、系统文件（如 `/etc/passwd`、`/proc/self/environ`）或后台源码，从中发现数据库高权限账号、后台路径、上传点漏洞或密钥，实现间接 GetShell。


例如，在典型排查场景中，若数据库配置存在缺陷，攻击者只需通过注入点调用 `LOAD_FILE('/etc/nginx/sites-enabled/default')`，就能在页面回显中看到 `root /var/www/app/public;`，从而解决“找不到写入目录”的障碍。




### 2. MySQL 中“文件读取”的核心配置与条件
MySQL 中实现服务器端文件读取主要依赖 **`LOAD_FILE()`** 函数（以及将数据导入表中的 **`LOAD DATA INFILE`** 语句）。能否成功读取，受以下四层配置和权限共同制约：



#### ==1. 最核心参数：`secure_file_priv`==

该系统变量直接决定了 MySQL 允许执行文件导入（读取）和导出（写入）的路径范围，是防护审计的第一检查项。

|**secure_file_priv 取值**|**允许的文件操作范围**|**安全风险等级**|
|---|---|---|
|**`NULL`**|完全禁止通过 SQL 进行服务器文件的读取与写入|**安全（推荐配置）**|
|**`/var/lib/mysql-files/`**（指定目录）|仅允许在该指定目录及其子目录下读取或写入文件|**较低**（无法跨目录读系统配置或写 Web 目录）|
|**`""`**（空字符串）|**不做任何路径限制**，可读取数据库进程有权访问的任意文件|**极高危**|

**查看当前配置：**

```
SHOW GLOBAL VARIABLES LIKE 'secure_file_priv';
```


- **关键特性：** `secure_file_priv` 是**只读全局变量**，无法在数据库运行时通过 `SET GLOBAL` 动态修改，必须修改配置文件（Linux 为 `my.cnf`，Windows 为 `my.ini`）并重启 MySQL 服务才能生效。




### 2. 数据库账号权限：`FILE` 权限

即便 `secure_file_priv` 为空，当前执行 SQL 的数据库用户也必须拥有全局的 **`FILE`** 权限。

- `root` 账号默认具备此权限。
    
- 检查账号权限分配：

```
SELECT user, host, File_priv FROM mysql.user;
```












例：

![](20261231_183921.jpg)

























































































































