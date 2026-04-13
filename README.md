# Vidu批量生成工具 - 后台管理系统

## 🚀 快速部署到公网

### 方式一：部署到 Render.com（免费，推荐）

**步骤：**

1. 注册 Render 账号：https://render.com（可以用GitHub登录）

2. 将 `vidu-admin` 文件夹上传到 GitHub 仓库

3. 在 Render 创建新的 Web Service：
   - 选择你的 GitHub 仓库
   - Build Command: `npm install`
   - Start Command: `npm start`
   - 添加环境变量：
     - `ADMIN_USER` = 你的管理员用户名
     - `ADMIN_PASS` = 你的管理员密码

4. 点击 Deploy，等待部署完成

5. 部署成功后会获得一个网址，如：`https://vidu-admin.onrender.com`

6. 修改插件配置：
```javascript
const AUTH_CONFIG = {
  loginUrl: 'https://vidu-admin.onrender.com/api/login',
  verifyUrl: 'https://vidu-admin.onrender.com/api/verify',
  storageKey: 'vidu_auth_data'
};
```

---

### 方式二：部署到 Railway（免费额度）

1. 访问：https://railway.app
2. 用 GitHub 登录
3. 新建项目 → 从 GitHub 仓库部署
4. 添加环境变量：
   - `ADMIN_USER` = 管理员用户名
   - `ADMIN_PASS` = 管理员密码
5. 部署完成后获得网址

---

### 方式三：部署到自己的云服务器

**前提：有云服务器（阿里云、腾讯云、华为云等）**

```bash
# 1. 上传文件到服务器
scp -r vidu-admin root@你的服务器IP:/root/

# 2. SSH登录服务器
ssh root@你的服务器IP

# 3. 安装Node.js（如果没有）
curl -fsSL https://rpm.nodesource.com/setup_18.x | sudo bash -
sudo yum install -y nodejs

# 4. 安装pm2
npm install -g pm2

# 5. 启动服务
cd /root/vidu-admin
npm install
pm2 start server.js --name vidu-admin

# 6. 设置开机自启
pm2 startup
pm2 save

# 7. 开放端口（如果是云服务器需要在安全组开放端口）
# 或使用nginx反向代理80端口
```

**使用环境变量设置管理员账号：**
```bash
export ADMIN_USER="your_admin"
export ADMIN_PASS="your_password"
pm2 restart vidu-admin
```

---

### 方式四：内网穿透（本地运行，外网访问）

**使用 ngrok：**

1. 注册 ngrok：https://ngrok.com

2. 下载并解压 ngrok

3. 本地启动后台：
```bash
cd vidu-admin
node server.js
```

4. 另开终端，启动 ngrok：
```bash
ngrok http 3000
```

5. 获得公网地址，如：`https://xxxx.ngrok.io`

---

## 本地测试

```bash
cd vidu-admin
node server.js
```

访问：http://localhost:3000

默认管理员账号：
- 用户名：`admin`
- 密码：`admin123`

---

## 插件配置

修改 `vidu-batch-plugin/content.js`：

```javascript
const AUTH_CONFIG = {
  loginUrl: 'https://你的域名/api/login',
  verifyUrl: 'https://你的域名/api/verify',
  storageKey: 'vidu_auth_data'
};
```

---

## API 接口

### 用户登录
```
POST /api/login
Body: { "username": "xxx", "password": "xxx" }
Response: { "success": true, "token": "xxx", "expireTime": 123456789 }
```

### 验证Token
```
POST /api/verify
Headers: Authorization: Bearer {token}
Response: { "success": true, "valid": true }
```

---

## 文件说明

```
vidu-admin/
├── server.js      # 后端服务
├── index.html     # 管理界面
├── package.json   # 依赖配置
├── README.md      # 使用说明
└── data.json      # 数据文件（运行后生成）
```

---

## 注意事项

1. **修改管理员密码**：部署后立即修改默认密码
2. **数据备份**：定期备份 `data.json` 文件
3. **HTTPS**：生产环境建议使用 HTTPS
4. **端口开放**：确保服务器防火墙/安全组开放对应端口
