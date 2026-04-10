# 铭鑫财税 - 生产环境部署文档

## 系统要求

### 硬件要求
- CPU: 2核+
- 内存: 4GB+
- 硬盘: 40GB+
- 系统: CentOS 7+ / Ubuntu 20.04+

### 软件要求
- JDK: 1.8 (OpenJDK 8)
- MySQL: 5.7+
- Redis: 4.0+
- Nginx: 1.18+
- Node.js: 16.x (仅用于构建)

---

## 一、环境准备

### 1.1 安装 JDK 8
```bash
# CentOS
yum install -y java-1.8.0-openjdk java-1.8.0-openjdk-devel

# 验证
java -version
```

### 1.2 安装 MySQL 5.7+
```bash
# CentOS 7
rpm -ivh https://dev.mysql.com/get/mysql57-community-release-el7-8.noarch.rpm
yum install -y mysql-community-server

# 启动
systemctl start mysqld
systemctl enable mysqld

# 获取临时密码
grep 'temporary password' /var/log/mysqld.log
```

### 1.3 安装 Redis
```bash
# CentOS
yum install -y redis

# 启动
systemctl start redis
systemctl enable redis
```

### 1.4 安装 Nginx
```bash
# CentOS
yum install -y nginx

# 启动
systemctl start nginx
systemctl enable nginx
```

---

## 二、数据库部署

### 2.1 创建数据库和用户
```sql
CREATE DATABASE financial DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

CREATE USER 'financial'@'localhost' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON financial.* TO 'financial'@'localhost';

CREATE USER 'financial'@'%' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON financial.* TO 'financial'@'%';

FLUSH PRIVILEGES;
```

### 2.2 导入数据
```bash
mysql -u financial -p financial < doc/financial.sql
```

### 2.3 配置 MySQL
```bash
# 编辑 /etc/my.cnf
[m mysqld]
sql_mode=NO_ENGINE_SUBSTITUTION,STRICT_TRANS_TABLES
character-set-server=utf8mb4
collation-server=utf8mb4_unicode_ci

# 重启
systemctl restart mysqld
```

---

## 三、后端部署

### 3.1 创建运行目录
```bash
mkdir -p /opt/financial
```

### 3.2 复制后端文件
```bash
# 复制 JAR 包（需要先构建）
cp bs-server/build/libs/financial-0.1.jar /opt/financial/

# 复制配置文件
cp -r bs-server/src/main/resources /opt/financial/
```

### 3.3 修改配置文件
```bash
vi /opt/financial/resources/application.yml
```

修改数据库和Redis连接信息：
```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/financial?useSSL=false&serverTimezone=Asia/Shanghai
    username: financial
    password: your_password
  redis:
    host: localhost
    port: 6379
```

### 3.4 创建启动脚本
```bash
cat > /opt/financial/start.sh << 'EOF'
#!/bin/bash
cd /opt/financial
java -server -Xms512m -Xmx1024m -Dspring.config.additional-location=file:src/main/resources/application.yml -jar build/libs/financial-0.1.jar > /var/log/financial.log 2>&1 &
echo "Financial backend started"
EOF
chmod +x /opt/financial/start.sh
```

### 3.5 创建 systemd 服务
```bash
cat > /etc/systemd/system/financial.service << 'EOF'
[Unit]
Description=Financial Backend Service
After=network.target mysqld.service redis.service

[Service]
Type=simple
User=root
WorkingDirectory=/opt/financial
ExecStart=/usr/bin/java -server -Xms512m -Xmx1024m -Dspring.config.additional-location=file:src/main/resources/application.yml -jar /opt/financial/financial-0.1.jar
ExecStop=/bin/kill -15 $MAINPID
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable financial
systemctl start financial
```

### 3.6 检查后端启动
```bash
# 查看日志
tail -f /var/log/financial.log

# 检查端口
netstat -tlnp | grep 8080
```

---

## 四、前端部署

### 4.1 构建前端
```bash
# 在有 Node.js 的机器上构建
cd front-end
npm install
NODE_OPTIONS=--openssl-legacy-provider npm run build
```

### 4.2 部署前端文件
```bash
# 复制构建产物
rm -rf /usr/share/nginx/html/financial
mkdir -p /usr/share/nginx/html/financial
cp -r front-end/dist/* /usr/share/nginx/html/financial/
```

### 4.3 配置 Nginx
```bash
cat > /etc/nginx/conf.d/financial.conf << 'EOF'
server {
    listen 80;
    server_name 43.130.47.127;  # 替换为你的服务器IP或域名
    root /usr/share/nginx/html/financial;
    index index.html;

    # 前端静态资源
    location / {
        try_files $uri $uri/ /index.html;
    }

    # API 代理
    location /api/ {
        rewrite ^/api/(.*) /$1 break;
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_pass_header Set-Cookie;
    }

    # 登录相关接口
    location ~ ^/(init|login|register|sendMsg) {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_pass_header Set-Cookie;
    }
}
EOF

# 测试配置
nginx -t

# 重启 Nginx
systemctl restart nginx
systemctl enable nginx
```

---

## 五、验证部署

### 5.1 检查服务状态
```bash
# 后端服务
systemctl status financial

# Nginx
systemctl status nginx

# Redis
systemctl status redis

# MySQL
systemctl status mysqld
```

### 5.2 测试访问
```bash
# 测试前端
curl http://localhost/

# 测试后端API
curl http://localhost:8080/

# 测试登录接口
curl -X POST http://localhost:8080/api/common/login -d "mobile=13944878765&password=123456"
```

### 5.3 浏览器访问
在浏览器中访问：`http://43.130.47.127/`

默认测试账号：
- 手机号：13944878765
- 密码：123456

---

## 六、常用操作

### 6.1 查看日志
```bash
# 后端日志
tail -f /var/log/financial.log

# Nginx 访问日志
tail -f /var/log/nginx/access.log

# Nginx 错误日志
tail -f /var/log/nginx/error.log
```

### 6.2 重启服务
```bash
# 重启后端
systemctl restart financial

# 重启前端
systemctl restart nginx
```

### 6.3 备份数据库
```bash
# 备份
mysqldump -u financial -p financial > financial_$(date +%Y%m%d).sql

# 恢复
mysql -u financial -p financial < financial_20240101.sql
```

---

## 七、安全建议

1. **修改默认密码**：生产环境请修改数据库和应用密码
2. **配置防火墙**：只开放 80 端口
3. **配置 SSL**：生产环境建议配置 HTTPS
4. **定期备份**：设置数据库自动备份任务
5. **监控告警**：配置服务监控和告警

---

## 八、常见问题

### Q1: 登录页面一直加载
A: 检查后端服务是否启动，查看日志排查错误

### Q2: 账薄页面不显示
A: 清除浏览器缓存，或使用无痕模式访问

### Q3: API 请求失败
A: 检查 Nginx 代理配置，确保后端服务正常运行

---

文档版本：1.0
更新日期：2026-04-10
