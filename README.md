# 安德鲁牙科连锁管理系统

系统分析与设计课程项目。实现使用「和安口腔」作为演示品牌。

## 课程报告

[查看系统分析与设计报告（PDF）](系统分析报告.pdf)

## 网页后台体验

[打开和安口腔管理后台](https://dental.know11know.top/)

| 角色 | 账号 | 密码 | 登录后可查看或办理 |
| --- | --- | --- | --- |
| 总部管理员 | `dental_admin` | `123456` | 全门店工作台、账号管理 |
| 店长 | `fixture_manager` | `123456` | 天河店排班、调班停诊和提醒 |
| 前台 | `fixture_front` | `123456` | 天河店预约、到诊和结算 |
| 牙医 | `dental_dentist` | `123456` | 本人接诊和复诊 |
| 财务 | `fixture_finance` | `123456` | 天河店费用和经营报表 |

这些账号供课程验收使用，办理流程时请使用虚构资料。[角色权限说明](docs/角色权限说明.md)

## 微信小程序体验

请用微信扫描下方体验码申请体验。

**体验码更新于 2026 年 12 月 16 日，2026 年 12 月 23 日前有效（北京时间）。**

![牙牙课程演示体验版二维码](demo/miniprogram-trial.png)

若微信提示体验码过期，请刷新本页查看换发的二维码，或联系项目作者。

等待开通体验权限时，可以先查看[小程序首页](demo/miniprogram-home.png)、[门店选择](demo/miniprogram-clinics.png)和[预约确认](demo/miniprogram-booking.png)截图。

## 源码与数据库

| 目录 | 内容 |
| --- | --- |
| [admin-web](admin-web) | 网页管理后台源码，Vue 3 / TypeScript / Vite |
| [backend](backend) | Java 服务端源码及测试，Spring Boot |
| [database](database) | MySQL 表结构、演示初始化数据、查询及迁移脚本 |
| [miniprogram](miniprogram) | 微信小程序患者端源码 |

## 补充资料

- [角色权限说明](docs/角色权限说明.md)
- [界面截图与体验码](demo)
- [部署配置](deploy)及[角色权限部署说明](deploy/角色权限部署说明.md)
