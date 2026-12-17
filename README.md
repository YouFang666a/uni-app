# 好物优选

一个基于 [uni-app](https://uniapp.dcloud.io/) 框架开发的移动端电商应用 Demo，支持一套代码多端运行（H5 / 微信小程序 / App）。项目使用 Vue 2 语法，所有业务数据（购物车、订单、地址、登录态）均通过 `uni.setStorageSync` 保存在本地缓存中，无需后端服务即可完整体验「浏览商品 → 加购 → 下单 → 订单管理」的全流程。

## 技术栈

| 类别 | 说明 |
| --- | --- |
| 框架 | uni-app（Vue 2 语法，`manifest.json` 中 `vueVersion` 为 `2`） |
| 多端支持 | H5、微信小程序（mp-weixin）、App（Android / iOS）、支付宝/百度/头条小程序 |
| 数据持久化 | `uni.setStorageSync` / `uni.getStorageSync`（本地缓存） |
| 样式单位 | rpx（响应式像素），H5 端设计宽度 800px |
| 路由 | uni-app 原生页面路由 + 底部 TabBar |
| 构建工具 | HBuilderX 内置编译器（项目根目录无 `package.json`，不依赖 npm 构建） |

## 功能模块

应用底部 TabBar 包含 4 个主入口：**首页、分类、购物车、我的**。

### 首页 `pages/index/index`
- 顶部轮播图（自动播放、循环）
- 「热销 / 推荐」双标签切换商品列表，支持左右滑动联动
- 商品网格展示（图片、标题、月销量、价格），点击进入商品详情

### 分类 `pages/detail/index`
- 左侧一级分类（家居日用 / 数码办公 / 收纳配件 / 舒适生活）
- 右侧展示对应分类商品，点击进入商品详情

### 商品详情 `pages/detail/info`
- 商品大图、价格、标题、服务标签（包邮、7 天无理由、官方正品）
- 商品详情（rich-text 富文本）
- 底部操作栏：**加入购物车** / **立即购买**
- 加入购物车后商品数量自动叠加（同 id 商品合并）

### 购物车 `pages/index/cart`
- 读取本地缓存 `cart` 展示购物车列表
- 支持增减数量（下限 1）、删除商品（二次确认）
- 实时计算合计金额，**去结算** 跳转结算中心
- 空购物车状态引导跳转首页

### 结算中心 `pages/detail/checkout`
- 展示商品清单、件数、运费（包邮）、合计
- 提交订单生成订单记录（`orderId = 'ORD' + Date.now()`），写入本地缓存 `order_list`
- 下单成功后清空购物车，跳转订单列表

### 我的 `pages/mine/index`
- 用户信息卡片（未登录显示「游客」，已登录显示手机号并中间四位打码）
- 操作列表：编辑资料、收货地址、我的订单、登录 / 退出登录

### 登录 `pages/login/login`
- 手机号 + 验证码登录（演示环境验证码可随意填写）
- 验证码 60 秒倒计时
- 登录成功后手机号写入本地缓存 `phoneNumber`

### 编辑资料 `pages/mine/profile`
- 编辑用户名、手机号、学校名称、职业
- 手机号格式校验，保存后回写本地缓存

### 收货地址 `pages/mine/address` + `pages/mine/addressinfo`
- 地址列表展示、新增收货地址（姓名 / 手机号 / 详细地址）
- 手机号格式校验，地址列表存储于本地缓存 `addressList`

### 我的订单 `pages/order/list`
- 自定义导航栏（含返回键）
- 状态标签：全部 / 待发货 / 待收货 / 已完成
- 订单卡片展示商品、合计、状态
- 待发货可「发货」、待收货可「确认收货」，状态流转 0 → 1 → 2

### 订单详情 `pages/order/order-detail`
- 订单状态、下单时间、商品明细、合计
- 订单编号、支付方式等基础信息
- 删除订单（二次确认）、联系客服

## 目录结构

```
uni-app/
├── App.vue                      # 应用根组件（全局样式、H5 缩放适配）
├── main.js                      # 应用入口（兼容 Vue2 / Vue3）
├── manifest.json                # 应用配置（名称、版本、多端配置）
├── pages.json                   # 页面路由 + 全局样式 + TabBar 配置
├── index.html                   # H5 入口 HTML
├── uni.scss                     # uni-app 全局 SCSS 变量
├── uni.promisify.adaptor.js     # uni API Promise 化适配
├── pages/
│   ├── index/
│   │   ├── index.vue            # 首页
│   │   └── cart.vue             # 购物车
│   ├── detail/
│   │   ├── index.vue            # 分类
│   │   ├── info.vue             # 商品详情
│   │   └── checkout.vue         # 结算中心
│   ├── login/
│   │   └── login.vue            # 登录
│   ├── mine/
│   │   ├── index.vue            # 我的（个人中心）
│   │   ├── profile.vue          # 编辑资料
│   │   ├── address.vue          # 收货地址列表
│   │   └── addressinfo.vue      # 新增收货地址
│   └── order/
│       ├── list.vue             # 我的订单
│       └── order-detail.vue     # 订单详情
└── static/
    ├── images/                  # 商品图、Banner、空状态图
    ├── icons/                   # 个人中心功能图标
    └── tab/                     # 底部 TabBar 图标（默认 / 选中态）
```

## 本地缓存约定

应用通过以下 key 持久化数据，清理浏览器 / 小程序缓存会丢失：

| key | 类型 | 说明 |
| --- | --- | --- |
| `cart` | Array | 购物车商品列表，元素含 `id / title / price / image / quantity` |
| `phoneNumber` | String | 登录用户手机号 |
| `addressList` | String (JSON) | 收货地址数组，元素含 `name / phone / address` |
| `order_list` | Array | 订单列表，元素含 `orderId / goodsList / totalPrice / status / createTime` |

订单状态：`0` 待发货 → `1` 待收货 → `2` 已完成。

## 运行方式

本项目为 HBuilderX 工程，推荐使用 HBuilderX 运行：

1. 下载安装 [HBuilderX](https://www.dcloud.io/hbuilderx.html)（App 开发版）
2. 在 HBuilderX 中「文件 → 打开目录」选择本项目根目录
3. 选择运行目标：
   - **H5**：工具栏「运行 → 运行到浏览器 → Chrome」
   - **微信小程序**：「运行 → 运行到小程序模拟器 → 微信开发者工具」（需在 `manifest.json` → `mp-weixin` 中配置 appid）
   - **App**：「运行 → 运行到手机或模拟器」
4. 如需发布，使用「发行」菜单选择对应平台打包

> 说明：项目根目录不含 `package.json`，不依赖 npm；所有页面数据均为内置 Mock 数据或本地缓存，无需后端服务。

## 开发说明

- H5 端在桌面浏览器中以 800px 设计宽度居中显示（见 `App.vue` 的 H5 媒体查询与 `applyH5Scale` 缩放逻辑）
- 全局主题色为 `#ff5722`（橙色），背景色 `#f5f6f8`
- 所有页面使用 rpx 单位，底部固定栏适配 `safe-area-inset-bottom`
- 订单列表与订单详情使用自定义导航栏（`navigationStyle: custom`）

## 版本信息

- 应用名称：好物优选
- 版本号：1.0.0（versionCode 100）
- Vue 版本：2
