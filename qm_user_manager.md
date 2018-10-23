# QM用户权限管理器

## 介绍

QM用户管理器是框架中自带封装的一套对用户信息储存、用户权限授权、用户操作日志的集成。

主要依赖拦截器、注解、AOP。

并且自带3张系统内置默认表。

它的实现已经完全融入框架之中，使用起来方便快捷。

QmUserManager是该管理器的核心类。



## 功能简介

- 用户登录托管

	> 提供`login`方法，一行代码即可完成登录操作。

- 用户权限托管

	> 方法加上定义的`QmUserManagerAPI`注解，配置即可。

- 操作日志托管

	> 无需每个方法每个类进行导入log4j日志进行打印，
	> 管理器监测controller中的每个方法进入和退出，记录一切详细可查阅的信息到数据库中。

- 角色、权限自定义设置

	> 角色、权限、日志都可以自定义设置。并且提供了方法进行请求操作。

## 使用方法

### 导入权限/角色/日志表

> 在`sql`文件夹中可以找到`QmUserManager`的`qm_power` `qm_role` `qm_logger`的SQL文件执行。

### 注入QmUserMapnager

```Java
@Resource
QmUserMapnager qmUserMapnager;
```

**在需要调用的控制器Controller注入即可调用**

### 注意事项

在使用用户管理器必须使用管理器提供的登录方法（`login`）。

随后可以在需要的时候调用`getQmbject`获取登陆的用户对象。

**注意事项：**

在修改用户信息的操作如（修改，删除）等...

需调用`updateQmbject`来进行更新缓存中的用户对象。

## 内置Qmbject对象

该对象相当于用户登录对象，对象中有两个属性。

`bean`用户对象

`QmRole`用户角色对象

对应的对象的有`getter`和`setting`方法。

可以在用户登录期间获取用户信息或者修改缓存中的用户信息和角色权限信息。

**注意：**

`setQmbject`方法有点特别，他也会根据`QmRole`中的`roleId`更新用户的角色信息。

如果你不想更新它，QmRole对象必须为空。

## 功能API

### 授权访问

- 登录

    ```Java
    login(Class<T> clamm, String userName, String password);
    ```

    > 该方法是用户管理器的登录入口.

    - clamm

      > 用户实体类的class

    - userName

      > 用户登录名

    - password

      > 用户密码



- 退出登录/注销

    ```Java
    exit();
    ```

	> 该方法会直接将目前请求的登录用户清除。

- 获取当前在线用户列表集合

    ```
    getApplicationLoginList
    ```

### 角色表数据操作

内置的QmRole表提供增删改查操作。

```java
public boolean addTableRole(QmRole qmRole)
```

```java
public boolean delTableRole(Integer roleId)
```

```java
public boolean changeTableRole(QmRole qmRole)
```

```java
public List<QmRole> getTableRoleList(QmRole qmRole)
```



### 权限表数据操作

- 获取所有权限数据
    ```java
    public List<QmPower> getAllPowers()
    ```
	> 该方法会获取所有权限的数据（自动进行缓存）

- 获取角色权限
    ```java
    public List<QmPower> getRolePower(QmRole qmRole)
    ```
- 设置角色权限
	```java
	public boolean settingRolePower(QmRole qmRole,Integer[] powerIds) 
	```
	> qmRole 角色对象，请根据实际条件赋值，让我们能检索到它，否则是false。
	> powerIds 权限数组，方法会直接根据参数提供的数组对角色权限进行直接替换。


### 日志表数据操作
- 手动添加日志
	```java
	public boolean addManagerLogger(QmLogger qmLogger)
	```
- 删除日志
	```java
	public boolean delManagerLogger(Integer[] logIds)
	```

- 日志检索
  ```java
  public List<QmLogger> getManagerLogger(QmLogger qmLogger)
  ```
    > * 该方法提供较为全面的搜索功能
    > * 实体类中只有logId是绝对相等的判断
    > * 其余字段均为模糊搜索
    > * 时间搜索时,会检索出设置时间之后的所有日志



## 该管理器详细配置请看`配置篇`