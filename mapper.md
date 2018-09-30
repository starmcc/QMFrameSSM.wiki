# 通用Mapper API文档
> 框架中嵌套了Mybatis通用Mapper的方法，是官方提供的API。
> 如果QmService满足不了您的需要，可以直接在自己的Mapper接口中继承Mapper<T> 

## 调用方法和步骤

- 自己的Mapper继承Mapper<T>,T泛型必须指定一个实体类。
- 实体类必须符合泛型实体类的要求。
- 上述步骤完成后，可以直接在Service中注入自己的Mapper，调用下列官方提供的API。

## 基础接口

**SELECT**

```java
接口：SelectMapper<T>
方法：List<T> select(T record);
说明：根据实体中的属性值进行查询，查询条件使用等号
```

```java
接口：SelectByPrimaryKeyMapper<T>
方法：T selectByPrimaryKey(Object key);
说明：根据主键字段进行查询，方法参数必须包含完整的主键属性，查询条件使用等号
```

```java
接口：SelectAllMapper<T>
方法：List<T> selectAll();
说明：查询全部结果，select(null)方法能达到同样的效果
```

```java
接口：SelectOneMapper<T>
方法：T selectOne(T record);
说明：根据实体中的属性进行查询，只能有一个返回值，有多个结果是抛出异常，查询条件使用等号
```

```java
接口：SelectCountMapper<T>
方法：int selectCount(T record);
说明：根据实体中的属性查询总数，查询条件使用等号
```

**INSERT**

```java
接口：InsertMapper<T>
方法：int insert(T record);
说明：保存一个实体，null的属性也会保存，不会使用数据库默认值
```

```java
接口：InsertSelectiveMapper<T>
方法：int insertSelective(T record);
说明：保存一个实体，null的属性不会保存，会使用数据库默认值
```

**UPDATE**

```java
接口：UpdateByPrimaryKeyMapper<T>
方法：int updateByPrimaryKey(T record);
说明：根据主键更新实体全部字段，null值会被更新
```

```java
接口：UpdateByPrimaryKeySelectiveMapper<T>
方法：int updateByPrimaryKeySelective(T record);
说明：根据主键更新属性不为null的值
```

**DELETE**

```java
接口：DeleteMapper<T>
方法：int delete(T record);
说明：根据实体属性作为条件进行删除，查询条件使用等号
```

```java
接口：DeleteByPrimaryKeyMapper<T>
方法：int deleteByPrimaryKey(Object key);
说明：根据主键字段进行删除，方法参数必须包含完整的主键属性
```

## base 组合接口

```java
接口：BaseSelectMapper<T>
方法：包含上面Select的4个方法
```

```java
接口：BaseInsertMapper<T>
方法：包含上面Insert的2个方法
```

```java
接口：BaseUpdateMapper<T>
方法：包含上面Update的2个方法
```

```java
接口：BaseDeleteMapper<T>
方法：包含上面Delete的2个方法
```


## CRUD 组合接口
```java
接口：BaseMapper<T>
方法：继承了base组合接口中的4个组合接口，包含完整的CRUD方法
```

## RowBounds
> 默认为内存分页，可以配合PageHelper实现物理分页

```java
接口：SelectRowBoundsMapper<T>
方法：List<T> selectByRowBounds(T record, RowBounds rowBounds);
说明：根据实体属性和RowBounds进行分页查询
```

```java
接口：SelectByExampleRowBoundsMapper<T>
方法：List<T> selectByExampleAndRowBounds(Object example, RowBounds rowBounds);
说明：根据example条件和RowBounds进行分页查询
```

```java
接口：SelectByConditionRowBoundsMapper<T>
方法：List<T> selectByConditionAndRowBounds(Object condition, RowBounds rowBounds);
说明：根据example条件和RowBounds进行分页查询，该方法和selectByExampleAndRowBounds完全一样，只是名字改成了Condition
```


## RowBounds 组合接口
```java
接口：RowBoundsMapper<T>
方法：包含上面RowBounds中的前两个方法，不包含selectByConditionAndRowBounds
```


## special 特殊接口
> 这些接口针对部分数据库设计，不是所有数据库都支持

```java
接口：InsertListMapper<T>
方法：int insertList(List<T> recordList);
说明：批量插入，支持批量插入的数据库可以使用，例如MySQL,H2等，另外该接口限制实体包含id属性并且必须为自增列
```

```java
接口：InsertUseGeneratedKeysMapper<T>
方法：int insertUseGeneratedKeys(T record);
说明：插入数据，限制为实体包含id属性并且必须为自增列，实体配置的主键策略无效
```


## MySQL 专用
```java
接口：MySqlMapper<T>
继承方法：int insertList(List<T> recordList);
继承方法：int insertUseGeneratedKeys(T record);
说明：该接口不包含方法，继承了special中的InsertListMapper<T>和InsertUseGeneratedKeysMapper<T>
```


## SqlServer 专用
> 由于sqlserver中插入自增主键时，不能使用null插入，不能在insert语句中出现id。

> 注意SqlServer的两个特有插入方法都使用了

```java
@Options(useGeneratedKeys = true, keyProperty = "id")
```

> 这就要求表的主键为id，且为自增，如果主键不叫id可以看高级教程中的解决方法。

> 另外这俩方法和base中的插入方法重名，不能同时存在！

> 如果某种数据库和SqlServer这里类似，也可以使用这些接口（需要先测试）。

```java
接口：InsertMapper
方法：int insert(T record);
说明：插入数据库，null值也会插入，不会使用列的默认值
```

```java
接口：InsertSelectiveMapper
方法：int insertSelective(T record);
说明：插入数据库，null的属性不会保存，会使用数据库默认值
```

```java
接口：SqlServerMapper
说明：这是上面两个接口的组合接口。
```


## Ids 接口
> 通过操作ids字符串进行操作，ids 如 “1,2,3” 这种形式的字符串，这个方法要求实体类中有且只有一个带有@Id注解的字段，否则会抛出异常。

```java
接口：SelectByIdsMapper
方法：List<T> selectByIds(String ids)
说明：根据主键字符串进行查询，类中只有存在一个带有@Id注解的字段
```

```java
接口：DeleteByIdsMapper
方法：int deleteByIds(String ids)
说明：根据主键字符串进行删除，类中只有存在一个带有@Id注解的字段
```


## Ids 组合接口
```java
接口：IdsMapper<T>
方法：包含上面Ids中的前两个方法
```


## Mapper<T> 接口
```java
接口：Mapper<T>
该接口兼容Mapper2.x版本，继承了BaseMapper<T>,RowBoundsMapper<T>二个组合接口。
```