
一、开发注意事项

1）git 排除本地配置文件，临时文件，避免干扰

编辑 .git/info/exclude 添加本地忽略

_runtime/
.buildpath
.project
.settings/
web.config

2）安装数据库

install\ThinkSNS.sql

3）配置本地数据库

见配置文件 /config/config.inc.php

4）数据变动SQL

所有数据库变动，保存一个单独 SQL 文件，放入 install 目录，以 .sql 结尾

5）代码规范

多写备注，多记日志

6) 调试

使用 thinkphp 的 dump 函数, 打印数据
