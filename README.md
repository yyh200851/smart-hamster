# 🐹 Smart Hamster | 智能仓鼠

<p align="center">
  <img src="https://via.placeholder.com/200/FF9F43/ffffff?text=🐹" alt="Smart Hamster Logo" />
</p>

<p align="center">
  <a href="https://github.com/yyh200851/smart-hamster/stargazers">
    <img src="https://img.shields.io/github/stars/yyh200851/smart-hamster?style=flat" alt="Stars">
  </a>
  <a href="https://github.com/yyh200851/smart-hamster/issues">
    <img src="https://img.shields.io/github/issues/yyh200851/smart-hamster" alt="Issues">
  </a>
  <img src="https://img.shields.io/badge/platform-Android-brightgreen" alt="Platform">
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="License">
</p>

---

## 📖 Description | 项目介绍

### English

**Smart Hamster** is an Android application that helps you find products through image recognition and real-time camera scanning.

#### Key Features:
- 🔍 **Text Search** - Search products by name and model
- 📷 **Image Upload** - Upload images from album or take photos
- 🛒 **Multi-Platform** - View results from Taobao and JD.com
- 📸 **Camera Scan** - Real-time product recognition with camera
- 🎯 **Smart Matching** - 70% similarity highlight, 96% success notification

#### Tech Stack:
- Android WebView (Hybrid App)
- HTML5 + JavaScript (Frontend)
- TensorFlow.js (Image Recognition - optional)
- Taobao/JD API (Product Data - requires API key)

---

**智能仓鼠** 是一款 Android 应用，通过图像识别和实时摄像头扫描帮助你快速找到目标产品。

#### 核心功能:
- 🔍 **文字搜索** - 输入产品名称和型号搜索
- 📷 **图片上传** - 从相册选择或拍照上传
- 🛒 **多平台** - 筛选淘宝/京东搜索结果
- 📸 **摄像头扫描** - 实时摄像头产品识别
- 🎯 **智能匹配** - 70%相似度高亮框选，96%提示找到

#### 技术栈:
- Android WebView (混合应用)
- HTML5 + JavaScript (前端)
- TensorFlow.js (图像识别 - 可选)
- 淘宝/京东API (商品数据 - 需申请API)

---

## 🚀 Quick Start | 快速开始

### Build | 构建

```bash
# Clone the repository
git clone https://github.com/yyh200851/smart-hamster.git

# Open in Android Studio
# File → Open → smart-hamster

# Build APK
# Build → Build Bundle(s) / APK(s) → Build APK(s)
```

### APK Location | APK 位置
```
app/build/outputs/apk/debug/app-debug.apk
```

---

## 📁 Project Structure | 项目结构

```
smart-hamster/
├── app/
│   └── src/main/
│       ├── assets/www/
│       │   └── index.html      # Frontend code | 前端代码
│       ├── java/.../MainActivity.java
│       └── AndroidManifest.xml
├── build.gradle
├── settings.gradle
└── README.md
```

---

## 🔧 Configuration | 配置

### Required APIs (Optional) | 所需API (可选)

| API | Website | 说明 |
|-----|---------|------|
| 淘宝开放平台 | https://open.taobao.com | Need App Key | 需要App Key |
| 京东联盟 | https://union.jd.com | Need App Key | 需要App Key |
| 百度图像识别 | https://ai.baidu.com | Need API Key | 需要API Key |

### Permissions | 权限

| Permission | 说明 |
|------------|------|
| CAMERA | 摄像头扫描识别 |
| INTERNET | 联网搜索图片 |
| READ_EXTERNAL_STORAGE | 读取上传图片 |

---

## 📱 Screenshots | 截图

| Home | Search Results | Camera |
|------|----------------|--------|
| 🏠 | 🔍 | 📷 |
| 搜索页面 | 结果展示 | 摄像头扫描 |

---

## 🤝 Contributing | 贡献

Welcome issues and pull requests!

欢迎提交 Issue 和 Pull Request！

---

## 📄 License | 许可证

MIT License - see [LICENSE](LICENSE) for details

---

<p align="center">
  Made with ❤️ by <a href="https://github.com/yyh200851">yyh200851</a>
</p>
