# 通用数据、业务层

## 实体类规范

  > 请务必查看泛型（提示类）的详细介绍，调用通用方法必须使用注解实体类。

## 数据层Mapper、业务层Service示例

  > **Mapper接口和XML实例**
  > 继承通用的Mapper<T>,必须指定泛型<T>
  >
  > 开发过程中还是建议创建Mapper，无复杂业务时只需继承即可。

  ```java
  public interface UserMapper extends Mapper<User>{
  
  	/**
  	 * 自定义拓展查询业务
  	 * @param user
  	 * @return
  	 */
  	List<Map<String,Object>> getTestList(@Param("user")User user);
  }
  ```

  ```xml
  <?xml version="1.0" encoding="UTF-8" ?>
  <!DOCTYPE mapper
   PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
   "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
  <!-- 备注:框架中已提供最原始的请提供通用SQL方法,这里只编写复杂sql方法 -->
  <mapper namespace="com.qm.dev.dao.UserMapper">
  	<!-- 测试自定义SQL，请忽略复杂度 -->
  	<select id="getTestList" resultType="Map">
  		select * from `user_info` where 1 = 1
  	</select>
  </mapper>
  ```

  > **Service接口和实现类实例**
  >
  > 创建Service和实现类，继承QmService

  ```java
  public interface UserService extends QmService<User>{
  	/**
  	 * 自定义拓展查询业务
  	 * @param user
  	 * @return
  	 */
  	List<Map<String,Object>> getCustomList(User user);
  }
  ```

  ```java
  @Service
  public class UserServiceImpl extends QmServiceImpl<User> implements UserService{
  
  	@Autowired
  	private UserMapper userMapper;
  	
  	@Override
  	public List<Map<String, Object>> getCustomList(User user) {
  		return userMapper.getCustomList(user);
  	}
  }
  ```

## 鬼斧神差调用法

  > 我们也提供了通用调用（为了规范建议,不建议这样做哦）
  >
  > **直接controller调用**

  ```java
  //直接注入实体类，调用框架中提供的通用service
  @Autowired
  private QmService<User> QmService;
  ```