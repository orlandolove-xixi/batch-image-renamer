# 批量图片重命名工具 - 部署指南

本指南将帮助您将批量图片重命名工具部署到互联网上，使其成为一个可访问的网址。

## 准备工作

确保您的项目包含以下文件：
- `index.html` - 主要应用程序文件
- `.gitignore` - Git忽略文件
- `README.md` - 项目说明文档
- `package.json` - 项目配置文件
- `404.html` - 路由修复文件
- `CNAME.template` - 自定义域名模板文件（可选）

## 部署方法

### 方法一：使用GitHub Pages（推荐，免费，图形界面操作）

这是最简单的方法，只需要几个简单的步骤，不需要安装复杂的工具。

**步骤 1: 下载GitHub Desktop应用程序**
1. 访问 [GitHub Desktop官网](https://desktop.github.com/)
2. 点击 "Download for Windows" 下载安装程序
3. 安装GitHub Desktop并启动它
4. 使用您的GitHub账户登录

**步骤 2: 创建本地仓库并上传项目**
1. 在GitHub Desktop中，点击 "File" → "New Repository"
2. 在 "Name" 字段中输入 "batch-image-renamer"
3. 在 "Local path" 字段中，点击 "Browse" 并选择您的项目文件夹 `f:\桌面\batch-image-renamer`
4. 确保 "Initialize this repository with a README" 选项已勾选（如果未勾选也没关系，我们已经有README文件）
5. 点击 "Create Repository"
6. 现在您可以看到项目文件已经显示在GitHub Desktop中
7. 在左下角的 "Summary" 框中输入 "Initial commit"
8. 点击 "Commit to main"

**步骤 3: 将仓库推送到GitHub**
1. 点击顶部的 "Publish repository" 按钮
2. 确保 "Keep this code private" 选项已勾选（如果您想让仓库公开，可以取消勾选）
3. 点击 "Publish Repository"

**步骤 4: 启用GitHub Pages**
1. 访问 [GitHub](https://github.com/) 并登录您的账户
2. 找到您刚刚创建的 "batch-image-renamer" 仓库并点击进入
3. 点击 "Settings" 选项卡
4. 在左侧菜单中选择 "Pages"
5. 在 "Build and deployment" 部分：
   - 将 "Source" 设置为 "Deploy from a branch"
   - 将 "Branch" 设置为 "main" 和 "/ (root)"
6. 点击 "Save"
7. 等待几分钟，GitHub Pages会自动部署您的网站
8. 部署完成后，页面顶部会显示您的网站URL（格式通常为：`https://[您的用户名].github.io/batch-image-renamer`）

**替代方式：直接在GitHub网站上传文件（无需安装任何软件）**
如果您不想安装GitHub Desktop，也可以直接在GitHub网站上创建仓库并上传文件：
1. 访问 [GitHub](https://github.com/) 并登录您的账户
2. 点击右上角的 "+" 图标，选择 "New repository"
3. 填写仓库名称 "batch-image-renamer"，选择公开或私有
4. 点击 "Create repository"
5. 在仓库页面，点击 "Add file" → "Upload files"
6. 将所有项目文件拖拽到页面上
7. 输入提交信息 "Initial commit"，然后点击 "Commit changes"

**步骤 3: 启用GitHub Pages**
1. 在仓库页面，点击 "Settings" 选项卡
2. 在左侧菜单中选择 "Pages"
3. 在 "Build and deployment" 部分：
   - 将 "Source" 设置为 "Deploy from a branch"
   - 将 "Branch" 设置为 "main" (或 "master") 和 "/ (root)"
4. 点击 "Save"
5. 等待几分钟，GitHub Pages会自动部署您的网站
6. 部署完成后，页面顶部会显示您的网站URL（格式通常为：`https://[您的用户名].github.io/[仓库名称]`）

### 方法二：使用Vercel（免费，支持自动部署）

**步骤 1: 准备工作**
1. 确保您的项目已上传到GitHub仓库

**步骤 2: 部署到Vercel**
1. 访问 [Vercel](https://vercel.com/) 并使用GitHub账户登录
2. 点击 "New Project"
3. 在 "Import Git Repository" 部分，搜索并选择您的仓库
4. 点击 "Import"
5. 在 "Configure Project" 页面，保持所有默认设置
6. 点击 "Deploy"
7. 等待部署完成，Vercel会提供一个URL让您访问网站

### 方法三：使用Netlify（免费，支持自动部署）

**步骤 1: 准备工作**
1. 确保您的项目已上传到GitHub仓库

**步骤 2: 部署到Netlify**
1. 访问 [Netlify](https://www.netlify.com/) 并使用GitHub账户登录
2. 点击 "New site from Git"
3. 选择 "GitHub"，然后授权Netlify访问您的仓库
4. 搜索并选择您的项目仓库
5. 保持所有默认设置，然后点击 "Deploy site"
6. 等待部署完成，Netlify会提供一个URL让您访问网站

## 自定义域名设置（可选）

如果您想使用自己的域名而不是平台提供的URL，可以按照以下步骤设置：

### 对于GitHub Pages
1. 在您的域名注册商处，添加一个CNAME记录，指向 `[您的用户名].github.io`
2. 在GitHub仓库中，创建一个名为 `CNAME` 的文件（注意没有扩展名）
3. 在文件中输入您的域名（如 `your-custom-domain.com`）
4. 提交并推送更改
5. 在GitHub Pages设置中，输入您的自定义域名并保存

### 对于Vercel
1. 在Vercel项目页面，点击 "Settings" → "Domains"
2. 输入您的域名，然后点击 "Add"
3. 按照Vercel提供的DNS配置说明，在您的域名注册商处添加相应的记录

### 对于Netlify
1. 在Netlify项目页面，点击 "Domain settings" → "Add custom domain"
2. 输入您的域名，然后点击 "Save"
3. 按照Netlify提供的DNS配置说明，在您的域名注册商处添加相应的记录

## 注意事项

1. 该工具是纯前端应用，所有数据处理都在用户的浏览器中完成，不会上传到服务器
2. 所有上传的文件仅保存在浏览器内存中，关闭页面后数据会被清除
3. 该工具支持现代浏览器（Chrome, Firefox, Safari, Edge）
4. 部署后，您可以通过分享网址让其他人在电脑上使用此工具
5. 如需更新工具，只需更新您的代码仓库，各平台会自动重新部署（除GitHub Pages外，可能需要等待几分钟）

## 故障排除

- **网站无法访问**：检查部署设置是否正确，DNS记录是否生效
- **功能不工作**：确保浏览器支持所有必要的Web API（如有问题，尝试使用最新版Chrome浏览器）
- **图片上传限制**：当前工具最多支持50张图片的批量处理

如有其他问题，请参考各平台的官方文档或寻求技术支持。