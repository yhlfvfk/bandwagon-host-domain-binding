# 搬瓦工域名绑定全流程：三步完成解析，从入手 VPS 到网站上线

买了搬瓦工 VPS，打开 KiwiVM 控制面板，搜了半天——域名在哪里绑定？

这是大多数新手遇到的第一个懵圈时刻。

其实不怪你，因为搬瓦工本身**不提供域名管理功能**，它只负责给你一台虚拟服务器。域名那边的事，得你自己去 DNS 解析平台操作。两件事分开做，合在一起才是完整的建站流程。

这篇文章就是手把手教你：搬瓦工域名怎么绑定，DNS 怎么解析，Nginx 怎么配置虚拟主机。跟着做，不需要任何基础，一步一步来，最后你能看到域名直接访问到你的网站内容。

---

## 准备工作：你需要有什么

开始之前先清单一下：

**你需要准备：**
1. 一台搬瓦工 VPS（已购买并运行中）
2. 一个域名（从阿里云、腾讯云、Namecheap、Dynadot 等注册商购买）
3. 一个 DNS 解析账户（推荐 Cloudflare 或 DNSPod，两者均免费）
4. 搬瓦工 VPS 的 IP 地址（在 KiwiVM 控制面板查看）

还没有搬瓦工 VPS？先去选一台合适的：👉 [查看搬瓦工最新套餐](https://bwh81.net/aff.php?aff=77528)

---

## 第一步：查到你的搬瓦工 VPS IP 地址

登录搬瓦工后台，点击 **Manage → Open KiwiVM**，进入控制面板。

在 Main controls 页面，你会看到 **IP Address** 字段，旁边有一串类似 `104.x.x.x` 的数字，这就是你的 VPS 公网 IP。

**记下这个 IP，接下来所有操作都围绕它展开。**

> 小提示：如果你的 IP 被封了，可以在 KiwiVM 的 "Request IP Change" 页面申请换 IP，换完再继续下面的步骤。

---

## 第二步：做域名 DNS 解析（以 Cloudflare 为例）

把域名"指向"VPS 这件事，叫做 **DNS 解析**。通俗理解：就是告诉全世界的 DNS 服务器，"有人访问 `example.com`，请把他引导到 `104.x.x.x` 这台机器"。

### 方法 A：用 Cloudflare 解析（推荐）

Cloudflare 不只是 CDN，它的免费 DNS 解析服务既快又稳，还自带防护功能。

**操作步骤：**

1. 注册 Cloudflare 账户（cloudflare.com），登录后台
2. 点击 **Add a Site**，填入你的域名，选择 **Free** 方案
3. 进入 DNS 管理页面，添加两条 **A 记录**：
   - 主机记录：`@`（代表根域名 `example.com`），记录值：你的 VPS IP
   - 主机记录：`www`（代表 `www.example.com`），记录值：同上
4. Cloudflare 会分配给你两个 **Nameserver 地址**（形如 `alice.ns.cloudflare.com`）
5. 去你的域名注册商后台，找到 **Name Server / DNS 服务器** 设置，把默认 NS 改成 Cloudflare 分配的两个地址
6. 等待生效（通常 5 分钟到几小时，很少超过 24 小时）

> **关于 CDN 开关**：Cloudflare 有个橙色云朵图标，开启代表走 CDN，灰色代表纯 DNS 解析。建站初期建议先设为灰色"DNS only"，调试好了再按需开启。

### 方法 B：用 DNSPod 解析（国内用户友好）

DNSPod 是腾讯旗下的 DNS 解析服务，国内访问稳定，智能解析支持分运营商指定 IP。

1. 注册 DNSPod 账号（dnspod.cn）并登录
2. 添加要解析的域名
3. 同样添加两条 A 记录：`@` 和 `www`，记录值均填写 VPS IP
4. DNSPod 会给出对应的 NS 服务器地址
5. 去域名注册商修改 Name Server 为 DNSPod 提供的地址

两种方法效果差不多，Cloudflare 的优势是附带 CDN 和抗攻击能力，DNSPod 的优势是国内访问更直观易懂。

---

## 第三步：在搬瓦工 VPS 上配置 Web 服务器

域名解析搞定，把流量引过来了——但 VPS 上如果什么都没跑，访问域名只会显示空白或拒绝连接。

你需要在 VPS 上安装一个 Web 服务器（Nginx 或 Apache），并告诉它：收到来自 `example.com` 的请求，应该返回什么内容。

### 安装 Nginx（推荐）

通过 SSH 连接到搬瓦工 VPS（用 PuTTY 或 Mac/Linux 终端都行），然后执行：

bash
# Debian/Ubuntu 系统
apt update
apt install nginx -y

# CentOS 系统
yum install nginx -y


### 配置虚拟主机（Server Block）

这一步是绑定域名的关键。Nginx 通过"虚拟主机"判断一个请求该交给哪个网站处理。

在 `/etc/nginx/sites-available/` 目录下新建一个配置文件：

nginx
server {
    listen 80;
    server_name example.com www.example.com;

    root /var/www/example;
    index index.html index.php;

    location / {
        try_files $uri $uri/ =404;
    }
}


然后激活配置：

bash
ln -s /etc/nginx/sites-available/example /etc/nginx/sites-enabled/
nginx -t          # 测试配置有没有语法错误
systemctl reload nginx


最后在 `/var/www/example/` 目录下放一个 `index.html` 测试文件，用浏览器访问你的域名，如果能看到内容，就说明域名绑定成功了。

### 验证是否生效

你可以用 `ping` 命令测试域名是否已经指向正确的 IP：

bash
ping example.com


如果返回的 IP 和你的 VPS IP 一致，说明 DNS 解析已经生效。

---

## 进阶技巧：配置 HTTPS（SSL 证书）

域名绑定成功之后，下一步一般是配置 HTTPS，让浏览器显示小锁头，也提升 SEO 排名。

推荐使用 **Let's Encrypt** 免费证书，配合 Certbot 一键申请：

bash
apt install certbot python3-certbot-nginx -y
certbot --nginx -d example.com -d www.example.com


按提示操作，Certbot 会自动修改 Nginx 配置，完成后你的网站就支持 HTTPS 了。

---

## 常见问题解答

**Q：域名解析了好久还访问不了？**
A：先检查 DNS 是否生效，用 `ping example.com` 看 IP 对不对。再检查 Nginx 是否启动，用 `systemctl status nginx` 确认服务在跑。最后检查防火墙，确保 80 和 443 端口没被封。

**Q：搬瓦工控制面板里有没有域名管理功能？**
A：没有。KiwiVM 是 VPS 管理面板，不提供域名注册或 DNS 管理功能。域名相关的所有操作都在域名注册商和 DNS 解析服务商那边进行。

**Q：一台搬瓦工 VPS 能绑定多个域名吗？**
A：完全可以。Nginx 的虚拟主机支持在同一台 VPS 上跑多个网站，每个网站对应不同的域名和不同的目录，各自独立互不干扰。

**Q：用宝塔面板会不会更简单？**
A：确实简单很多。宝塔面板提供图形界面操作，添加站点、绑定域名、配置 SSL 都能点点鼠标搞定，适合不想手敲命令的朋友。

---

## 搬瓦工 VPS 套餐选购指南

建站的话，搬瓦工选哪个套餐？这里帮你梳理一下，从便宜到顶配：

| 套餐系列 | 内存 | 硬盘 | 月流量 | 带宽 | 价格 | 线路 | 购买 |
|---|---|---|---|---|---|---|---|
| KVM 入门套餐 A | 1 GB | 20 GB SSD | 1 TB | 1 Gbps | $49.99/年 | CN2 GT |  [立即购买](https://bwh81.net/aff.php?aff=77528&pid=57) |
| KVM 入门套餐 B | 2 GB | 40 GB SSD | 2 TB | 1 Gbps | $52.99/半年 | CN2 GT |  [立即购买](https://bwh81.net/aff.php?aff=77528&pid=58) |
| CN2 GIA-E 套餐 A | 1 GB | 20 GB SSD | 1 TB | 2.5 Gbps | $49.99/季 / $169.99/年 | CN2 GIA 三网 |  [立即购买](https://bwh81.net/aff.php?aff=77528&pid=87) |
| CN2 GIA-E 套餐 B | 2 GB | 40 GB SSD | 2 TB | 2.5 Gbps | $89.99/季 / $299.99/年 | CN2 GIA 三网 |  [立即购买](https://bwh81.net/aff.php?aff=77528&pid=88) |
| 香港 CN2 GIA 套餐 A | 2 GB | 40 GB SSD | 500 GB | 1 Gbps | $89.99/月 / $899.99/年 | 香港直连 CN2 GIA |  [立即购买](https://bwh81.net/aff.php?aff=77528&pid=95) |
| 香港 CN2 GIA 套餐 B | 4 GB | 80 GB SSD | 1 TB | 1 Gbps | $155.99/月 / $1559.99/年 | 香港直连 CN2 GIA |  [立即购买](https://bwh81.net/aff.php?aff=77528&pid=96) |

> **优惠码**：`BWHCGLUKKB`，全场循环 6.77% 折扣，结账时填入即可。

**怎么选？**

- **刚学 Linux，第一次玩 VPS**：买 KVM 入门套餐，年付 $49.99，$46 多就能玩一年，足够了。
- **正经建站、国内访问速度有要求**：选 CN2 GIA-E 套餐，三网 CN2 GIA 回程，晚高峰依然稳。季付 $49.99，灵活好用，性价比最高。
- **对延迟极度敏感、不差钱**：香港 CN2 GIA 套餐，延迟低到 10ms 级别，企业级体验。

👉 [点这里查看搬瓦工全部套餐](https://bwh81.net/aff.php?aff=77528)

---

## 总结

搬瓦工域名绑定，本质上只有三件事：

1. **查 IP**：在 KiwiVM 控制面板找到你的 VPS 公网 IP
2. **解析 DNS**：去 Cloudflare 或 DNSPod 添加 A 记录，把域名指向这个 IP
3. **配置 Web 服务器**：安装 Nginx，写好 server_name，告诉 VPS 该怎么处理这个域名的请求

三步搞定，没有魔法。等 DNS 生效，打开浏览器输入域名，看到你自己的页面出现那一刻，还挺有成就感的。

如果还没有搬瓦工 VPS，👉 [点这里查看最新套餐](https://bwh81.net/aff.php?aff=77528)，入门套餐年付不到 50 美元，支持支付宝，几分钟下单搞定。
