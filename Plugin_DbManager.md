# 基本介绍
- 实现数据库的管理功能
- 功能入口`ShellManager`->`右键菜单`->`DbManager`

# 基本操作
- 使用方法类似于SqlServer-Gui管理器

## 查看数据库
- 双击左侧`(local)`，显示当前权限下的所有数据库

## 查看表
- 双击左侧某个数据库，显示当前权限下的该数据库的所有表

## 查看字段名
- 双击左侧某个表，显示当前权限下的该表中的所有字段
- 包括字段名和字段类型

## 查询语句
- 在右上方填入Sql语句，在下拉列表中选择数据库名，点击`Execute`执行
- 运行结果显示在右下方，通过`右键`->`SaveAs .csv`保存结果到CSV文本中

# 目前支持的数据库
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