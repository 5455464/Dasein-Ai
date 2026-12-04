# Dasein AI · 此在

A local-first LLM app for Android. The model lives in the APK, not in someone else's data centre.

本地优先的 Android 大模型应用：模型随包安装在机身里，不在别人的服务器上。

## 下载 / Download

- 安装包 (APK, 58.9 MB, Android 8+): [v3.3.2](https://github.com/5455464/Dasein-Ai/releases/download/v3.3.2/Dasein-AI-v3.3.2.apk)
- 宣传片 (60s, 16:9, 中英双语): [mp4](https://github.com/5455464/Dasein-Ai/releases/download/v3.3.2/Dasein-Promo-16x9-60s-zh-en.mp4)

## 它做什么 / What it does

- **本地推理** — Qwen2.5-VL 3B (Q4_K_M) 跑在 llama.cpp 上，CPU 4 线程，约 4.3 tok/s。
- **离线可用** — 不开网络也能对话；联网搜索与云端模型是可选开关。
- **多会话隔离** — 每个角色独立上下文、头像、背景、模型与音色。
- **深度思考** — 思考过程完整可见，可折叠。
- **离线语音** — espeak-ng 合成 + Vosk 识别，15 种音色。
- **图像生成** — SD WebUI / OpenAI 兼容协议，文生图与图生图（需外部引擎）。
- **内置浏览器** — 多标签、书签、历史、下载、页内翻译、广告拦截、5 连击开调试。
- **自定义** — 主题跟随系统、六种强调色、液态玻璃与经典两套界面。

## 已知限制 / Known limits

- 3B 模型在手机上不快：首字约 5.6 s，长回复需要等。
- 图像与语音合成质量受引擎限制，不能与云端大模型相比。
- 内置浏览器使用系统 WebView 内核，不随 App 更新。

## 构建 / Build

源码为纯 Java + 原生资源，手工链路构建（aapt2 / javac / d8 / zipalign / apksigner），不依赖 Gradle：

```
bash build-apk.sh std
```

## 许可 / License

个人项目，代码供学习参考；模型权重遵循其原始许可。
