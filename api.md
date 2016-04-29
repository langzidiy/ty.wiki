---
layout: page
title: 首页
permalink: /index.html
---

tueasy-service API 文档
==================

> P.S. 带*项目为未确定项目

数据格式
------

- RESTful Web Service
- 数据格式为JSON

验证方式
------

[Basic Auth](https://en.wikipedia.org/wiki/Basic_access_authentication)

使用`Authorization`请求头附带Base64编码的`用户名:密码`的字符串在所有需要鉴权的接口


目录
------

###[用户接口](users.html)

|        接口名         | HTTP方法  |  权限   |                                URL                                | 完成状态 | 维护人  |
| -------------------- | -------- | ------ | ----------------------------------------------------------------- | ------ |------  |
| 用户登录               | POST     | anyone | [/users/credentials](users.html#users-credentials)                |   n    | hhq    |
| 添加用户               | POST     | admin  | [/users](users.html#users-add)                                    |   n    | hhq    |
| 获取用户               | GET      | admin  | [/users](users.html#users-get)                                    |   n    | hhq    |
| 删除用户               | DELETE   | admin  | [/users/:user_id](users.html#users-delete)                        |   n    | hhq    |


###[应用接口](apps.html)

|        接口名         | HTTP方法  |  权限   |                                URL                                |完成状态 | 维护人  |
| -------------------- | -------- | ------ | ----------------------------------------------------------------- |------ |------  |
| 添加应用               | POST     | admin  | [/apps]()                                                           |   n   | hhq    |
| 获取应用列表            | GET      | user   | [/apps]                                                           |   n   | hhq    |
| 获取应用               | GET      | user   | [/apps/:id]                                                       |   n   | hhq    |
| 更新应用               | PUT      | admin  | [/apps/:id]                                                       |   n   | hhq    |
| 删除应用               | DELETE   | admin  | [/apps/:id]                                                       |   n   | hhq    |
| 添加资源               | POST     | admin  | [/assets]                                                         |   n   | hhq    |
| 添加资源               | DELETE   | admin  | [/assets/:id]                                                     |   n   | hhq    |


###[数据源接口](data.html)

|        接口名         | HTTP方法  |  权限   |                                URL                                |完成状态 | 维护人  |
| -------------------- | -------- | ------ | ----------------------------------------------------------------- |------ |------  |
| 添加数据库链接          | POST     | user   | [/connects]                                                       |   n   | hhq    |
| 获取数据库链接列表       | GET      | user   | [/connects]                                                       |   n   | hhq    |
| 获取数据库链接          | GET      | user   | [/connects/:id]                                                   |   n   | hhq    |
| 更新数据库链接          | PUT      | user   | [/connects/:id]                                                   |   n   | hhq    |
| 删除数据库链接          | DELETE   | user   | [/connects/:id]                                                   |   n   | hhq    |
| 添加数据视图            | POST     | user   | [/views]                                                          |   n   | hhq    |
| 获取数据视图列表         | GET      | user   | [/views]                                                          |   n   | hhq    |
| 获取数据视图            | GET      | user   | [/views/:id]                                                      |   n   | hhq    |
| 获取数据视图            | PUT      | user   | [/views/:id]                                                      |   n   | hhq    |
| 获取数据视图            | DELETE   | user   | [/views/:id]                                                      |   n   | hhq    |
| 获取数据视图数据         | GET      | user   | [/views/:id/json]                                                 |   n   | hhq    |














