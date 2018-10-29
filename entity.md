# 泛型(实体类)

## <font size="4">**泛型(实体类) **<T>** 的类型必须符合要求** </font>

## **框架中所有通用继承依赖泛型实体类的注解**

### 实体类按照如下规则和数据库表进行转换,注解全部是JPA中的注解

1. 表名默认使用类名,驼峰转下划线(只对大写字母进行处理),如 **UserInfo** 默认对应的表名为 **user_info** 。

2. 表名可以使用 **@Table(name = "tableName")** 进行指定,对不符合第一条默认规则的可以通过这种方式指定表名.

3. 字段默认和 **@Column** 一样,都会作为表字段,表字段默认为Java对象的Field名字驼峰转下划线形式.

4. 可以使用 **@Column(name = "fieldName")** 指定不符合第3条规则的字段名

5. 使用 **@Transient** 注解可以忽略字段,添加该注解的字段不会作为表字段使用.

6. **建议一定是有一个@Id注解作为主键的字段,可以有多个@Id注解的字段作为联合主键.**

7. **默认情况下,实体类中如果不存在包含@Id注解的字段,所有的字段都会作为主键字段进行使用(这种效率极低).**

8. 实体类可以继承使用,可以参考测试代码中的 **tk.mybatis.mapper.model.UserLogin2** 类.

9. 由于基本类型,如int作为实体类字段时会有默认值0,而且无法消除,所以实体类中建议不要使用基本类型.

10. **@NameStyle** 注解，用来配置对象名/字段和表名/字段之间的转换方式，该注解优先于全局配置 **style** ，可选值：

    - normal:使用实体类名/属性名作为表名/字段名
    - camelhump:这是默认值，驼峰转换为下划线形式
    - uppercase:转换为大写
    - lowercase:转换为小写

### <font size="5">**重点强调 @Transient 注解**</font> 

#### 由于不仔细看文档，频繁在这个问题上出错。

> 如果你的实体类中包含了不是数据库表中的字段，你需要给这个字段加上 **@Transient** 注解，这样通用Mapper在处理单表操作时就不会将标注的属性当成表字段处理！ 


## 实体类实例

- 一般的实体类是这样的

```Java
/**
 * @author 浅梦工作室
 * @createDate 2018年10月3日 上午2:08:16
 * @Description 实体类范例
 */
@Table(name = "qm_admin")
@NameStyle(Style.normal)
public class Admin {

	@Id
	private Integer id;
	private String adminID;
	private String password;
	private Integer roleId;
	@Transient
	private String tttt; // 不是数据库表中的字段

	public String getTttt() {
		return tttt;
	}

	public void setTttt(String tttt) {
		this.tttt = tttt;
	}

	public Integer getRoleId() {
		return roleId;
	}

	public void setRoleId(Integer roleId) {
		this.roleId = roleId;
	}

	public Integer getId() {
		return id;
	}

	public String getAdminID() {
		return adminID;
	}

	public String getPassword() {
		return password;
	}

	public void setId(Integer id) {
		this.id = id;
	}

	public void setAdminID(String adminID) {
		this.adminID = adminID;
	}

	public void setPassword(String password) {
		this.password = password;
	}

}
```