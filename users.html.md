---
layout: page
title: 用户
permalink: /users.html
---

用户接口
========
|        接口名         | HTTP方法  |  权限   |                                URL                                | 完成状态 | 维护人  |
| -------------------- | -------- | ------ | ----------------------------------------------------------------- | ------ |------  |
| 用户登录               | POST     | anyone | [/users/credentials](users.html#users-credentials)                |   n    | hhq    |
| 添加用户               | POST     | admin  | [/users](users.html#users-add)                                    |   n    | hhq    |
| 获取用户               | GET      | admin  | [/users](users.html#users-get)                                    |   n    | hhq    |
| 删除用户               | DELETE   | admin  | [/users/:user_id](users.html#users-delete)                        |   n    | hhq    |

<a name="users-check-credentials"></a>

用户登录
-------

> 用于用户登录

#####URL

    POST /users/credentials

#####参数列表

|  参数名    | 必要 |  类型  | 长度 |  描述  |
| -------- | ---- | ------ | ---- | ------ |
| username | true | string | 4~60 | 用户名 |
| password | true | string | 4~60 | 密码   |

#####返回值

    {
        "code" : 0,
        "msg" : "success"
         "result":{"id":1,"username":"xxx","password":"xxx","nickname":"xxx"}
    }

#####返回字段说明

| 字段名  |  类型   |          描述          |
| ------ | ------ | --------------------- |
| code   | int    | 响应代码                |
| msg    | string | 响应消息                |
| result | json   | 用户json               |


#####备注
返回用户密码为动态密码，用于Authorization


添加用户
-------

> 用于添加用户

#####URL

    POST /users

#####参数列表

|  参数名    | 必要 |  类型   | 长度 |  描述  |
| -------- | ---- | ------ | ---- | ------ |
| username | true | string | 4~60 | 用户名 |
| password | true | string | 4~60 | 密码   |
| nickname | true | string | 4~60 | 昵称   |
| role     | true |  enum  |      | 角色   |


#####返回值

    {
        "code" : 0,
        "msg" : "success",
        "result":{"id":1,"username":"xxx","password":"xxx","nickname":"xxx"}
    }

#####返回字段说明

| 字段名  |  类型   |          描述          |
| ------ | ------ | --------------------- |
| code   | int    | 响应代码                |
| msg    | string | 响应消息                |
| result | json   | 添加成功的用户json       |


#####备注
role：USER, ADMIN, ROOT

获取用户列表
-------

> 用于获取用户列表

#####URL

    GET /users

#####参数列表

|  参数名    |  必要   |  类型   | 长度  |  描述   |
| --------  | ----   | ------ | ---- | ------ |
| page      | false  | int    | 4~60 | 页码    |
| pager     | false  | int    | 4~60 | 页宽    |


#####返回值

    {
        "code" : 0,
        "msg" : "success"
        "result":[{"id":1,"username":"xxx","password":"xxx","nickname":"xxx"},{"id":1,"username":"xxx","password":"xxx","nickname":"xxx"}]
    }

#####返回字段说明

| 字段名  |  类型   |          描述          |
| ------ | ------ | --------------------- |
| code   | int    | 响应代码                |
| msg    | string | 响应消息                |
| result | array  | 用户json数组            |


#####备注
无


删除用户
-------

> 用于删除用户

#####URL

    DELETE /users/:user_id

#####参数列表

|  参数名    |  必要   |  类型   | 长度  |   描述       |
| --------  | ----   | ------ | ---- | ---------    |
| user_id   | true   | int    | 4~60 | 删除的用户id   |



#####返回值

    {
        "code" : 0,
        "msg" : "success"
        "result":[{"id":1,"username":"xxx","password":"xxx","nickname":"xxx"},{"id":1,"username":"xxx","password":"xxx","nickname":"xxx"}]
    }

#####返回字段说明

| 字段名  |  类型   |          描述          |
| ------ | ------ | --------------------- |
| code   | int    | 响应代码                |
| msg    | string | 响应消息                |
| result | json  | 已删除的用户json          |


#####备注
无

