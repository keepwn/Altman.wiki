# 基本介绍
实现数据库的管理功能

# 基本操作
- 支持数据库管理，功能入口：`ShellManager`->`右键菜单`->`DbManager`
- 使用方法类似于SqlServer-Gui管理器
- 双击左侧`(local)`，可查看所有数据库
- 双击左侧数据库名，可查看该数据库的所有表
- 双击左侧表名，可查看该表的所有字段名
- 运行查询语句，在右侧填入Sql语句，在下拉列表中选择数据库名，点击`Execute`执行
- 运行结果显示在左侧下方，通过`右键`->`SaveAs .csv`保存结果到CSV文本中

# 目前的支持程度
- asp
  - [x] access
  - [x] mssql
- aspx
  - [x] access_oledb
  - [x] mssql_oledb
  - [ ] mysql
  - [ ] oracle
- php
  - [x] mysql
  - [x] mssql_sqlsrv
  - [ ] oracle
- jsp
  - [ ] oracle