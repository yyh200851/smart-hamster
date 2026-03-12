# 智能仓鼠 - 产品识别查找APP

## 功能特点

| 功能 | 说明 |
|------|------|
| 🔍 文字搜索 | 输入产品名称+型号搜索 |
| 📷 图片上传 | 上传本地图片进行以图搜图 |
| 📸 摄像头扫描 | 实时检测相似产品 |
| 🛒 多平台 | 支持淘宝/京东结果筛选 |
| 🎯 智能确认 | 70%高亮框选，96%精准匹配 |

## 技术架构

| 层级 | 技术 |
|------|------|
| 前端 | HTML5 + JavaScript (无需框架) |
| 图像识别 | TensorFlow.js (可选) |
| 数据源 | 淘宝/京东API (需配置) |
| 打包 | Android WebView |

## API 接入指南

### 1. 淘宝开放平台

```javascript
// 申请地址: https://open.taobao.com/
// 需要: App Key + App Secret

async function searchTaobao(keyword) {
    const appKey = 'YOUR_APP_KEY';
    const secret = 'YOUR_APP_SECRET';
    
    // 签名算法参考淘宝开放平台文档
    const sign = generateSign(secret, params);
    
    const response = await fetch('https://api.taobao.com/router/rest', {
        method: 'POST',
        headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
        body: `method=taobao.item.search&app_key=${appKey}&q=${encodeURIComponent(keyword)}&sign=${sign}&timestamp=${Date.now()}`
    });
    
    return response.json();
}
```

### 2. 京东联盟API

```javascript
// 申请地址: https://union.jd.com/
// 需要: App Key + App Secret

async function searchJD(keyword) {
    const appKey = 'YOUR_APP_KEY';
    const appSecret = 'YOUR_APP_SECRET';
    
    const response = await fetch(`https://api.jd.com/routerjson?method=jd.union.search.goods.keyword&app_key=${appKey}&sign=${generateSign(appSecret)}&timestamp=${Date.now()}`, {
        method: 'POST',
        body: JSON.stringify({
            goodsReqDTO: {
                keyword: keyword,
                pageIndex: 1,
                pageSize: 20
            }
        })
    });
    
    return response.json();
}
```

### 3. 百度图像识别

```javascript
// 申请地址: https://ai.baidu.com/
// 需要: API Key + Secret Key

async function imageSearch(base64Image) {
    // 1. 获取token
    const tokenRes = await fetch(`https://aip.baidubce.com/oauth/2.0/token?grant_type=client_credentials&client_id=YOUR_API_KEY&client_secret=YOUR_SECRET`);
    const { access_token } = await tokenRes.json();
    
    // 2. 商品检索
    const response = await fetch(`https://aip.baidubce.com/rest/2.0/image-classify/v1/product_detection?access_token=${access_token}`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
        body: `image=${encodeURIComponent(base64Image)}`
    });
    
    return response.json();
}
```

### 4. TensorFlow.js 本地识别

```javascript
// 无需API，本地识别

import * as mobilenet from '@tensorflow-models/mobilenet';

async function loadModel() {
    const model = await mobilenet.load();
    return model;
}

async function findSimilarProducts(targetImageElement, productImages) {
    const model = await loadModel();
    
    // 获取目标图片特征
    const targetPredictions = await model.classify(targetImageElement);
    
    // 比较每张商品图
    const results = [];
    for (const img of productImages) {
        const predictions = await model.classify(img.element);
        const similarity = calculateSimilarity(targetPredictions, predictions);
        results.push({ ...img, similarity });
    }
    
    return results.sort((a, b) => b.similarity - a.similarity);
}
```

## 项目结构

```
smart_hamster_android/
├── app/
│   └── src/main/
│       ├── assets/www/
│       │   └── index.html     # 主应用 (所有逻辑)
│       ├── java/.../MainActivity.java
│       └── AndroidManifest.xml
├── build.gradle
└── settings.gradle
```

## 快速开始

1. 用 Android Studio 打开 `smart_hamster_android`
2. Build → Build APK
3. 安装 APK 到手机

## 权限说明

| 权限 | 用途 |
|------|------|
| CAMERA | 摄像头扫描识别 |
| INTERNET | 联网搜索图片 |
| READ_EXTERNAL_STORAGE | 读取上传图片 |

## 注意事项

1. 当前搜索结果为演示数据，需接入真实API
2. 摄像头相似度检测为模拟，实际项目用TensorFlow.js
3. 以图搜图需要后端API支持
