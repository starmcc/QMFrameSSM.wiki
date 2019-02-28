# 配置文件说明

> 配置文件作用于配置项目基础设置。框架中已定义好配置文件的名称，请勿更改配置文件名称。

## Spring-SpringMVC-Mybatis

> 三个配置文件均在`resources`-`spring`目录中。

## 框架配置文件

### 数据源 `base.properties`

```properties
# 系统全局配置文件(请勿更改文件名和配置key名,否则会造成意外伤亡事故)
#※※※※※※※※※dataSorce配置※※※※※※※※※
# 数据库驱动
base.driverClassName:com.mysql.jdbc.Driver
# 数据库地址
base.url:jdbc:mysql://127.0.0.1:3306/test2?useUnicode=true&characterEncoding=utf-8
# 用户名
base.username:root
# 密码
base.password:123
# 最大连接数量
base.maxActive:100
# 初始化连接
base.initialSize:10
# 超时等待时间以毫秒为单位 1000等于60秒
base.maxWait:60000
# 最小空闲连接
base.minIdle:10
# 最大空闲连接
base.maxIdle:15
# 连接被泄露时是否打印
base.logAbandoned:true
# 是否自动回收超时连接
base.removeAbandoned:true
# 超时时间(以秒数为单位)
base.removeAbandonedTimeout:10
# 在空闲连接回收器线程运行期间休眠的时间值,以毫秒为单位
base.timeBetweenEvictionRunsMillis:120000
# 在每次空闲连接回收器线程(如果有)运行时检查的连接数量
base.numTestsPerEvictionRun:3
# 1000 * 60 * 30  连接在池中保持空闲而不被空闲连接回收器线程
base.minEvictableIdleTimeMillis:600000
# 验证连接是否可用，使用的SQL语句 SELECT 1 FROM DUAL
base.validationQuery:SELECT 1
# 定时对线程池中的链接进行validateObject校验，对无效的链接进行关闭
base.testWhileIdle:true
# 指定在从连接池中拿连接时，要检查连接是否有效，若无效会将连接从连接池中移除掉
# (打开它会影响响应速度,考虑使用)
base.testOnBorrow:false

#※※※※※※※※※Redis配置※※※※※※※※※
# 如果不设置也可以直接使用RedisUtils 并使用下面是默认值。
# 服务器地址
redis.url=127.0.0.1
# 端口号
redis.port=6379
# 密码
redis.password=
# 最大连接数
redis.maxActive=1024
# 设置最大空闲数
redis.maxIdle=200
# 最大连接时间
redis.maxWait=10000
# 超时时间
redis.timeOut=10000
# 在borrow一个事例时是否提前进行validate操作
redis.borrow=true
```

### Qm框架封装配置文件 `qm-frame.properties`

> 对应版本：V1.0.1以上

```properties
#※※※ QM框架设置 ※※※
#※※※※※※※※※请求数据以body传递设置※※※※※※※※※
# 请求数据时，根据该key名解析数据(rest风格)
request.body.key=value
# 返回数据时，使用的最外层key名(rest风格)
response.body.key=value
#特殊请求不进行解析(包括版本控制和解析json等)
#该配置主要排除第三方API调用接口时特殊请求而框架自动解析json的问题
#适用于动态配置，例：/user/**
request.special.uri-[0]=
# 是否启用AES对称加密传输
aes.body.start=false
# AES 密钥
aes.body.key=asdhwioahiosadioawhdoiw
# AES 加密编码格式
aes.body.encoding=UTF-8
# AES 加密环绕次数
aes.body.number=2
#※※※※※※※※※日志记录※※※※※※※※※
controller.aop.extend.class=
```

### Log4J配置文件

```properties
# priority  :debug<info<warn<error  
#you cannot specify every priority with different file for log4j   
log4j.rootLogger=debug,stdout,info,debug,warn,error   

#调整Spring的日志输出级别
log4j.logger.org.springframework=ERROR
#console 控制台输出 
log4j.appender.stdout=org.apache.log4j.ConsoleAppender   
log4j.appender.stdout.layout=org.apache.log4j.PatternLayout   
log4j.appender.stdout.layout.ConversionPattern=[%d{yyyy-MM-dd HH:mm:ss a}]:%p %l%m%n  

#下列所有配置为输出到tomcat目录下的logs里的demo文件夹
#info log
log4j.logger.info=info  
log4j.appender.info=org.apache.log4j.DailyRollingFileAppender   
log4j.appender.info.DatePattern='_'yyyy-MM-dd'.log'  
log4j.appender.info.File=${catalina.home}/logs/qmframe/info.log
log4j.appender.info.Append=true  
log4j.appender.info.Threshold=INFO  
log4j.appender.info.layout=org.apache.log4j.PatternLayout   
log4j.appender.info.layout.ConversionPattern=%d{yyyy-MM-dd HH:mm:ss a} [Thread: %t][ Class:%c >> Method: %l ]%n%p:%m%n  
#debug log  
log4j.logger.debug=debug  
log4j.appender.debug=org.apache.log4j.DailyRollingFileAppender   
log4j.appender.debug.DatePattern='_'yyyy-MM-dd'.log'  
log4j.appender.debug.File=${catalina.home}/logs/qmframe/debug.log
log4j.appender.debug.Append=true  
log4j.appender.debug.Threshold=DEBUG  
log4j.appender.debug.layout=org.apache.log4j.PatternLayout   
log4j.appender.debug.layout.ConversionPattern=%d{yyyy-MM-dd HH:mm:ss a} [Thread: %t][ Class:%c >> Method: %l ]%n%p:%m%n  
#warn log  
log4j.logger.warn=warn  
log4j.appender.warn=org.apache.log4j.DailyRollingFileAppender   
log4j.appender.warn.DatePattern='_'yyyy-MM-dd'.log'  
log4j.appender.warn.File=${catalina.home}/logs/qmframe/warn.log
log4j.appender.warn.Append=true  
log4j.appender.warn.Threshold=WARN  
log4j.appender.warn.layout=org.apache.log4j.PatternLayout   
log4j.appender.warn.layout.ConversionPattern=%d{yyyy-MM-dd HH:mm:ss a} [Thread: %t][ Class:%c >> Method: %l ]%n%p:%m%n  
#error  
log4j.logger.error=error  
log4j.appender.error = org.apache.log4j.DailyRollingFileAppender  
log4j.appender.error.DatePattern='_'yyyy-MM-dd'.log'  
log4j.appender.error.File = ${catalina.home}/logs/qmframe/error.log
log4j.appender.error.Append = true  
log4j.appender.error.Threshold = ERROR   
log4j.appender.error.layout = org.apache.log4j.PatternLayout  
log4j.appender.error.layout.ConversionPattern = %d{yyyy-MM-dd HH:mm:ss a} [Thread: %t][ Class:%c >> Method: %l ]%n%p:%m%n  
```