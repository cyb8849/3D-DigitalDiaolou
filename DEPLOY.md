# 部署与运维手册 · 洛场村碉楼群 3D 展示

> 最后更新：2026-12-05（迁移至新服务器后完整梳理）
> 本文档是唯一部署真相源，所有命令均已在实际环境中验证通过。

---

## 一、站点概况

| 项 | 值 |
|---|---|
| 公网地址 | http://118.89.24.104/ |
| 实例 | `lhins-1rtxezc3`（广州三区 · 4C4G · 40G SSD · 3Mbps） |
| 系统 | OpenCloudOS 9.6 + 宝塔面板 |
| Web 服务 | nginx 1.30.8（宝塔自带，**不是** yum 安装的版本） |
| nginx 二进制 | `/www/server/nginx/sbin/nginx` |
| nginx 主配置 | `/www/server/nginx/conf/nginx.conf` |
| 站点配置 | `/www/server/panel/vhost/nginx/diaolou.conf` |
| 站点根目录 | `/www/wwwroot/diaolou` |
| 访问日志 | `/www/wwwlogs/access.log`（全局默认，未单独分离） |
| 代码仓库 | https://github.com/cyb8849/3D-DigitalDiaolou |

历史实例 `lhins-q4ul237p` / `43.138.129.208` 已失效，仅作历史参考。

### 站点目录结构（约 30MB）

```
/www/wwwroot/diaolou/
├── index.html                单页应用（约 136KB，含全部样式与逻辑）
├── vendor/                   第三方库，4 个文件 / 744KB
│   ├── three.min.js
│   ├── GLTFLoader.js
│   ├── OrbitControls.js
│   └── meshopt_decoder.js    ★ 必须存在，缺了压缩模型会解码失败回退体块
├── models/                   完整模型，5 个 / 23.7MB
│   ├── feijilou.glb
│   ├── yingyangtang.glb
│   ├── zhangbaijiashu.glb
│   ├── ruilianlou.glb
│   └── zhangdege.glb
├── models/lod/               概览精简模型，5 个 / 1.7MB
└── assets/                   图片，18 张 WebP / 3.6MB
```

### 模型加载策略（两阶段）

首屏只请求 `models/lod/` 精简版（合计 1.7MB），概览中直接顶替占位体块；用户聚焦某座楼时才按需拉取对应的完整模型（最大 9.7MB），下载期间先显示精简版，就绪后无缝替换。任一阶段失败都静默降级，不会白屏。

压缩链路：Blender 导出 → 剔除无关节点（如摄影棚地面）→ `gltf-transform` meshopt 几何压缩 + WebP 1024 纹理。客户端依赖 `vendor/meshopt_decoder.js`。

---

## 二、部署架构

```
本地开发（Windows / PyCharm）
   │  ① git commit + push
   ▼
GitHub  cyb8849/3D-DigitalDiaolou
   │  ② 服务器主动下载整仓 tar.gz
   ▼
服务器 /tmp → 解压 → 备份 → 覆盖 /www/wwwroot/diaolou
   │  ③ 宝塔 nginx 直接提供静态文件（无需构建）
   ▼
用户浏览器 http://118.89.24.104/
```

没有构建步骤，全部是静态文件。**改完即生效**，唯一需要处理的是浏览器/nginx 缓存。

---

## 三、标准部署流程（7 步）

### Step 1 · 本地自检

```bash
cd D:/idea/workspace/3D-DigitalDiaolou
git status                 # 确认要发布的改动
git diff --stat            # 看改动规模
```

改动涉及模型时，本地起服务 + 截图确认能正常渲染：

```bash
python -m http.server 8765 --bind 127.0.0.1
# 浏览器打开 http://127.0.0.1:8765/index.html 检查
```

### Step 2 · 提交并推送

```bash
git add index.html models/ assets/ vendor/ DEPLOY.md
git commit -m "说明本次改动"
git push origin main
```

> **push 经常 502**（本机代理不稳），要带重试：
> ```bash
> for i in 1 2 3 4 5 6; do
>   out=$(git push origin main 2>&1)
>   if [ $? -eq 0 ]; then echo "$out" | tail -1; break; fi
>   echo "retry $i: $(echo "$out" | tail -1)"; sleep 10
> done
> ```
> 注意不能用 `git push | tail -1` 判断成败——管道的退出码取自 `tail`，永远是 0。

### Step 3 · 服务器下载整仓

在服务器上执行（通过轻量云远程命令）：

```bash
cd /tmp
curl -sSL -o diaolou.tar.gz \
  https://codeload.github.com/cyb8849/3D-DigitalDiaolou/tar.gz/refs/heads/main
ls -lh diaolou.tar.gz && gzip -t diaolou.tar.gz
```

- 约 14MB，耗时 1—3 分钟（GitHub 出口可用，但比国内慢）
- 下载超过 1 分钟会转为后台任务，用任务查询工具看状态
- **`git fetch` 在这台机器上会超时，但 codeload 可用**，所以走压缩包

### Step 4 · 备份现有站点

```bash
cp -a /www/wwwroot/diaolou /root/diaolou-bak-$(date +%Y%m%d-%H%M%S)
```

约 30MB，秒级完成。**每次覆盖前都要做**，回滚全靠它。

### Step 5 · 解压覆盖

```bash
rm -rf /tmp/diaolou && mkdir /tmp/diaolou
tar xzf /tmp/diaolou.tar.gz -C /tmp/diaolou
cp -r /tmp/diaolou/3D-DigitalDiaolou-main/. /www/wwwroot/diaolou/
chown -R www:www /www/wwwroot/diaolou      # 属主必须是 www，否则 nginx 无权读取
```

> `cp -r` 覆盖但**不会删除**服务器上多出来的旧文件。如果本次删除了文件，需要手动清理。

### Step 6 · 文件校验

关键文件逐一比对 md5，基准取 **git 仓库里的版本**（不是本地工作区，原因见「坑 4」）：

本地：
```bash
cd D:/idea/workspace/3D-DigitalDiaolou
for f in index.html models/*.glb models/lod/*.glb vendor/*.js; do
  printf "%-40s " "$f"; git show HEAD:"$f" | md5sum | cut -d' ' -f1
done
```

服务器：
```bash
cd /www/wwwroot/diaolou && md5sum index.html models/*.glb models/lod/*.glb vendor/*.js
```

两边**逐行一致**才算传输完整。

### Step 7 · 线上验证

```bash
# 首页
curl -s -o /dev/null -w "%{http_code} %{size_download}B\n" http://118.89.24.104/

# 静态资源
curl -s -o /dev/null -w "%{http_code} %{size_download}B\n" http://118.89.24.104/models/lod/zhangdege.glb

# 行为校验：缺失资源必须 404、favicon 必须 204
curl -s -o /dev/null -w "%{http_code}\n" http://118.89.24.104/models/nope.glb
curl -s -o /dev/null -w "%{http_code}\n" http://118.89.24.104/favicon.ico

# gzip 是否生效
curl -s -H "Accept-Encoding: gzip" -o /dev/null -w "%{size_download}B\n" http://118.89.24.104/index.html
```

最后用浏览器打开线上地址，确认模型正常渲染、无控制台报错。

---

## 四、按改动类型选最小流程

| 场景 | 需要传输 | 流程 |
|---|---|---|
| **A. 只改 index.html**（文案/样式/交互） | 1 个文件 136KB | 整仓下载仍然最省事（解压覆盖即可），也可以只从 GitHub raw 拉单文件覆盖 |
| **B. 换/加模型** | 模型文件 | 记得同步更新 `BUILDING_MODELS` 里的 URL 并加 `?v=日期` 破缓存 |
| **C. 大改版**（多文件） | 整仓 | 走完整 7 步 |

只拉单个文件时（服务器上）：

```bash
curl -sS -o /www/wwwroot/diaolou/index.html \
  https://raw.githubusercontent.com/cyb8849/3D-DigitalDiaolou/main/index.html
```

> 单文件方式只适合 HTML/JS/配置这类小文件。模型一律建议整仓，避免漏文件。

---

## 五、首次部署（从零建站）

新机器只需四步。

**1. 确认 Web 服务**

宝塔镜像会自动装好 nginx，用宝塔自带的那套：

```bash
/www/server/nginx/sbin/nginx -v          # 有版本输出即可
systemctl status nginx                    # 应为 active (BT Panel)
```

不要用 `yum install nginx`：宝塔在 `/etc/yum.conf` 里 exclude 了 nginx，而且装出来的版本会和宝塔的抢 80 端口。

**2. 建站点目录并放文件**

```bash
mkdir -p /www/wwwroot/diaolou
cd /tmp && curl -sSL -o d.tar.gz https://codeload.github.com/cyb8849/3D-DigitalDiaolou/tar.gz/refs/heads/main
tar xzf d.tar.gz -C /tmp && cp -r /tmp/3D-DigitalDiaolou-main/. /www/wwwroot/diaolou/
chown -R www:www /www/wwwroot/diaolou
```

**3. 写站点配置**

`/www/server/panel/vhost/nginx/diaolou.conf` 内容见下一节。写完校验并重载：

```bash
/www/server/nginx/sbin/nginx -t && systemctl reload nginx
```

**4. 放通防火墙**

轻量云控制台防火墙需放通 80（HTTP）与 443（HTTPS），否则公网访问不通。

---

## 六、nginx 站点配置

`/www/server/panel/vhost/nginx/diaolou.conf`：

```nginx
server {
    listen 80;
    server_name _;
    root /www/wwwroot/diaolou;
    index index.html;

    location = /index.html {
        add_header Cache-Control "no-cache, no-store, must-revalidate";
        try_files $uri =404;
    }
    location = /favicon.ico {
        access_log off;
        log_not_found off;
        return 204;
    }
    location ~* \.(glb|webp|js|jpg|png|css|svg|json)$ {
        add_header Cache-Control "public, max-age=2592000";
        try_files $uri =404;
    }
    location / {
        try_files $uri $uri/ /index.html;
    }
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_types text/css application/javascript application/json image/svg+xml;
}
```

设计要点：

- **`index.html` 不缓存**：改完立刻生效
- **静态资源缓存 30 天**：代价是换模型必须改 URL（加 `?v=`）
- **静态资源缺失返回真 404**：否则 glb 404 会回退成 HTML，three.js 解析报错难以排查
- **`favicon` 返回 204**：避免回落到首页
- `gzip_types` 不写 `text/html`——nginx 默认就压缩 HTML，重复写会有 duplicate MIME 警告

---

## 七、回滚

```bash
# 查看可用备份
ls -d /root/diaolou-bak-*

# 回滚（覆盖式）
rm -rf /www/wwwroot/diaolou
cp -a /root/diaolou-bak-20261204 /www/wwwroot/diaolou
chown -R www:www /www/wwwroot/diaolou
```

静态站点无需重启服务。回滚后同样要跑一遍 Step 7 验证。

---

## 八、坑与排查

**1. 远程命令不能传文件**
TAT 对「上传/接收」类操作有安全拦截：写脚本执行、自建 socket 接收端、WebDAV PUT 全部被拒。可行的只有让**服务器主动下载**（curl / wget 出站），或者宝塔面板手动上传。

**2. `git push` 502**
本机代理不稳，脚本里配 5–6 次重试即可。判断成败不能用管道，见 Step 2。

**3. `git fetch` 超时，但 codeload 可用**
这台机器拉 GitHub 仓库走 `git` 协议会卡住，`curl codeload.../tar.gz` 却能稳定下载。优先用压缩包。

**4. md5 对不上 ≠ 传输坏了**
仓库存 LF、本地工作区是 CRLF，直接比本地文件永远不一致。基准要用 `git show HEAD:<file> | md5sum`。

**5. 宝塔 nginx 会抢占 80 端口**
宝塔面板可能在你操作期间自动启动它自己的 nginx，把先前启动的实例挤掉，表现为首页变回「没有找到站点」。确认运行的是 `/www/server/nginx/sbin/nginx`，且 `systemctl cat nginx` 显示 BT Panel。

**6. 服务器内 `curl 127.0.0.1` 会命中宝塔状态页**
宝塔自带 `phpfpm_status.conf` 里有 `server_name 127.0.0.1`，本机自检会返回「没有找到站点」页面。**这不影响公网访问**，自检一律用公网 IP。

**7. 缓存导致老访客看到旧模型**
静态资源缓存 30 天。换模型必须改 URL 加版本号：`models/xxx.glb?v=20261204`。

**8. 远程命令报错但命令其实已执行**
偶尔返回「Private Executor operation failed」，但命令已经下发。此时盲目重试会产生重复进程（曾出现两个 curl 同时下载同一文件）。先查进程和文件状态，再决定是否重试。

**9. 大模型首屏慢**
已通过 LOD 两阶段加载解决：首屏 1.7MB，完整模型按需加载。

**10. 本地无头浏览器验证时 http 被升级成 https**
新版 Edge 无头模式会自动把 http 升级到 https，导致 `ERR_BLOCKED_BY_CLIENT`。截图脚本需加 `--disable-features=HttpsUpgrades` 等参数，或改用 puppeteer-core 驱动。

---

## 九、常用命令

```bash
# 服务
/www/server/nginx/sbin/nginx -t              # 校验配置
systemctl reload nginx                        # 热重载
systemctl status nginx                        # 查看状态（应为 BT Panel）

# 排查
tail -f /www/wwwlogs/access.log               # 访问日志
ss -tlnp | grep ':80'                         # 谁在占用 80
du -sh /www/wwwroot/diaolou                   # 站点体积

# 站点文件
ls -la /www/wwwroot/diaolou/models/lod/       # 检查 LOD 是否齐全
md5sum /www/wwwroot/diaolou/index.html        # 单文件校验
```

---

## 十、已知限制与后续优化

1. **无 HTTPS**：未绑定域名，无法申请证书。接入域名后可开 Let's Encrypt，参考专家 `ssl-certificate` 流程。
2. **出网带宽 3Mbps**：完整模型最大 9.7MB，聚焦时约需 25 秒下载，期间显示精简版。
3. **宝塔面板端口对公网开放**：建议在轻量云防火墙中限制为自己的固定 IP。
4. **静态资源删除需手动清理**：`cp -r` 只覆盖不删除，移除文件后要手动 `rm`。
