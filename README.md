<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.png" />
  <img src="assets/hero-light.png" alt="Rachellwell — 写应用，也写固件。右侧是海龟幼体破壳与铜色电路走线交织的标本插画。" width="100%" />
</picture>

你好，我是 **Rachellwell**。写全栈应用，也写嵌入式固件——把想法做成能跑起来的东西。

最近在做的，是给龟蛋和幼体用的识别工具 **TurtleEye**，以及让 CHUNITHM 手台更好用的 **ChuniDeck**。

## 在做的事

<a href="https://github.com/Rachellwell/ChuniDeck">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/chunideck-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="assets/chunideck-light.png" />
    <img src="assets/chunideck-light.png" alt="ChuniDeck：为 CHUNITHM 手台打造的 RP2040 固件，提供 32 通道触摸、6 路 Air 感应、NKRO HID 键盘、WS2812 灯效与单文件 Web Serial 控制台。左侧为控制台预览。" width="100%" />
  </picture>
</a>

### ChuniDeck

为 CHUNITHM 手台打造的 RP2040 固件。触摸、Air 感应、HID 键盘、灯效与 Web 配置都在同一个仓库里。

- 32 通道电容触摸，6 路 Air 感应；支持 Normal / 4K / 6K 三种输入模式
- NKRO HID 键盘、WS2812 灯效（31 颗逻辑灯，兼容 16 灯手台）、Windows HID LampArray
- 单文件 Web Serial 控制台：实时输入监视、配置读写、灯效测试与 BOOTSEL

[仓库](https://github.com/Rachellwell/ChuniDeck) · [Web 控制台](https://rachellwell.github.io/ChuniDeck/)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/turtleeye-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="assets/turtleeye-light.png" />
  <img src="assets/turtleeye-light.png" alt="TurtleEye 玳眼智孵：龟蛋与幼体智能识别小程序。右侧是龟蛋与破壳幼体的标本插画，幼体框在取景框中。" width="100%" />
</picture>

### TurtleEye · 玳眼智孵

想让龟蛋与幼体的识别更简单一些：拍照上传，拿到结果，再把记录留下来。

- 微信小程序：登录、拍照上传、识别结果、历史记录、反馈与生态科普
- FastAPI + SQLite 后端，负责接口与数据存储
- 已预留 `mock_predict()` 推理接口，真实识别模型接入中

## 常用工具

- **应用**：Python、FastAPI、SQLite、MySQL、JavaScript、微信小程序
- **固件**：C / C++、RP2040、Pico SDK、TinyUSB、CMake
- **工具**：Git、GitHub、Linux、VS Code
- **在学**：Flutter、数据分析

---

<sub>想做的东西还有很多。</sub>
