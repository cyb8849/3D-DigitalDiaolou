# 部署与运维说明

## 站点信息

| 项 | 值 |
|---|---|
| 公网地址 | http://118.89.24.104/ （2026-12-04 迁移；旧机 43.138.129.208 / lhins-q4ul237p 已不可用） |
| 实例 ID | lhins-1rtxezc3（广州三区 · 4C4G · 40G SSD · 3Mbps） |
| 系统 | OpenCloudOS 9.6 + nginx 1.29.8（宝塔面板自动安装，配置在 `/www/server/nginx/`） |
| 站点根目录 | `/www/wwwroot/diaolou` |
| nginx 配置 | `/www/server/panel/vhost/nginx/diaolou.conf` |
| 访问日志 | `/www/wwwlogs/diaolou.log` |
| 错误日志 | `/www/wwwlogs/diaolou.error.log` |

目录结构：`index.html`、`vendor/`（three.js + 控件 + Meshopt 解码器，共 4 个文件）、`models/`（5 个完整 glb，合计 23.7MB）、`models/lod/`（5 个精简 glb，合计 1.7MB）、`assets/`（18 张 webp），站点约 30MB。

首屏两阶段加载（2026-12-04 更新）：概览先只请求 `models/lod/` 精简版（合计约 1.7MB），聚焦某座楼时才按需加载完整模型，大幅降低首屏等待。任一阶段失败静默降级。

模型经 Meshopt 几何压缩 + 1024px WebP 纹理（2026-10-23 更换鹰扬堂 V13 高模：88MB → 8.5MB）。彰德阁为纯色材质无贴图，Blender 5.0.1 导出 → 剔除 Studio_Ground 地面 → meshopt 压缩（38.5MB → 3.3MB，2026-11-04）。客户端需先加载 `vendor/meshopt_decoder.js` 并 `loader.setMeshoptDecoder()`，缺这一步模型会解码失败并回退成体块。


## nginx 关键配置

- `try_files $uri $uri/ /index.html`：页面走单页回退
- 静态资源单独 location：`try_files $uri =404`，缺失资源返回真 404（不会回退成 HTML）
- gzip：HTML / JS / CSS / JSON / SVG，three.js 从 589KB 压到 151KB
- 缓存：静态资源 30 天；`index.html` 明确 no-cache，保证更新即时生效
- `favicon.ico` 返回 204，避免回落到首页

## 如何更新内容

### 方式一：宝塔面板上传（最省事，适合改文案）
1. 宝塔面板 → 文件 → `/www/wwwroot/diaolou`
2. 直接编辑或上传覆盖，静态文件无需重启

### 方式二：git 拉取（适合多文件改动）
前提是本地已把改动推到 GitHub（`cyb8849/3D-DigitalDiaolou`）。

```bash
cd /www/wwwroot/diaolou
git init && git remote add origin https://github.com/cyb8849/3D-DigitalDiaolou.git
git fetch origin main && git checkout -f origin/main
```

注意：首次执行会覆盖服务器上的文件，确保远端已是最新版本。

> 实测（2026-10-22）服务器出口访问 GitHub 经常超时，`git fetch` 可能卡住失败；此时改用方式三。
>
> **2026-12-04 新机实测**：`git fetch` 不通但 `curl https://codeload.github.com/cyb8849/3D-DigitalDiaolou/tar.gz/refs/heads/main` 可整仓下载（13MB 压缩包约 2 分钟），解压后 `cp -r` 到站点目录最省事。注意 GitHub raw/tar 返回 LF 换行，md5 与本地 CRLF 工作区不同，比较时用 `git show HEAD:<file> | md5sum` 作基准。

### 方式三：临时中转（本机无法直连 GitHub 时）
1. 在 WorkBuddy 里临时发布项目，拿到带 `sharecode` 的链接
2. 在服务器上按文件逐个拉取：
   ```bash
   curl -sS -o /tmp/x.glb "https://<host>/models/x.glb?sharecode=<code>"
   ```
3. 拷进站点目录后，立即下线临时发布

> TAT 远程命令对「上传/接收」类操作有安全拦截（写脚本、自建监听、WebDAV PUT 均被拒），所以不能用它传文件，只能用服务器主动下载。

## 已验证

- 首页 200（117,252B，2026-10-22 压缩模型版本）
- `models/*.glb` 三个文件与本地 **md5 完全一致**（4 个合计 20.4MB；瑞莲楼 9.7MB、鹰扬堂 8.5MB 为最大两座）
- `vendor/*.js`、`assets/*.webp` 与本地 md5 一致
- gzip 生效：index 117KB → 32KB，three.js 589KB → 151KB
- 缺失静态资源返回 404，favicon 返回 204
- 覆盖部署前旧文件已备份至服务器 `/root/diaolou-bak-20261022230837`

## 已知限制

1. **无 HTTPS**：没有绑定域名，无法申请证书。接入域名后可一键开 Let's Encrypt。
2. **模型压缩后仍受出网带宽限制**：服务器出网约 4Mbps，最大的 `ruilianlou.glb`（9.7MB）约 19 秒、`yingyangtang.glb`（8.5MB）约 17 秒可下完；首屏同时预载五座约 23.7MB，约 48 秒。建议改为进入聚焦模式时按需加载对应模型。
3. **宝塔面板端口 41287 对全网开放**：建议在轻量云防火墙里限制为自己的固定 IP。
4. **8080 端口开放但无服务**（原 Spring Boot 用途）：不用可在防火墙关闭。

## 常用命令

```bash
nginx -t                          # 校验配置
nginx -s reload                   # 热加载
tail -f /www/wwwlogs/diaolou.log  # 看访问日志
du -sh /www/wwwroot/diaolou       # 看站点体积
```
