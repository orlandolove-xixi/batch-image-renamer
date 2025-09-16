# 批量图片重命名工具 - 上传文件和部署步骤

您已经成功创建了GitHub仓库，现在请按照以下步骤上传项目文件并启用GitHub Pages：

## 步骤1：上传项目文件到GitHub仓库

1. 在您的GitHub仓库页面（就是您现在看到的页面），点击 "uploading an existing file" 链接（在 "Get started by creating a new file or uploading an existing file" 文字中）

2. 您会看到一个文件上传界面，拖拽区域显示 "Drag files here to add them to your repository"

3. 打开您的项目文件夹 `f:\桌面\batch-image-renamer`，选择以下所有文件：
   - `.gitignore`
   - `404.html`
   - `CNAME.template`
   - `DEPLOYMENT_GUIDE.md`
   - `README.md`
   - `index.html`
   - `package.json`

4. 将这些文件拖拽到GitHub页面的上传区域

5. 在页面底部的 "Commit changes" 部分：
   - 在 "Add a descriptive commit message" 输入框中输入 "Upload project files"
   - 确保 "Commit directly to the main branch" 选项已选中
   - 点击 "Commit changes" 按钮

## 步骤2：启用GitHub Pages

1. 上传完成后，回到仓库主页，点击顶部的 "Settings" 选项卡

2. 在左侧菜单中，点击 "Pages"

3. 在 "Build and deployment" 部分：
   - 对于 "Source" 选项，确保选择的是 "Deploy from a branch"
   - 对于 "Branch" 选项，从第一个下拉菜单中选择 "main"，从第二个下拉菜单中选择 "/ (root)"
   - 点击 "Save" 按钮

4. 保存后，等待几分钟，GitHub Pages会自动部署您的网站

5. 部署完成后，页面顶部会显示一个绿色的提示，以及您的网站URL（格式为：`https://orlandolove-xixi.github.io/batch-image-renamer`）

## 步骤3：访问您的网站

1. 复制提示中的URL，在浏览器中打开它
2. 您的批量图片重命名工具现在已经成功部署到互联网上，可以供他人使用了！

## 注意事项

- 如果在部署后几分钟内无法访问网站，请耐心等待，GitHub Pages有时需要一些时间来完成部署
- 如果遇到问题，请检查仓库中的文件是否完整，特别是 `index.html` 文件是否存在
- 部署完成后，您可以通过分享生成的网址让其他人在电脑上使用此工具

祝您使用愉快！如果有任何问题，请参考 <mcfile name="DEPLOYMENT_GUIDE.md" path="f:\桌面\batch-image-renamer\DEPLOYMENT_GUIDE.md"></mcfile> 文件获取更多信息。