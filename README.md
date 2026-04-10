# 铭鑫财税 - 财务软件源码[开源版]

## 项目介绍
**铭鑫财税SAAS云财务软件开源版**
包含账套、凭证字、科目、期初、币别、账簿、报表、凭证、结账

## 技术交流群
扫码添加客服进群

![wxcode.png](doc/wxcode.png)

## 功能模块

| 功能模块 | 说明 |
|---------|------|
| 凭证管理 | 凭证录入、审核、记账 |
| 账簿查询 | 明细账、总账、科目余额表、科目汇总表 |
| 报表管理 | 资产负债表、利润表、现金流量表 |
| 结账处理 | 月结、年结 |
| 系统设置 | 账套管理、科目管理、用户权限、凭证字、币别等 |

## 项目技术架构

### 后端技术栈
- JDK 1.8+
- Spring Boot 2.x
- MyBatis
- MySQL 5.7+
- Redis

### 前端技术栈
- Vue 2
- HeyUI
- Element UI

## 开发环境

### 软件版本
- JDK: 1.8+
- MySQL: 5.7+ (需关闭 sql_mode 的 only_full_group)
- Redis: 4.0+
- Node.js: 16.x (版本太高前端依赖可能构建失败)

### 开发工具
- IntelliJ IDEA 2021+
- Navicat
- VS Code (前端)

## 快速开始

### 1. 导入数据库
```bash
mysql -u root -p financial < doc/financial.sql
```

### 2. 配置后端
修改 `bs-server/src/main/resources/application.yml` 中的数据库和Redis配置

### 3. 启动后端
```bash
cd bs-server
./gradlew bootRun
```

### 4. 启动前端
```bash
cd front-end
npm install
npm run dev
```

## 默认账号
- 手机号：13944878765
- 密码：123456

## 主要功能页面

### 首页
![首页](doc/jt.jpeg)

### 管理后台
![管理后台](doc/admin.png)

## 数据表结构

| 表名 | 说明 |
|-----|------|
| accounting_category | 辅助核算项目类别 |
| accounting_category_details | 辅助核算项目明细 |
| account_sets | 账套 |
| checkout | 结账 |
| currency | 币别 |
| report_template | 报表模板 |
| subject | 科目 |
| user | 用户管理 |
| user_account_sets | 用户账套关联 |
| voucher | 凭证 |
| voucher_details | 凭证明细 |
| voucher_details_auxiliary | 凭证明细辅助项 |
| voucher_template | 凭证模板 |
| voucher_word | 凭证字 |

## 版权许可
使用本项目代码请遵循GPL3协议，欢迎大家一起进行技术交流和学习。

## 公司介绍
铭鑫财税
