# 🏠 智能姚姚酷 - 大大姚的小家

> "记录回忆，陪伴成长，这就是我们的小家"

![智能姚姚酷](https://img.shields.io/badge/智能姚姚酷-v1.0-orange)
![GitHub Pages](https://img.shields.io/badge/deploy-GitHub%20Pages-blue)

## 🌟 项目简介

「智能姚姚酷」是一个个人回忆录系统，包含：
- 🗺️ **世界地图** - 多个主题世界记录不同回忆
- 🤖 **3D虎崽小小姚** - 智能宠物陪伴系统
- 🌱 **成长植物** - 记录越多植物越茂盛
- 🔍 **全局搜索** - 快速找到任何回忆
- 📊 **时间轴** - 按时间线回顾过去

## 🎮 主要功能

### 核心功能
- ✅ 嵌套主题世界系统（关于我、家人、爱好、灵感、照片）
- ✅ 支持文字、图片、录音多种存档类型
- ✅ 精华内容自动筛选展示
- ✅ 全局搜索+高亮显示
- ✅ 时间轴视图
- ✅ 数据统计分析

### 3D虎崽小小姚
- 🐯 纯正老虎幼崽建模（宽额头、短吻部、垂直横纹）
- 🎭 6种情绪表情（开心、伤心、大哭、撒娇、吃醋、惊讶）
- 🎮 互动游戏（喂食、玩耍、睡觉、跳跃、跳舞）
- 💬 自动对话+天气报告

### 视觉特效
- 🌟 粒子星空背景
- 🌙 深色/浅色主题切换
- 💎 玻璃拟态UI
- ✨ 3D卡片悬停效果

## 🚀 快速部署到 GitHub Pages

### 步骤1：创建GitHub仓库

1. 登录 [GitHub](https://github.com)
2. 点击右上角 `+` → `New repository`
3. 仓库名称填写：`yaoyao-cool`（或你喜欢的名字）
4. 选择 `Public`（公开）
5. 点击 `Create repository`

### 步骤2：上传文件

**方法A：直接上传（推荐新手）**

1. 在仓库页面点击 `uploading an existing file`
2. 将以下文件全部拖入上传区域：
   - `index.html`（主页面）
   - `prototype-a-tiger-cub-v2.html`（3D虎崽展示）
   - `prototype-a-guofeng.html`（国风版本）
   - `prototype-a-enhanced.html`（增强版）
   - `pet-design-showcase.html`（设计展示）
   - `README.md`（本文件）
3. 点击 `Commit changes`

**方法B：使用Git命令**

```bash
# 克隆仓库（替换为你的仓库地址）
git clone https://github.com/你的用户名/yaoyao-cool.git
cd yaoyao-cool

# 复制所有项目文件到该目录
# 然后提交

git add .
git commit -m "🎉 智能姚姚酷 v1.0 上线！"
git push origin main
```

### 步骤3：启用GitHub Pages

1. 在仓库页面点击 `Settings`（设置）
2. 左侧菜单找到 `Pages`
3. Source 选择 `Deploy from a branch`
4. Branch 选择 `main` / `root`
5. 点击 `Save`

### 步骤4：访问你的网站

等待1-2分钟后，你的专属链接就会显示：
```
https://你的用户名.github.io/yaoyao-cool/
```

点击链接即可访问你的「智能姚姚酷」！🎉

## 📁 项目文件结构

```
yaoyao-cool/
├── index.html              # 🏠 主页面（智能姚姚酷）
├── prototype-a-tiger-cub-v2.html  # 🐯 3D虎崽V2（推荐）
├── prototype-a-guofeng.html       # 🏮 国风版虎崽
├── prototype-a-enhanced.html      # ✨ 增强版展示
├── pet-design-showcase.html       # 🎨 设计展示
├── README.md               # 📖 项目说明
└── .gitignore             # 🚫 Git忽略文件（可选）
```

## 🛠️ 技术栈

- **前端框架**: Vue 3 (CDN)
- **样式框架**: Tailwind CSS (CDN)
- **3D渲染**: Three.js (CDN)
- **部署平台**: GitHub Pages
- **数据存储**: LocalStorage（本地存储）

## 📝 使用指南

### 首次使用
1. 访问你的网站链接
2. 点击右下角 🐯 虎崽小小姚开始互动
3. 点击「世界地图」中的任意卡片进入世界
4. 添加你的第一条回忆存档

### 日常记录
1. 进入对应的世界（关于我、家人、爱好等）
2. 选择存档类型（文字/图片/录音）
3. 填写标题和内容
4. 点击「保存存档」

### 查找回忆
- 使用顶部搜索框搜索关键词
- 点击 📊 查看时间轴
- 点击 📈 查看数据统计

## 🎨 定制你的小家

### 修改头像
点击导航栏的「姚」字图标可以上传你的个人头像

### 修改世界图标
点击世界卡片上的图标可以上传自定义图片

### 修改主题
点击右上角的 ☀️/🌙 按钮切换深色/浅色模式

## 🔒 数据说明

⚠️ **当前版本使用浏览器本地存储（LocalStorage）**
- 数据保存在你的浏览器中
- 清除浏览器数据会丢失记录
- 后续可升级到云端数据库

## 🐛 常见问题

**Q: 3D虎崽显示不出来？**
A: 请确保浏览器支持WebGL，建议使用Chrome/Edge/Firefox最新版

**Q: 数据会丢失吗？**
A: 目前使用本地存储，建议定期导出重要数据备份

**Q: 可以在手机上使用吗？**
A: 支持响应式设计，手机浏览器访问体验良好

**Q: 如何分享给朋友？**
A: 直接分享你的GitHub Pages链接即可

## 🎯 未来计划

- [ ] ☁️ 云端数据备份
- [ ] 📱 微信小程序版本
- [ ] 🎵 背景音乐系统
- [ ] 🌸 更多季节主题
- [ ] 🎨 AI绘画生成回忆插图

## 💝 特别感谢

感谢大大姚的信任和耐心，一起打造出这个温暖的小家！

---

**Made with ❤️ by 大大姚 & 虎崽小小姚**

*记录每一个美好瞬间，陪伴每一天成长*
