# 基于SpringBoot+Vue的网上服装商城的设计与实现

**项目编号** `A-186`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-186，基于SpringBoot+Vue的网上服装商城的设计与实现」。具体材料以回复为准。

## 项目简介

为管理员提供用户、订单、分类、商品、Announcement、购物车等后台管理能力，保证基础数据可维护、业务记录可追溯。

**功能范围覆盖**　多规格 SKU、品类风格筛选、尺码表与建议、购物车与优惠券、订单退换换码、促销与推荐位。

后端由 AdminCategoryController、CategoryController 承载，对应前端页面 1 个。

#### 适用角色

- **管理员**　系统最高权限，负责全局监管、用户管理、数据维护、统计分析。
- **普通用户**　注册登录后使用系统的核心业务功能。

#### 核心功能

**系统特点**

- **前后端分离架构**　采用Spring Boot + Vue3的前后端分离架构，前后端独立开发部署，提高开发效率。
- **完整购物流程**　覆盖从商品浏览、加入购物车、下单结算到订单跟踪的完整购物闭环。
- **双角色管理**　支持普通用户和管理员两种角色，一个系统满足多方需求。
- **安全可靠**　采用JWT认证、BCrypt密码加密、拦截器权限控制等多重安全机制。
- **单端集中**　Vue 管理后台，所有功能在同一入口内完成，交互路径短。
- **状态驱动**　14 个字段使用枚举值表达业务状态（如 user.gender、user.role、user.status），状态流转在服务层集中处理，前端只做展示。
- **技术要点**　Token 鉴权、文件上传、分页查询、ECharts 图表。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

展示该模块的核心业务信息，字段与后端返回结构一致。

- **展示列**　订单编号 / 用户ID / 订单总金额 / 实付金额 / 运费 / 优惠金额 / 订单状态: 0-待付款, 1-待发货, 2-待收货, 3-已完成, 4-已取消, 5-已退款 / 支付方式: 1-支付宝, 2-微信, 3-银行卡。

- **展示列**　分类ID / 商品名称 / 商品副标题 / 商品主图URL / 商品图片列表(JSON数组) / 商品价格 / 原价 / 库存数量。

- **展示列**　用户名 / 密码(加密存储) / 昵称 / 邮箱 / 手机号 / 头像URL / 性别: 0-未知, 1-男, 2-女 / 角色: 0-普通用户, 1-管理员。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **配色**　主色统一，状态用色区分（成功绿 / 警告橙 / 危险红），避免大面积高饱和色。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

仅管理员有权限上传文件（通过AdminInterceptor控制）。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

通过LoginInterceptor验证Token有效性，并实时查询用户状态。

使用Druid连接池管理数据库连接，配置合理的连接池参数。

## 界面截图

[![演示视频 00:07](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-186/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-186/01.jpg)
[![演示视频 00:13](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-186/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-186/02.jpg)

[![订单（Order）及订单明细（OrderItem）实体属性图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-186/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-186/03.jpg)
[![用户注册页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-186/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-186/04.jpg)

[![系统首页](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-186/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-186/05.jpg)
[![商品列表页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-186/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-186/06.jpg)

[![商品详情页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-186/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-186/07.jpg)
[![购物车页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-186/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-186/08.jpg)

[![结算页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-186/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-186/09.jpg)
[![用户订单列表页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-186/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-186/10.jpg)

图片来自演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-186」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
