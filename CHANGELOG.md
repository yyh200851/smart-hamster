# 智能仓鼠 (Smart Hamster) 项目修改记录

**项目路径**: `/workspace/smart_hamster_android/`  
**最后更新**: 2026-03-13

---

## 一、环境配置

### 1.1 JDK 版本
- **要求**: JDK 17
- **说明**: Gradle 8.0 最高支持 JDK 19，不能用 JDK 21

### 1.2 Gradle 版本
- **文件**: `gradle-wrapper.properties`
- **修改**:
```properties
distributionUrl=https\://services.gradle.org/distributions/gradle-8.0-bin.zip
```

### 1.3 阿里云镜像 (可选)
- **文件**: 项目级 `build.gradle`
- **作用**: 加速依赖下载

---

## 二、核心文件修改

### 2.1 app/build.gradle

```gradle
plugins {
    id 'com.android.application'
}

android {
    namespace 'com.smarthamster.app'
    compileSdk 34

    defaultConfig {
        applicationId "com.smarthamster.app"
        minSdk 24
        targetSdk 34
        versionCode 1
        versionName "1.0"
    }

    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }

    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
}

dependencies {
    implementation 'androidx.appcompat:appcompat:1.6.1'
    implementation 'androidx.core:core:1.12.0'
    implementation 'androidx.constraintlayout:constraintlayout:2.1.4'
    implementation 'androidx.webkit:webkit:1.8.0'
    implementation 'com.google.android.material:material:1.11.0'
    
    // 排除 Kotlin 重复依赖
    configurations.implementation {
        exclude group: 'org.jetbrains.kotlin', module: 'kotlin-stdlib-jdk8'
        exclude group: 'org.jetbrains.kotlin', module: 'kotlin-stdlib-jdk7'
    }
}
```

### 2.2 AndroidManifest.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.smarthamster.app">

    <!-- 摄像头权限 -->
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-feature android:name="android.hardware.camera" android:required="true" />
    <uses-feature android:name="android.hardware.camera.autofocus" android:required="false" />

    <!-- 网络权限 -->
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />

    <!-- 存储权限 -->
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.READ_MEDIA_IMAGES" />

    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher"
        android:supportsRtl="true"
        android:theme="@style/Theme.Smarthy"
        android:usesCleartextTraffic="true"
        android:hardwareAccelerated="true">

        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:label="@string/app_name"
            android:theme="@style/Theme.Smarthy"
            android:screenOrientation="portrait"
            android:configChanges="orientation|keyboardHidden|screenSize">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>

</manifest>
```

### 2.3 res/values/colors.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <color name="purple_200">#FFBB86FC</color>
    <color name="purple_500">#FF6200EE</color>
    <color name="purple_700">#FF3700B3</color>
    <color name="teal_200">#FF03DAC5</color>
    <color name="teal_700">#FF018786</color>
    <color name="black">#FF000000</color>
    <color name="white">#FFFFFFFF</color>
    <color name="hamster_primary">#FF6200EE</color>
    <color name="hamster_primary_dark">#FF3700B3</color>
</resources>
```

### 2.4 res/values/themes.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <style name="Theme.Smarthy" parent="Theme.MaterialComponents.DayNight.NoActionBar">
        <item name="colorPrimary">@color/purple_500</item>
        <item name="colorPrimaryVariant">@color/purple_700</item>
        <item name="colorOnPrimary">@color/white</item>
        <item name="colorSecondary">@color/teal_200</item>
        <item name="colorSecondaryVariant">@color/teal_700</item>
        <item name="colorOnSecondary">@color/black</item>
    </style>
</resources>
```

### 2.5 res/values/strings.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="app_name">智能仓鼠</string>
</resources>
```

### 2.6 gradle.properties

```properties
org.gradle.jvmargs=-Xmx2048m -Dfile.encoding=UTF-8
android.useAndroidX=true
android.enableJetifier=true
android.suppressUnsupportedCompileSdk=34
```

---

## 三、Java 代码修改

### 3.1 MainActivity.java (支持文件上传)

**路径**: `app/src/main/java/com/smarthamster/app/MainActivity.java`

主要功能:
- 启用 WebView 文件选择器
- 动态申请摄像头权限
- 支持相册/相机上传图片

```java
package com.smarthamster.app;

import android.Manifest;
import android.annotation.SuppressLint;
import android.content.Intent;
import android.content.pm.PackageManager;
import android.net.Uri;
import android.os.Build;
import android.os.Bundle;
import android.webkit.PermissionRequest;
import android.webkit.ValueCallback;
import android.webkit.WebChromeClient;
import android.webkit.WebSettings;
import android.webkit.WebView;
import android.webkit.WebViewClient;
import android.widget.Toast;
import androidx.annotation.NonNull;
import androidx.appcompat.app.AppCompatActivity;
import androidx.core.app.ActivityCompat;
import androidx.core.content.ContextCompat;

public class MainActivity extends AppCompatActivity {
    
    private static final int CAMERA_PERMISSION_REQUEST = 100;
    private static final int FILE_CHOOSER_REQUEST = 200;
    private WebView webView;
    private ValueCallback<Uri[]> filePathCallback;
    
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        
        initWebView();
        checkPermissions();
    }
    
    // ... 完整代码见源文件
}
```

---

## 四、前端代码修改

### 4.1 index.html (完整应用)

**路径**: `app/src/main/assets/www/index.html`

功能清单:
- ✅ 文字搜索产品
- ✅ 图片上传 (相册/相机)
- ✅ 搜索结果展示 (淘宝/京东筛选)
- ✅ 确认选择弹窗
- ✅ 摄像头实时扫描
- ✅ 相似度检测 (70%高亮, 96%成功)
- ✅ 成功提示动画

---

## 五、问题解决汇总

| 问题 | 解决方法 |
|------|---------|
| Gradle JVM 版本不兼容 | 切换至 JDK 17 |
| Kotlin 依赖重复 | 添加 exclude 排除旧版 |
| 颜色资源缺失 | 补充 purple_700、white、teal_200 等 |
| 主题找不到 | 修正主题名为 Theme.Smarthy |
| 图标文件缺失 | 临时指向普通图标 ic_launcher |
| 图片加载失败 | 换用稳定的图片源 (picsum.photos) |
| 相册不弹窗 | 添加点击事件 + 文件选择器 |
| 相机不弹窗 | 添加 capture="environment" 属性 |

---

## 六、构建步骤

```bash
# 1. 用 Android Studio 打开 smart_hamster_android 文件夹

# 2. 等待依赖下载完成

# 3. Build → Rebuild Project

# 4. Build → Build Bundle(s) / APK(s) → Build APK(s)

# 5. APK 位置: app/build/outputs/apk/debug/app-debug.apk
```

---

## 七、APK 权限说明

| 权限 | 用途 |
|------|------|
| CAMERA | 摄像头扫描识别 |
| INTERNET | 联网搜索图片 |
| READ_EXTERNAL_STORAGE | 读取上传图片 |
| READ_MEDIA_IMAGES | Android 13+ 读取图片 |

---

## 八、待实现功能

| 功能 | 说明 | 难度 |
|------|------|------|
| 淘宝/京东真实API | 接入开放平台获取真实商品数据 | ⭐⭐ |
| TensorFlow.js | 本地图像识别，无需网络 | ⭐⭐ |
| 历史搜索记录 | 持久化存储 | ⭐ |

---

**文档版本**: v1.0  
**创建时间**: 2026-03-13
