# 原力城市 · AI 情绪花园 V1.0
在 Chrome 或 Edge 打开 index.html，点水面或下方五个动作按钮即可互动。优先通过 HTTPS 或本机 HTTP 运行摄像头体验。可在本目录运行 python -m http.server 8765 --bind 127.0.0.1，再打开 http://127.0.0.1:8765/ 。

开启摄像头后镜像预览。联网从 jsDelivr 和 Google Storage 获取 MediaPipe Tasks Vision 0.10.21 与 Face Landmarker 模型。微笑、眨眼、张嘴、两人同时微笑触发花开、流萤、花雨和双花。脸侧挥手通过画面两侧的运动变化引蝶，其他运动也可能触发。模型不可用时仍可用动作按钮和画面运动互动。动作只用作艺术触发，不推断心理状态。视频在浏览器本地处理，花语卡不含人像。花语随最后一次互动变化。音乐为合成器原创旋律。
运行 python build.py 将 garden.html 和 pond.webp 打包。安装 @napi-rs/canvas 后用 node test.cjs 做模拟测试。实际摄像头和低照度多人识别需现场验证。
