# 铭鑫财税 - 财务软件文档

## 系统概述
铭鑫财税是一套完整的SAAS云财务软件系统，包含以下核心模块：
- 账套管理
- 凭证管理
- 科目管理
- 账簿查询
- 报表管理
- 结账处理

## 技术架构

### 后端
- Spring Boot 2.x
- MyBatis
- MySQL 5.7+
- Redis

### 前端
- Vue 2
- HeyUI

## 数据库说明

### 核心表
- `account_sets` - 账套表
- `subject` - 会计科目表
- `voucher` - 凭证主表
- `voucher_details` - 凭证明细表
- `currency` - 币别表
- `voucher_word` - 凭证字表
- `accounting_category` - 辅助核算类别
- `accounting_category_details` - 辅助核算明细

### 用户相关
- `user` - 用户表
- `user_account_sets` - 用户账套关联表

### 报表相关
- `report_template` - 报表模板
- `checkout` - 结账记录

## API接口

### 用户相关
- POST /api/common/login - 用户登录
- POST /api/common/register - 用户注册

### 账套相关
- GET /api/account-sets - 获取账套列表
- POST /api/account-sets - 创建账套

### 科目相关
- GET /api/subject - 获取科目列表
- GET /api/subject/voucher/select - 获取凭证用科目选择列表

### 凭证相关
- GET /api/voucher - 获取凭证列表
- POST /api/voucher - 创建凭证

### 账簿相关
- GET /api/accountBook/detailed - 明细账
- GET /api/accountBook/balance - 科目余额表
- GET /api/accountBook/summary - 科目汇总表

## 部署说明

### 环境要求
- JDK 1.8+
- MySQL 5.7+
- Redis 4.0+
- Node.js 16.x

### 启动顺序
1. MySQL
2. Redis  
3. 后端服务 (jar包)
4. 前端服务 (nginx)
