```markdown
# 基于 Vue + Element UI + Spring Boot 的手机销售管理系统源码

## 项目简介
本项目是一个功能完整的手机在线销售与后台管理系统，面向电商平台运营人员与终端消费者。系统支持商品浏览、购物车管理、订单处理与用户中心等功能，代码结构清晰，适合用于学习电商系统开发或作为二次开发的起点。

## 技术栈
- **后端**：Spring Boot
- **前端**：Vue.js, Element UI
- **数据库**：MySQL（根据功能推断，图中未明确展示）
- **中间件**：无明确展示

## 功能清单
- 用户登录与注册（支持账号密码、第三方快捷登录）
- 商品展示与搜索（按名称、分类、品牌筛选）
- 商品详情页（规格选择、库存显示、加入购物车、立即购买）
- 个人中心（用户信息编辑、头像修改、订单管理）
- 购物车管理（增删改查、结算）
- 后台管理（商品列表、订单列表、数据统计、权限管理）

## 系统架构
系统采用前后端分离架构。前端通过 Vue.js + Element UI 构建用户交互界面，后端基于 Spring Boot 提供 RESTful API 服务。数据存储于 MySQL 数据库，前端通过 HTTP 请求与后端通信，完成用户认证、商品查询、订单提交等操作。

## 数据库设计（摘要）
| 表名         | 关键字段                            |
|--------------|-------------------------------------|
| `user`       | id, username, password, nickname, phone, email, avatar, create_time |
| `product`    | id, name, brand, category, price, stock, spec, image_url, is_on_sale, create_time |
| `order`      | id, user_id, product_id, quantity, total_amount, status, payment_method, create_time |
| `cart`       | id, user_id, product_id, quantity, create_time |
| `order_item` | id, order_id, product_id, quantity, price, create_time |

## API 设计示例
```java
// 用户登录
POST /api/user/login
Request: { "username": "string", "password": "string" }
Response: { "code": 200, "data": { "token": "string", "user": { "id": 1, "nickname": "xiaohai" } } }

// 商品列表查询
GET /api/product/list?keyword=&category=&brand=&page=1&size=10
Response: { "code": 200, "data": [ { "id": 1, "name": "Redmi K40", "price": 1599, "stock": 49 } ] }

// 加入购物车
POST /api/cart/add
Request: { "product_id": 123, "quantity": 1 }
Response: { "code": 200, "message": "添加成功" }

// 提交订单
POST /api/order/create
Request: { "cart_ids": [1,2], "address": "北京市东城区..." }
Response: { "code": 200, "data": { "order_id": "20250113123456", "total_amount": 2499 } }
```

## 演示与截图说明
1. **登录页**：用户登录入口，支持账号密码登录、第三方快捷登录及注册功能。
2. **首页**：展示商品轮播图、搜索栏、商品分类导航及新品推荐区。
3. **商品详情页**：显示手机图片、价格、库存、规格选择、购买按钮及商品描述。
4. **个人中心页**：用户可修改个人信息、头像、查看订单状态与历史记录。
5. **购物车页**：展示已选商品、数量调整、结算总价及去结算按钮。
6. **后台管理页**：管理员可查看商品列表、订单数据、销售统计及执行管理操作。

## 标签
#SpringBoot #Vue #ElementUI #电商系统 #手机销售 #后台管理系统 #MySQL #RESTfulAPI
```

## 演示与截图说明
![截图 1](./docs/screenshots/screen-01.png)

![截图 2](./docs/screenshots/screen-02.png)

![截图 3](./docs/screenshots/screen-03.png)

![截图 4](./docs/screenshots/screen-04.png)

![截图 5](./docs/screenshots/screen-05.png)

![截图 6](./docs/screenshots/screen-06.png)

![截图 7](http://file.bysj.site/blog/java/2a21124bfa3244de9b73800b87c461a6.png)

![截图 8](http://file.bysj.site/blog/java/b7c1d86b142144feaa84227285af65f9.png)

![截图 9](http://file.bysj.site/blog/java/94960905ba604854b48d9d9057c38e6f.png)