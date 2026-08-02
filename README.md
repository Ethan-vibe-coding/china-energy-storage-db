# 中国储能行业龙头企业数据库

> 中国机电产品进出口商会 · 机械行业部  
> 数据采集：2026-08-02 · 覆盖 19 个子门类、434 家企业

## 📦 文件结构

```
储能行业企业数据库/
├── index.html              # 主页面（浏览器打开）
├── data/
│   └── companies.json      # 企业数据（替换即更新）
├── assets/
│   ├── alpine.min.js       # Alpine.js（带 SRI 校验）
│   └── chart.umd.min.js    # Chart.js（带 SRI 校验）
├── enrich_data.py          # 数据增强脚本（生成 companies.json）
├── merge_to_table.py       # 旧版：合并 5 个源 JSON → 储能行业龙头企业总表
└── README.md
```

## 🚀 快速开始

### 方式 1：本地直接打开（最简单）

**注意：浏览器可能拒绝直接 `file://` 访问 fetch，需要用本地 HTTP 服务器。**

在项目根目录运行：
```bash
python -m http.server 8000
```

浏览器打开：`http://localhost:8000/`

### 方式 2：部署到服务器

把以下 4 个文件/目录上传到任意静态托管：
- `index.html`
- `data/`
- `assets/`
- （README.md 不需要上传）

支持的部署平台：
- **Nginx**：放到 `html/` 目录即可
- **GitHub Pages**：推到 gh-pages 分支
- **阿里云 OSS / 腾讯云 COS**：上传后开启静态网站托管
- **内网服务器**：扔到 IIS / Apache 目录

## 📊 数据更新

### 完整数据更新流程

1. **更新源数据**：从 CNESA、InfoLink、Wood Mackenzie、SPIR 等获取最新榜单
2. **修改 5 个源 JSON**（`data_lithium_sodium_flow.json` 等）
3. **跑数据增强脚本**：
   ```bash
   python enrich_data.py
   ```
4. **替换 `data/companies.json`**（上传到服务器或替换本地文件）
5. **用户刷新页面**即可看到新数据（自动 fetch 最新版本）

### 增量更新（推荐）

如果只新增/修改个别企业，直接编辑 `data/companies.json` 即可，无需跑脚本。

JSON 格式示例：
```json
{
  "id": 1,
  "name": "企业全称",
  "short_name": "简称",
  "subcategories": ["锂离子电池", "储能系统集成"],
  "is_listed": true,
  "listed_status": "已上市",
  "stock_code": "SZ300750",
  "market": "A股",
  "website": "https://...",
  "hq_region": "长三角",
  "scale_text": "规模描述...",
  "position": "行业地位...",
  "export": { "summary": "出口情况..." },
  "tech_tags": ["液冷", "BMS自研"],
  "app_tags": ["大储", "工商业"]
}
```

## ✏️ 编辑功能使用

### 重点关注（⭐）

- 列表卡片/表格点击 ⭐ 即可标记
- 顶部"⭐ 我的重点关注"卡片显示总数
- 仪表盘"仅看重点"开关可只看⭐企业
- 数据保存在浏览器 localStorage

### 添加备注

- 打开企业详情（点击卡片）
- 底部"我的备注"输入框
- 失焦自动保存到 localStorage

### 添加关联企业

- 详情面板"关联企业" → "+ 添加"
- 填写：名称 / 关系类型（母公司/子公司/合资/参股/竞争对手）/ 备注

### 跨设备同步

**方式 1：导出/导入 JSON**
1. 在本机点 "📤 导出编辑" 下载 JSON
2. 邮件/U盘传到另一台设备
3. 另一台设备点 "📥 导入编辑" 加载

**方式 2：共享服务器（高级）**
- 把 `data/companies.json` 部署到团队服务器
- 所有成员共用一份基础数据
- 个性化编辑各自保存在本地

## 🖨 打印

- 顶部 "🖨 打印" 按钮（或 Ctrl+P）
- 打印样式自动隐藏：
  - 筛选器
  - 编辑按钮
  - 仪表盘
- 一页 12-20 家企业
- 建议 A4 纸张，1cm 边距

## 🔒 安全说明

- **Alpine.js 和 Chart.js** 已下载到 `assets/` 本地引用，加 SRI 校验（防 CDN 篡改）
- **Tailwind CSS** 用 Play CDN（运行时编译），**生产环境建议改本地构建**：
  ```bash
  # 安装 Tailwind CLI
  npm install -D tailwindcss
  # 生成本地 CSS
  npx tailwindcss -i ./input.css -o ./assets/tailwind.min.css --minify
  ```
  然后把 `index.html` 里的 `<script src="https://cdn.tailwindcss.com"></script>` 换成 `<link rel="stylesheet" href="assets/tailwind.min.css">`

- **localStorage 数据**：重点关注/备注只存在浏览器本地，清浏览器数据会丢失，建议定期 "📤 导出编辑" 备份

## 🐛 故障排查

| 问题 | 解决方案 |
|---|---|
| 打开页面是空白 | 浏览器控制台 (F12) 看错误；用 `python -m http.server` 启动而非双击 HTML |
| 数据加载失败 | 确认 `data/companies.json` 与 `index.html` 在同一目录 |
| ⭐ 不能保存 | 检查浏览器是否禁用了 localStorage（隐私模式可能禁用） |
| 打印时显示筛选器 | 浏览器打印预览里手动取消勾选"页眉页脚"和"背景图形" |
| 中文乱码 | 文件保存为 UTF-8；浏览器编码设为 UTF-8 |

## 📋 数据字段说明

| 字段 | 含义 |
|---|---|
| `id` | 内部唯一 ID（1-434） |
| `name` | 企业全称 |
| `subcategories` | 所属子门类（可多个） |
| `is_listed` | 是否上市 |
| `listed_status` | 已上市/拟上市/未上市 |
| `stock_code` | 股票代码（A 股 SZ/SH 开头，港股 HK 开头） |
| `market` | A股/港股/美股/欧股/北交所/新三板 |
| `hq_region` | 长三角/珠三角/京津冀/中部/西部/东北/其他 |
| `scale_text` | 规模描述（营收/产能/排名） |
| `position` | 行业地位（一句话定位） |
| `export` | 2025 出口情况 |
| `tech_tags` | 技术标签（液冷/高压级联/钠电等） |
| `app_tags` | 应用场景（户用/工商/大储/AIDC 等） |

## 📝 更新日志

- **v2026-08-02**：首版发布
  - 434 家企业 / 19 个子门类
  - 数据来源：CNESA、InfoLink、SNE Research、Wood Mackenzie、SPIR、EESA、标普信评
  - 字段：基础信息 + 出口 + 标签

---

## 反馈

商会内部反馈建议：在本目录的 `enrich_data.py` 注释里加 TODO，或直接联系数据库维护人。
