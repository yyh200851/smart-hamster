# 智能仓鼠 - APK 构建指南

## 方法一: Android Studio (推荐)

### 1. 下载 Android Studio
https://developer.android.com/studio

### 2. 打开项目
```
File -> Open -> 选择 smart_hamster_android 文件夹
```

### 3. 构建 APK
```
Build -> Build Bundle(s) / APK(s) -> Build APK(s)
```

### 4. 安装
生成的 APK 在: `app/build/outputs/apk/debug/app-debug.apk`

---

## 方法二: 命令行

### 1. 安装 JDK 17
https://adoptium.net/

### 2. 安装 Android SDK
```bash
# 下载 commandlinetools
mkdir -p ~/android-sdk/cmdline-tools
cd ~/android-sdk/cmdline-tools
curl -o tools.zip https://dl.google.com/android/repository/commandlinetools-linux-11076708_latest.zip
unzip tools.zip
mv cmdline-tools latest

# 设置环境变量
export ANDROID_HOME=~/android-sdk
export PATH=$PATH:$ANDROID_HOME/cmdline-tools/latest/bin:$ANDROID_HOME/platform-tools

# 安装 SDK 组件
sdkmanager --install "platforms;android-34" "build-tools;34.0.0"
```

### 3. 构建
```bash
cd smart_hamster_android
./gradlew assembleDebug
```

---

## APK 权限说明

| 权限 | 用途 |
|------|------|
| CAMERA | 摄像头扫描识别 |
| INTERNET | 联网搜索图片 |

---

## 功能状态

| 功能 | 状态 |
|------|------|
| 输入搜索 | ✅ |
| 图片展示确认 | ✅ |
| 是/否/修正选择 | ✅ |
| 摄像头实时检测 | ⚠️ 模拟数据 |
| 相似度显示 | ⚠️ 模拟数据 |

**注意**: 当前图片搜索和相似度检测为演示功能，实际使用需接入:
- 淘宝/京东 开放API
- TensorFlow.js 模型
