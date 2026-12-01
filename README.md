# English Practice
个人中英翻译练习 PWA，无后端、无账号。每组中文一行英文一行，空行可选。导入会替换当前文本。每句话都有独立的“我的翻译”输入框，输入内容会自动保存；切换句子后可继续编辑，参考英文默认隐藏。手机自动纠错和拼写检查已关闭。文章、进度和个人翻译均保存于当前浏览器本地，不跨设备同步。

## GitHub Pages 部署
1. 登录 github.com，新建 Public repository（例如 english-practice）。
2. 解压 ZIP，把 index.html、manifest.webmanifest、sw.js、两个 PNG 图标上传到仓库根目录并 Commit。
3. Settings > Pages > Build and deployment > Source: Deploy from a branch > main > / (root) > Save。
4. 在 Pages 设置中查看实际 HTTPS 网址。手机访问该网址。
5. iPhone：Safari 分享 > 添加到主屏幕；Android：Chrome 菜单 > 安装应用或添加到主屏幕。
6. 首次联网打开应用，随后关闭并重新打开，切换飞行模式检查是否可离线运行。

直接打开 index.html 可以体验基本功能，但安装和离线功能需要 HTTPS（本机开发时 localhost 也可以）。清除网站数据可能丢失文章和进度。公开仓库只上传程序，不要上传私人学习材料。
