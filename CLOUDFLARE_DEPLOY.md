# Cloudflare Pages 部署 SOP

> 目标：让中国储能行业龙头企业数据库通过 Cloudflare Pages 部署，获得**全球 CDN 加速 + 国内改善访问**。
> 预计耗时：5-10 分钟。

## 前置条件

- 已注册 Cloudflare 账号（免费版即可）→ https://dash.cloudflare.com/sign-up
- 已注册 GitHub 账号（已用）→ 仓库 `Ethan-vibe-coding/china-energy-storage-db`
- 当前仓库已推送至 main 分支

## 步骤 1：登录 Cloudflare Dashboard

打开 https://dash.cloudflare.com/

## 步骤 2：创建 Pages 项目

1. 左侧菜单 → **Workers & Pages**
2. 点击右上角 **Create** → 选 **Pages** 标签 → **Connect to Git**
3. 选择 **GitHub** → 授权 Cloudflare 访问你的 GitHub 账号
4. 选 **Only select repositories** → 搜索 `china-energy-storage-db` → 选中
5. 点击 **Install & Authorize**

## 步骤 3：配置构建

进入 **Set up builds and deployments** 页面：

| 配置项 | 填写 |
|---|---|
| Project name | `china-energy-storage-db`（会得到 `china-energy-storage-db.pages.dev`） |
| Production branch | `main` |
| Build command | **留空**（纯静态无需构建） |
| Build output directory | `/`（或留空） |
| Root directory | `/`（或留空） |

点击 **Save and Deploy**

## 步骤 4：等待部署（约 1-2 分钟）

Cloudflare 会自动：
1. 拉取 GitHub 仓库代码
2. 因为没有构建命令，直接把文件部署到 Cloudflare 边缘网络
3. 生成访问 URL

## 步骤 5：访问验证

部署完成后，Cloudflare 会给你一个 URL，格式：

```
https://china-energy-storage-db.pages.dev
```

打开这个 URL 验证：
- ✅ 页面正常加载
- ✅ KPI 卡片显示（434 / 235 / 19）
- ✅ 图表正常渲染
- ✅ 筛选/搜索可用
- ✅ ⭐ 重点关注可点击

## 步骤 6（可选）：绑定自定义域名

如果有已备案的国内域名（`energy.example.com`）：

1. Pages 项目 → **Custom domains** → **Set up a custom domain**
2. 输入域名 → Cloudflare 自动添加 DNS 记录
3. 等待 SSL 证书签发（约 5-10 分钟）

## 步骤 7（可选）：国内访问优化

Cloudflare 默认海外 CDN 节点。如需改善国内访问：

1. Pages 项目 → **Settings** → **Functions** → 启用 **HTTP/3 (QUIC)**
2. **Settings** → **Build** → 设置环境变量（如需要）
3. 如果有 ICP 备案域名，可以加一层**腾讯云 CDN / 阿里云 CDN**回源 Cloudflare

## 数据更新流程（部署后）

每次更新数据：

```bash
cd C:\Users\67451\energy-storage-db
# 修改 data/companies.json
git add data/companies.json
git commit -m "data: 更新说明"
git push origin main
```

Cloudflare Pages 会**自动**检测 GitHub push，重新部署（30-60 秒）。无需人工操作。

## 监控与回滚

- **部署历史**：Pages → **Deployments** → 每个部署可查看日志、回滚到任意版本
- **实时日志**：Pages → **Logs** → 看请求、错误、性能
- **访问分析**：Pages → **Analytics** → 看 PV/UV/带宽

## 故障排查

| 问题 | 解决方案 |
|---|---|
| 页面 404 | 检查 Build output directory 是否设为 `/` |
| 数据加载失败 | 浏览器 F12 → Network → 看 `data/companies.json` 是否 200 |
| 国内访问慢 | 套一层国内 CDN，或绑定备案域名 |
| ⭐ 不保存 | 浏览器是否禁用了 localStorage |

## 三个 URL 一览

| 用途 | URL |
|---|---|
| 国外访问（Cloudflare 主） | `https://china-energy-storage-db.pages.dev` |
| 国外访问（GitHub Pages 备用） | `https://ethan-vibe-coding.github.io/china-energy-storage-db/` |
| 源码仓库 | `https://github.com/Ethan-vibe-coding/china-energy-storage-db` |
| 国内访问（如套 CDN） | `https://your-domain.com`（自绑） |

---

## 不需要 Cloudflare 的备选方案

如果想完全跳过 Cloudflare：

### 方案 X：直接用阿里云 OSS / 腾讯云 COS（国内访问最佳）

1. 开通 OSS/COS → 创建 Bucket → 开启"静态网站托管"
2. 把 `index.html` `data/` `assets/` 上传到 Bucket 根目录
3. 绑定已备案域名
4. 国内访问速度最优（1-2 秒）

### 方案 Y：用 Gitee Pages 做国内镜像

```bash
# 在 Gitee 创建同名仓库（公开）
git remote add gitee https://gitee.com/Ethan-vibe-coding/china-energy-storage-db.git
git push gitee main
# Gitee Pages → 服务 → 启动（需审核 1-3 天）
```

国内访问速度好，缺点：Gitee Pages 商业内容审核较严。
