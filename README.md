# 基于SpringBoot+Vue的服装售卖商城

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向潮流服饰线上零售场景的服装售卖商城平台，针对传统服装店铺尺码色号管理混乱、优惠规则分散、商品图文展示不直观以及买家试穿决策成本高等痛点，将多级分类检索、多规格SKU库存管理、购物袋结算、优惠券核销、钱包支付、物流发货、买家秀评价及AI穿搭造型师整合于统一前后端分离工程中，构建“浏览选品—规格加购—履约评价—中台运营”的电商闭环。

系统采用 Spring Boot + Vue 3 前后端分离架构，结合 JWT 鉴权实现商城用户与运营管理员双端权限隔离；内置颜色尺码组合SKU库存校验、优惠券满减计算、订单全状态流转、低库存预警及ECharts经营数据看板等核心机制，适合作为毕业设计、课程设计与B2C电商平台开发参考。

## 主要功能模块

- **统一认证与账号管理**：支持普通会员与运营管理员统一注册登录，通过 JWT 令牌校验实现商城前台与管理后台权限隔离，并支持用户资料、头像及收货地址维护
- **商城首页与画报轮播**：展示平台精选服饰画报轮播、热门分类快捷入口及新品推荐单品，帮助消费者快速定位当季潮流穿搭并进入对应分类商品列表
- **全部服饰多维检索**：支持按服装多级分类、关键词、价格区间及销量排序浏览在售商品，提供清晰商品卡片信息流满足用户高效比价与选款需求
- **商品详情与多规格SKU**：详情页展示多角度服饰图集与版型参数，支持按颜色与尺码组合动态匹配 SKU 价格及实时剩余库存，并支持一键收藏与足迹留存
- **购物袋与优惠券结算**：支持将多款规格服饰加入购物车批量勾选结算，自动计算满减优惠券抵扣金额，并联动收货地址选择与钱包余额完成订单提交支付
- **订单履约与状态闭环**：完整覆盖待支付、待发货、已发货、确认收货及取消订单状态流转，用户可实时追踪物流动态，管理员可在后台完成订单发货与售后处理
- **心愿单足迹与买家秀**：支持消费者管理商品收藏夹与历史浏览足迹，并在订单签收后发表图文并茂的买家秀评价，管理端可对商品评论进行审核与违规治理
- **AI穿搭造型师**：基于通义千问兼容接口打造智能穿搭顾问，可根据用户出行场合、风格偏好与身材描述提供服饰搭配及尺码选购建议，并支持后台对话日志审计
- **商品分类与营销配置**：管理端支持服饰 SPUs 与多规格 SKU 库存维护、多级分类管理、首页轮播海报编排以及满减优惠券模板创建与发放核销统计
- **ECharts商城经营看板**：可视化统计平台交易额走势、订单履约占比、热销品类及低库存 SKU 预警清单，辅助运营人员及时补货并调整促销策略

## 技术架构

- **后端**：Spring Boot 2.7.18 + MyBatis-Plus + JWT + Hutool + Lombok
- **前端**：Vue 3 + TypeScript + Vue Router + Pinia + Element Plus + Vite + ECharts
- **数据库**：MySQL 8.0

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/clothingmall/%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/clothingmall/%E7%94%A8%E6%88%B7%E9%A6%96%E9%A1%B5.png" alt="用户首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/clothingmall/%E5%85%A8%E9%83%A8%E6%9C%8D%E9%A5%B0.png" alt="全部服饰" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/clothingmall/%E5%95%86%E5%93%81%E8%AF%A6%E6%83%85.png" alt="商品详情" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/clothingmall/%E8%B4%AD%E7%89%A9%E8%BD%A6.png" alt="购物车" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/clothingmall/%E4%B8%8B%E5%8D%95%E9%A1%B5%E9%9D%A2.png" alt="下单页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/clothingmall/%E8%AE%A2%E5%8D%95%E9%A1%B5%E9%9D%A2.png" alt="订单页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/clothingmall/AI%E7%A9%BF%E6%90%AD.png" alt="AI穿搭" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/clothingmall/%E7%AE%A1%E7%90%86%E5%91%98%E4%BB%AA%E8%A1%A8%E7%9B%98.png" alt="管理员仪表盘" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/clothingmall/%E5%95%86%E5%93%81%E7%AE%A1%E7%90%86.png" alt="商品管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/clothingmall/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/clothingmall/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/clothingmall/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）
