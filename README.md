# 七一中学批量图片重命名

一个用于快速为图片批量添加学生姓名和ID信息的网页工具。

## 功能特性

- 📁 上传Excel/CSV表格文件，提取学生信息
- 📷 批量上传图片（最多支持50张）
- 🏷️ 为图片批量应用学生姓名和ID命名
- 📥 导出为ZIP文件或单个文件
- 🌓 支持明暗主题切换
- 📱 响应式设计，适配各种屏幕尺寸

## 部署方法

### 方法一：使用GitHub Pages（推荐，免费）

1. 在GitHub上创建一个新的仓库
2. 将项目文件上传到仓库
3. 在仓库的"Settings" → "Pages"中，设置
   - Source: `Deploy from a branch`
   - Branch: `main` (或 `master`) 和 `/ (root)`
   - 点击"Save"
4. 等待几分钟，GitHub Pages会自动部署您的网站
5. 通过生成的URL访问您的网站（格式通常为：`https://<your-username>.github.io/<repository-name>`）

### 方法二：使用Vercel（免费）

1. 访问 [Vercel](https://vercel.com/) 并注册账户
2. 点击"New Project"，然后连接您的GitHub仓库
3. 按照提示完成部署设置（保持默认设置即可）
4. 等待部署完成后，Vercel会提供一个URL让您访问网站

### 方法三：使用Netlify（免费）

1. 访问 [Netlify](https://www.netlify.com/) 并注册账户
2. 点击"New site from Git"，连接您的GitHub仓库
3. 保持默认设置，点击"Deploy site"
4. 部署完成后，Netlify会提供一个URL让您访问网站

### 方法四：本地运行

如果您想在本地开发和测试：

```bash
# 方法一：使用Python（已预装在大多数系统）
python -m http.server 8000

# 方法二：使用Node.js（需要安装Node.js）
npm install -g http-server
http-server
```

然后在浏览器中访问 `http://localhost:8000`

## 使用说明

1. **导入数据**：上传包含学生信息的Excel或CSV文件，映射姓名字段和ID字段
2. **上传图片**：拖放或选择图片文件上传（最多50张）
3. **图片命名**：从左侧选择学生信息，为选中的图片应用命名
4. **导出图片**：选择是否压缩为ZIP文件，然后下载重命名后的图片

## 开发说明

- 该项目为纯前端应用，所有数据处理都在浏览器中完成
- 不依赖后端服务器，所有文件都存储在本地浏览器内存中
- 支持现代浏览器（Chrome, Firefox, Safari, Edge）

## 技术栈

- HTML5
- Tailwind CSS v3
- Font Awesome
- JavaScript
- XLSX.js (用于处理Excel文件)
- JSZip (用于ZIP压缩)
