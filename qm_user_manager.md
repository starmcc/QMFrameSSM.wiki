# QM用户管理器

## 介绍

QM用户管理器是框架中自带封装的一套对用户信息储存、用户权限授权、用户操作日志的集成。

主要依赖拦截器、注解、AOP。

并且自带3张系统内置默认表。

QmUserMapnager是该管理器的核心类，以此展开的业务，数据持久，实体等无需关心，只需调用QmUserMapnager中的方法即可。

## 使用方法

### 创建管理器依赖的默认表

> 在sql文件夹中可以找到该sql脚本运行即可。

### 注入bean

```Java
@Resource
QmUserMapnager qmUserMapnager;
```

**在需要调用的控制器Controller注入即可调用**

### 注意事项

在使用用户管理器必须使用管理器提供的登录方法（`login`），之后可以在需要的时候调用`getQmbject`获取登陆的用户对象。

需要注意的是，在修改用户信息的操作如（修改，删除），需要调用`setQmbject`来进行更新缓存中的用户对象。

## 功能API

### 登录

```Java
login(Object bean, String userName, String password);
```

> 该方法是用户管理器的登录入口.

- bean

  > 用户对象

- userName

  > 用户登录名

- password

  > 用户密码



### Qmbject内置对象

该对象相当于用户登录对象，对象中有两个字段。

`bean`用户对象

`QmRole`用户角色Qm对象

对应该对象的有`getQmbject`和`setQmbject`方法。

可以在用户登录期间获取用户信息或者修改缓存中的用户信息。

***注意：***

`setQmbject`方法有点特别，他也会根据`QmRole`中的`roleId`更新用户的角色信息。

如果你不想更新它，QmRole对象必须为空。



### 退出登录/注销

```Java
exit();
```

> 该方法会直接将目前请求的登录用户清除。



### 角色表数据操作

内置的QmRole表提供增删改查操作。

```
addTableRole
```

```
delTableRole
```

```
changeTableRole
```

```
getTableRoleList
```



### 获取权限表所有信息

```
getPower
```

### 获取当前在线用户列表集合

```
getApplicationQmUser
```



