# GitHub Pages 部署（3 分钟）

> 下文按钮按 GitHub 汉化插件的中文界面写，括号内为英文原名；汉化版本不同时按英文位置找。

本仓库根目录已经有 `index.html`，且是纯静态单文件，不需要构建。

## 方法 A：GitHub 网页上传（最省事）

1. 注册 / 登录 GitHub。
2. 右上角 **+ → 新建仓库（New repository）**。
3. **仓库名称（Repository name）**填 `energy-epoch`（可换）；选择 **公开（Public）**；不要勾选自动生成 README；点击 **创建仓库（Create repository）**。
4. 不要直接在仓库首页拖文件夹！先打开上传页：
   `https://github.com/你的用户名/energy-epoch/upload/main`，再点 **添加文件（Add file） → 上传文件（Upload files）**。
5. 在当前文件夹按 `Ctrl+A` 选中所有内容（不要选整个文件夹本身），拖进上传页的虚线区域；点击 **提交更改（Commit changes）**。
   - 根目录必须直接出现 `index.html`，不能是 `代码仓库/index.html`。
   - 不要上传 `04_报名信息.txt` 或任何含学号、手机号的表格。
6. 仓库 **设置（Settings） → 页面（Pages）**：
   - **构建和部署（Build and deployment） → 来源（Source）** 选 **从分支部署（Deploy from a branch）**
   - **分支（Branch）** 选 **main**，目录选 **根目录（/(root)）**，点击 **保存（Save）**
7. 等 1–2 分钟，页面顶部会出现：
   `https://你的用户名.github.io/energy-epoch/`
8. 手机 4G + 无痕窗口打开，确认首屏、3D 和按钮都正常。

## 方法 B：GitHub Desktop（适合以后更新）

1. 安装 GitHub Desktop，登录。
2. **文件（File） → 克隆仓库（Clone repository）**，选择 `energy-epoch`，选一个本地目录，点击 **克隆（Clone）**。
3. 打开本目录，按 `Ctrl+A` 复制全部内容，粘贴到克隆下来的 `energy-epoch` 目录，选择合并/替换。
4. 写 **提交信息（Commit message）** → **提交到 main（Commit to main）** → **推送到 origin（Push origin）**。
5. 刷新 GitHub，确认根目录直接是 `index.html`；再按方法 A 的第 6–8 步开启 Pages。

## 方法 C：命令行

```bash
cd 代码仓库
git init
git add .
git commit -m "v1.0: Energy Epoch — 3D coal specimen and hybrid particles"
git branch -M main
git remote add origin https://github.com/你的用户名/energy-epoch.git
git push -u origin main
```

然后在 GitHub 的 **设置（Settings） → 页面（Pages）** 里选 `main` / **根目录**。

## 验收

- [ ] 链接在无痕窗口能直接打开，不需要登录
- [ ] 手机 4G 打开，首屏 5 秒内出现
- [ ] 3D 煤标本可拖拽，按钮可点
- [ ] 控制台没有红色报错
- [ ] 页面里的链接都指向公开页面，没有 `C:\...` 或 `file://`
- [ ] 把在线链接填回比赛报名信息和邮件正文

> 提示：GitHub Pages 免费、稳定、HTTPS，且仓库本身就是过程材料，适合比赛长期展示。
