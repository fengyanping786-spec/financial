# 铭鑫财税 - 数据库初始化文档

## 概述
本文档说明如何初始化铭鑫财税系统的数据库，包括创建数据库、导入表结构和初始数据。

---

## 一、环境要求

- MySQL 5.7+
- 已安装 MySQL 客户端或 Navicat

---

## 二、快速初始化

### 2.1 方式一：使用 SQL 文件（推荐）

```bash
# 登录 MySQL
mysql -u root -p

# 执行 SQL 文件
source /path/to/doc/financial.sql
```

或者：

```bash
mysql -u root -p financial < doc/financial.sql
```

### 2.2 方式二：手动创建

```bash
# 登录 MySQL
mysql -u root -p

# 创建数据库
CREATE DATABASE financial DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

# 使用数据库
USE financial;
```

然后执行 `doc/financial.sql` 中的所有 SQL 语句。

---

## 三、数据库用户配置

### 3.1 创建专用用户

```sql
-- 创建用户（本地访问）
CREATE USER 'financial'@'localhost' IDENTIFIED BY 'your_password';

-- 创建用户（远程访问）
CREATE USER 'financial'@'%' IDENTIFIED BY 'your_password';

-- 授权
GRANT ALL PRIVILEGES ON financial.* TO 'financial'@'localhost';
GRANT ALL PRIVILEGES ON financial.* TO 'financial'@'%';

-- 刷新权限
FLUSH PRIVILEGES;
```

### 3.2 修改密码（如果需要）

```sql
ALTER USER 'financial'@'localhost' IDENTIFIED BY 'new_password';
FLUSH PRIVILEGES;
```

---

## 四、MySQL 配置要求

### 4.1 修改 my.cnf

```bash
vi /etc/my.cnf
```

在 `[mysqld]` 段添加：

```ini
[mysqld]
sql_mode=NO_ENGINE_SUBSTITUTION,STRICT_TRANS_TABLES
character-set-server=utf8mb4
collation-server=utf8mb4_unicode_ci
max_connections=200
```

### 4.2 重启 MySQL

```bash
systemctl restart mysqld
```

---

## 五、数据库表结构说明

### 5.1 核心表

| 表名 | 说明 |
|-----|------|
| account_sets | 账套表 |
| user | 用户表 |
| user_account_sets | 用户账套关联表 |
| subject | 会计科目表 |
| voucher | 凭证主表 |
| voucher_details | 凭证明细表 |
| voucher_word | 凭证字表 |
| currency | 币别表 |
| accounting_category | 辅助核算类别 |
| accounting_category_details | 辅助核算明细 |
| report_template | 报表模板 |
| checkout | 结账记录 |

### 5.2 初始数据

导入 SQL 文件会包含以下初始数据：

1. **默认账套**：包含示例账套信息
2. **会计科目**：按照会计制度预设的科目（资产类、负债类、权益类、成本类、损益类）
3. **凭证字**：收款凭证、付款凭证、转账凭证
4. **币别**：人民币
5. **默认用户**：管理员账号（手机号：13944878765，密码：123456）

---

## 六、验证初始化

### 6.1 检查表是否创建成功

```sql
USE financial;
SHOW TABLES;
```

应该看到以下表：
- account_sets
- accounting_category
- accounting_category_details
- checkout
- currency
- report_template
- report_template_items
- report_template_items_formula
- subject
- user
- user_account_sets
- voucher
- voucher_details
- voucher_details_auxiliary
- voucher_template
- voucher_template_details
- voucher_word

### 6.2 检查初始数据

```sql
-- 检查用户
SELECT id, mobile, real_name FROM user;

-- 检查科目数量
SELECT COUNT(*) FROM subject;

-- 检查凭证字
SELECT * FROM voucher_word;
```

### 6.3 测试连接

```bash
# 使用应用用户连接
mysql -u financial -p financial

# 测试查询
USE financial;
SELECT COUNT(*) FROM user;
```

---

## 七、常见问题

### Q1: 导入失败提示 sql_mode 错误

**原因**：MySQL 的 sql_mode 配置不正确

**解决**：
```sql
SET GLOBAL sql_mode='NO_ENGINE_SUBSTITUTION,STRICT_TRANS_TABLES';
```
或修改 my.cnf 文件。

### Q2: 导入时提示字符集错误

**原因**：数据库字符集不正确

**解决**：
```sql
DROP DATABASE IF EXISTS financial;
CREATE DATABASE financial DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE financial;
SOURCE doc/financial.sql;
```

### Q3: 无法远程连接数据库

**解决**：
1. 检查用户授权：`SELECT user, host FROM mysql.user WHERE user='financial';`
2. 检查防火墙：`firewall-cmd --list-ports`
3. 检查 MySQL 绑定地址：`bind-address=0.0.0.0` in my.cnf

---

## 八、备份与恢复

### 8.1 备份数据库

```bash
# 完整备份
mysqldump -u root -p financial > financial_backup_$(date +%Y%m%d).sql

# 压缩备份
mysqldump -u root -p financial | gzip > financial_backup_$(date +%Y%m%d).sql.gz
```

### 8.2 恢复数据库

```bash
# 从完整备份恢复
mysql -u root -p financial < financial_backup_20240101.sql

# 从压缩备份恢复
gunzip < financial_backup_20240101.sql.gz | mysql -u root -p financial
```

---

## 九、定期维护建议

1. **每日自动备份**
```bash
# 添加 crontab 任务
crontab -e

# 每天凌晨2点自动备份
0 2 * * * mysqldump -u root -p'your_password' financial > /backup/financial_$(date +\%Y\%m\%d).sql
```

2. **清理过期备份**（保留30天）
```bash
find /backup -name "financial_*.sql" -mtime +30 -delete
```

---

文档版本：1.0
更新日期：2026-04-10
