# QM-Frame-SSM框架介绍

## 准备工作

### 需具备技能点

1. MyBatis
2. Spring+SpingMVC
3. Maven
4. 其他..

### 框架封装相关技术

1. 框架使用Spring + SpringMVC + MyBatis + Maven + Redis

2. MyBatis通用封装

   > https://mapperhelper.github.io/docs/

3. Service通用封装

4. 打印Controller控制器进入退出日志

5. Redis集成Jedis操作工具

6. Maven项目管理

7. 双向传递数据加密环境

8.  微信公众号授权

### 框架目录

#### 框架源码集成在frame包

#### 开发目录（code）

- dao（数据持久层）
- entity（实体类）
- service（业务层）
- controller（控制层）

> 上面所示的目录均为规范而定，也是俗称约定的三层架构规范。

> Spring、Spring MVC、Mybatis配置文件目录

```XML
ApplicationContext.xml
MyBatis-config.xml
SpringMVC-Servlet.xml
```

> 全局配置文件

```properties
base.properties
log4j.properties
qm-frame.properties
```

# 关于作者

## **小生不才,黄阶初级,跪求各路大仙路过指点迷津**
## **浅梦在此感谢各位的Star,QQ:1140526018**
### 一个纯粹的Java农民