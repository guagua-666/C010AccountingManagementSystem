<p><h1 align="center">基于SSH的记账管理系统</h1></p>

###  获取完整源码和sql数据库文件（完全免费）: 微信: littlepinia88 qq：1104515926
###  所有项目以及源代码本人均调试运行无问题 可支持远程安装部署调试、定制修改、代码讲解

## 项目介绍

基于 SSH 的记账管理系统，前端 JSP + freemarker + jQuery，后端 Struts + Spring + Hibernate。用户可记录日常收支、按类型/名称搜索，并按月、按年查看收支汇总；管理员负责管理员账号与用户账号的维护。系统还提供随机验证码登录校验。

### 访问与账号

- 用户登录：http://localhost:8080/login.jsp
  - 用户：user / 密码：123456
- 管理员登录：http://localhost:8080/adminlogin.jsp
  - 管理员：admin / 密码：123456

### 技术实现

- 前端：JSP、freemarker、jQuery
- 后端：Struts、Spring、Hibernate
- 核心代码模块：UserWebAction、ZhangWebAction、AdminWebAction、LoginuserWebAction；实体/DAO 包含 User、Zhang、Tong、Admin，辅助类 RandomValidateCode、ImageServlet 实现验证码。

### 主要功能

#### 用户：

- 基本功能：登录、注册、退出
- 信息管理：个人信息修改（登录号、密码、姓名、性别、年龄、电话）
- 财务管理：添加记账、查看详情、删除记账、按类型/种类/名称搜索；字段含名称、类型、种类、时间、金额、用途
- 财务统计：月收支查询、年收支查询

#### 管理员：

- 管理员管理：列表、添加、查看、修改、删除、搜索
- 用户管理：用户列表、删除、搜索

## 环境

- <b>IntelliJ IDEA 2009.3</b>

- <b>Mysql 5.7.26</b>

- <b>Tomcat 7.0.73</b>

- <b>JDK 1.8</b>


## 运行截图
![](screenshot/1.png)

![](screenshot/2.png)

![](screenshot/3.png)

![](screenshot/4.png)

![](screenshot/5.png)

![](screenshot/6.png)
