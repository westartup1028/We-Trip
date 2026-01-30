# WeTrip 部署指南 (Deployment Guide)

## 📦 准备文件

确保你有以下文件：
- ✅ index.html
- ✅ onboarding.html
- ✅ matching.html
- ✅ matched.html
- ✅ README.md
- ✅ vercel.json
- ✅ .gitignore

## 🚀 部署到 GitHub + Vercel

### 第一步：上传到 GitHub

#### 方式 1：使用 GitHub 网页界面（最简单）

1. **创建新仓库**
   - 访问 https://github.com/new
   - Repository name: `wetrip` (或你喜欢的名字)
   - 选择 Public
   - ✅ 勾选 "Add a README file"
   - 点击 "Create repository"

2. **上传文件**
   - 在仓库页面，点击 "Add file" → "Upload files"
   - 拖拽所有 HTML 文件到页面
   - 也上传 `vercel.json` 和 `.gitignore`
   - 填写 commit message: "Initial commit - WeTrip MVP"
   - 点击 "Commit changes"

#### 方式 2：使用 Git 命令行

```bash
# 1. 在本地初始化 Git
git init

# 2. 添加所有文件
git add .

# 3. 提交
git commit -m "Initial commit - WeTrip MVP"

# 4. 连接到 GitHub（替换为你的用户名和仓库名）
git remote add origin https://github.com/YOUR_USERNAME/wetrip.git

# 5. 推送
git branch -M main
git push -u origin main
```

### 第二步：部署到 Vercel

#### 方式 1：使用 Vercel 网页（推荐）

1. **注册/登录 Vercel**
   - 访问 https://vercel.com
   - 用 GitHub 账号登录

2. **导入项目**
   - 点击 "Add New" → "Project"
   - 选择 "Import Git Repository"
   - 找到并选择你的 `wetrip` 仓库
   - 点击 "Import"

3. **配置项目**
   - **Framework Preset**: 选择 "Other"
   - **Root Directory**: `./` (默认)
   - **Build Command**: 留空
   - **Output Directory**: 留空
   - 点击 "Deploy"

4. **等待部署**
   - Vercel 会自动部署（约 30-60 秒）
   - 完成后会显示预览链接

5. **访问你的网站**
   - 你会得到一个类似这样的 URL：
     `https://wetrip-xxx.vercel.app`
   - 立即访问测试！

#### 方式 2：使用 Vercel CLI

```bash
# 1. 安装 Vercel CLI
npm install -g vercel

# 2. 登录
vercel login

# 3. 部署
vercel

# 4. 回答问题：
# - Set up and deploy? Y
# - Which scope? 选择你的账号
# - Link to existing project? N
# - Project name? wetrip (或按回车使用默认)
# - Directory? ./ (按回车)
# - Want to override settings? N

# 5. 部署到生产环境
vercel --prod
```

## ✨ 测试网站

部署完成后，测试以下功能：

1. **首页**
   - 点击 "Get Started"
   - 尝试注册（用 test@university.ac.uk）

2. **个人资料**
   - 填写表单
   - 验证学生邮箱

3. **匹配系统**
   - 创建行程到 "Paris"
   - 日期选择 2026年3月
   - 查看匹配结果

4. **聊天功能**
   - 点击 "Request to Match"
   - 2秒后会自动接受
   - 测试聊天

## 🔧 更新网站

### 在 GitHub 上更新

1. 在 GitHub 网页编辑文件，或
2. 本地修改后推送：
```bash
git add .
git commit -m "Update: 修复了xxx"
git push
```

### Vercel 自动部署

- ✅ Vercel 会**自动检测** GitHub 的更新
- ✅ 每次 push 都会**自动重新部署**
- ✅ 大约 30-60 秒后生效

## 🎯 自定义域名（可选）

1. 在 Vercel 项目设置中
2. 点击 "Domains"
3. 添加你的域名（如 `wetrip.com`）
4. 按照指示配置 DNS

## 📊 查看访问统计

1. 登录 Vercel
2. 选择你的项目
3. 点击 "Analytics"
4. 查看访问量、性能等数据

## ⚠️ 常见问题

### 问题1：页面显示 404
**解决**：确保文件名正确，且在根目录

### 问题2：JavaScript 不工作
**解决**：
- 检查浏览器控制台 (F12)
- 确保所有 script 标签都在 HTML 中

### 问题3：样式没加载
**解决**：
- Tailwind CSS 通过 CDN 加载
- 检查网络连接

### 问题4：部署成功但页面空白
**解决**：
- 检查 `vercel.json` 配置
- 尝试硬刷新 (Ctrl+Shift+R 或 Cmd+Shift+R)

## 📱 分享你的网站

部署成功后，你可以：
1. 分享 Vercel 提供的 URL
2. 生成二维码分享
3. 配置自定义域名

示例链接格式：
```
https://wetrip-xxx.vercel.app
```

## 🎉 完成！

恭喜！你的 WeTrip 网站现在已经上线了！

任何问题都可以查看：
- Vercel 文档: https://vercel.com/docs
- GitHub 文档: https://docs.github.com

---

Good luck! 🚀
