# 通用QmService API文档

## **INSERT**

```java
接口：add
方法：int add(T entity);
说明：保存一个实体,null的属性不会保存,会使用数据库默认值
```

```java
接口：add
方法：int add(List<T> entityList);
说明：保存一个实体,null的属性不会保存,会使用数据库默认值
```

## **UPDATE**

```java
 接口：change
 方法：int change(T entity);
 说明：更新一个实体,根据主键更新属性不为null的值
```

## **DELETE**

```java
接口：del
方法：int del(T entity);
说明：根据实体属性作为条件进行删除,查询条件使用等号
```

```java
接口：del
方法：int del(List<T> entityList);
说明：根据实体属性作为条件进行<批量>删除,查询条件使用等号
```

## **SELECT**

```java
接口：getList
方法：List<T> getList(T entity);
说明：根据实体中的属性值进行查询,查询条件使用等号,返回多条记录
```

```java
接口：getOne
方法：T getOne(T entity);
说明：根据实体中的属性值进行查询,查询条件使用等号,返回一条记录
```

```java
接口：getCount
方法：int getCount(T entity);
说明：根据实体中的属性查询总数,查询条件使用等号
```
