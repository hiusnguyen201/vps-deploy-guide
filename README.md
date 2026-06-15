# Hướng Dẫn Deploy Spring Boot + React + SQL Server lên VPS

> VPS: Ubuntu 24.04 | RAM: 2GB | Disk: 20GB  
> Stack: Java 21 + Spring Boot + React (Vite) + SQL Server 2022 + Nginx + Let's Encrypt

---

## Mục lục

1. [Kết nối VPS](#1-kết-nối-vps)
2. [Cấu hình ban đầu](#2-cấu-hình-ban-đầu)
3. [Tạo Swap](#3-tạo-swap)
4. [Cài SQL Server 2022](#4-cài-sql-server-2022)
5. [Cài Java 21](#5-cài-java-21)
6. [Cài Node.js v24](#6-cài-nodejs-v24)
7. [Cài Nginx](#7-cài-nginx)
8. [Cài UFW Firewall](#8-cài-ufw-firewall)
9. [Clone Project từ GitHub](#9-clone-project-từ-github)
10. [Cấu hình và Build Spring Boot](#10-cấu-hình-và-build-spring-boot)
11. [Chạy Spring Boot với Systemd](#11-chạy-spring-boot-với-systemd)
12. [Cấu hình và Build React FE](#12-cấu-hình-và-build-react-fe)
13. [Cấu hình Nginx](#13-cấu-hình-nginx)
14. [Cài SSL với Let's Encrypt](#14-cài-ssl-với-lets-encrypt)
15. [Cấu hình Nginx với HTTPS](#15-cấu-hình-nginx-với-https)

---

## 1. Kết nối VPS

```bash
ssh root@<VPS_IP>
```

Nhập password được cung cấp từ email của nhà cung cấp VPS.

**Đổi password ngay sau khi kết nối:**

```bash
passwd
```

---

## 2. Cấu hình ban đầu

Update hệ thống:

```bash
apt update && apt upgrade -y
```

> Nếu hỏi về `sshd_config` → chọn **keep the local version currently installed**

Kiểm tra thông tin server:

```bash
free -h && nproc && df -h
```

---

## 3. Tạo Swap

> Quan trọng với VPS RAM nhỏ — SQL Server cần ít nhất 2GB RAM

```bash
fallocate -l 2G /swapfile
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile
echo '/swapfile none swap sw 0 0' >> /etc/fstab
```

Kiểm tra:

```bash
free -h
```

---

## 4. Cài SQL Server 2022

**Thêm repo Microsoft:**

```bash
curl https://packages.microsoft.com/keys/microsoft.asc | tee /etc/apt/trusted.gpg.d/microsoft.asc

curl https://packages.microsoft.com/config/ubuntu/24.04/mssql-server-2025.list | tee /etc/apt/sources.list.d/mssql-server-2025.list

curl https://packages.microsoft.com/config/ubuntu/24.04/prod.list | tee /etc/apt/sources.list.d/mssql-release.list
```

**Cài SQL Server và tools:**

```bash
apt update
apt install -y mssql-server
ACCEPT_EULA=Y apt install -y mssql-tools18 unixodbc-dev
```

**Setup SQL Server:**

```bash
/opt/mssql/bin/mssql-conf setup
```

> Chọn **4 (Express)** — miễn phí, đặt password SA mạnh

**Thêm sqlcmd vào PATH:**

```bash
echo 'export PATH="$PATH:/opt/mssql-tools18/bin"' >> ~/.bashrc
source ~/.bashrc
```

**Khởi động SQL Server:**

```bash
systemctl start mssql-server
systemctl enable mssql-server
systemctl status mssql-server
```

**Tạo database:**

```bash
sqlcmd -S localhost -U SA -No
```

```sql
CREATE DATABASE ins_classes;
GO
EXIT
```

---

## 5. Cài Java 21

```bash
apt install -y openjdk-21-jdk
java -version
```

---

## 6. Cài Node.js v24

```bash
curl -fsSL https://deb.nodesource.com/setup_24.x | bash -
apt install -y nodejs
node -v
npm -v
```

---

## 7. Cài Nginx

```bash
apt install -y nginx
systemctl enable nginx
systemctl start nginx
```

---

## 8. Cài UFW Firewall

```bash
apt install -y ufw
ufw allow 22      # SSH
ufw allow 80      # HTTP
ufw allow 443     # HTTPS
ufw allow 1433    # SQL Server (nếu cần kết nối từ ngoài)
ufw enable
ufw status
```

---

## 9. Clone Project từ GitHub

```bash
cd /opt
git clone https://github.com/<username>/<repo>.git
cd <repo>
ls
```

---

## 10. Cấu hình và Build Spring Boot

**Cấp quyền thực thi cho gradlew:**

```bash
cd /opt/<repo>/INS-Classes-BE
chmod +x gradlew
```

**Cập nhật `application.properties`:**

```bash
nano src/main/resources/application.properties
```

```properties
spring.application.name=ins-classes-be
server.servlet.context-path=/api

# Database - dùng localhost vì BE và DB cùng server
spring.datasource.url=jdbc:sqlserver://localhost:1433;database=ins_classes;encrypt=false;trustServerCertificate=true
spring.datasource.username=SA
spring.datasource.password=<SA_PASSWORD>
spring.datasource.driver-class-name=com.microsoft.sqlserver.jdbc.SQLServerDriver

# JPA / Hibernate
spring.jpa.hibernate.ddl-auto=update
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.SQLServerDialect
spring.jpa.properties.hibernate.jdbc.time_zone=Asia/Ho_Chi_Minh

# JWT
app.jwt.secret=<JWT_SECRET>
app.jwt.access-token-expiration-ms=3600000
app.jwt.refresh-token-expiration-ms=1209600000
```

**Build JAR:**

```bash
./gradlew bootJar
```

---

## 11. Chạy Spring Boot với Systemd

Tạo service file:

```bash
nano /etc/systemd/system/ins-classes.service
```

```ini
[Unit]
Description=INS Classes Spring Boot App
After=network.target mssql-server.service

[Service]
User=root
WorkingDirectory=/opt/<repo>/INS-Classes-BE
ExecStart=java -jar /opt/<repo>/INS-Classes-BE/build/libs/ins-classes-be-0.0.1-SNAPSHOT.jar
SuccessExitStatus=143
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

**Enable và start service:**

```bash
systemctl daemon-reload
systemctl enable ins-classes
systemctl start ins-classes
systemctl status ins-classes
```

**Xem log:**

```bash
journalctl -u ins-classes -f
```

---

## 12. Cấu hình và Build React FE

**Tạo file `.env`:**

```bash
cd /opt/<repo>/INS-Classes-FE
nano .env
```

```env
VITE_API_URL="https://<domain>/api"
```

**Build:**

```bash
npm install
npm run build
```

---

## 13. Cấu hình Nginx

```bash
nano /etc/nginx/sites-available/ins-classes
```

```nginx
server {
    listen 80;
    server_name <domain>;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name <domain>;

    ssl_certificate /etc/letsencrypt/live/<domain>/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/<domain>/privkey.pem;

    # Serve React FE
    location / {
        root /opt/<repo>/INS-Classes-FE/dist;
        index index.html;
        try_files $uri $uri/ /index.html;
    }

    # Proxy Spring Boot API
    location /api {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

**Enable config:**

```bash
ln -s /etc/nginx/sites-available/ins-classes /etc/nginx/sites-enabled/
rm /etc/nginx/sites-enabled/default  # xóa default nếu có
nginx -t
systemctl reload nginx
```

---

## 14. Cài SSL với Let's Encrypt

> Cần có domain trỏ về IP VPS trước (dùng DuckDNS miễn phí hoặc domain riêng)

**Setup DuckDNS (miễn phí):**
1. Vào [duckdns.org](https://duckdns.org) đăng nhập bằng Google
2. Tạo subdomain, điền IP VPS
3. Nhấn **update ip**

**Cài Certbot:**

```bash
apt install -y certbot python3-certbot-nginx
```

**Cấp chứng chỉ SSL:**

```bash
LANG=en_US.UTF-8 certbot --nginx -d <domain>
```

> Nhập email, đồng ý điều khoản → SSL được cấp tự động

---

## 15. Cấu hình Nginx với HTTPS

Sau khi có SSL, cập nhật lại Nginx config (xem bước 13) với đúng domain và reload:

```bash
nginx -t && systemctl reload nginx
```

---

## Lệnh hữu ích

```bash
# Xem status các service
systemctl status ins-classes
systemctl status mssql-server
systemctl status nginx

# Xem log BE realtime
journalctl -u ins-classes -f

# Restart BE sau khi update
systemctl restart ins-classes

# Rebuild FE sau khi update
cd /opt/<repo>/INS-Classes-FE
npm run build
systemctl reload nginx

# Kiểm tra port đang mở
ss -tlnp

# Kiểm tra RAM
free -h
```

---

## Lưu ý bảo mật

- Đổi password VPS ngay sau khi kết nối lần đầu
- Không commit file `.env` và `application.properties` chứa password lên GitHub
- Giới hạn port 1433 chỉ cho IP cần thiết nếu không dùng SQL Server từ ngoài
- SSL certificate tự động gia hạn mỗi 90 ngày qua Certbot

---

*Tài liệu này được tạo dựa trên quá trình deploy thực tế trên VPS AZVPS — Ubuntu 24.04 LTS*
