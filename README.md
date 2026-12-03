<div align="center">

# Hi, I'm Brot 👋

**把「重工具」塞进「小设备」** —— 在 Android 平板上跑 IDE 和 ESP32 工具链，在 Windows 上写 Rust

[![GitHub](https://img.shields.io/badge/GitHub-Brot588-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Brot588)

</div>

---

## 🔭 最近在做

### [EspForge](https://github.com/Brot588/EspForge) —— 平板上的 ESP32 IDE

> 写代码 → 编译 → 烧录 → 看日志 → 崩了定位到源码行，全程不用电脑、不用联网。
> ESP-IDF 5.2.5 和 xtensa 交叉工具链随资源包导入平板，`idf.py build` 就在本地跑。

<a href="https://github.com/Brot588/EspForge">
  <img src="https://raw.githubusercontent.com/Brot588/EspForge/main/docs/espforge-editor.png" alt="EspForge" width="100%" />
</a>

- **本地编译**：官方 ESP-IDF 工程结构（`CMakeLists.txt` + `main/`），切 ESP32 / ESP32-S3 自动 `set-target`
- **USB 直连烧录**：自己实现的 esptool 协议；ESP32-S3 走原生 USB-JTAG，不需要串口芯片
- **崩溃回溯解码**：`Guru Meditation` / `Backtrace` 解析成 `main.c:42`，点一下跳到编辑器那一行
- **git + 真 PTY 终端**：内置 git，`idf.py`、`vim`、`top` 都能跑
- 难点全在底层：glibc 工具链要跑在 bionic 上、App 的 seccomp 会把 glibc 杀掉、离线环境没有 venv —— 各绕过一遍

<p>
  <a href="https://github.com/Brot588/EspForge/releases/latest">
    <img src="https://img.shields.io/badge/下载-APK-2ea043?style=for-the-badge&logo=android&logoColor=white" alt="Download" />
  </a>
  <img src="https://img.shields.io/github/v/release/Brot588/EspForge?style=for-the-badge&color=4ea1ff" alt="Release" />
  <img src="https://img.shields.io/github/license/Brot588/EspForge?style=for-the-badge&color=e0b25c" alt="License" />
</p>

### [CodePad](https://github.com/Brot588/CodePad-Android) —— 平板上的离线 IDE

> 把 VS Code 的**编辑器**体验搬进平板：Monaco 编辑器 + 内置 C/C++/Rust/Python/JS 工具链，
> 没网也能编译、下断点、提交 Git。

<a href="https://github.com/Brot588/CodePad-Android">
  <img src="https://raw.githubusercontent.com/Brot588/CodePad-Android/main/docs/screenshot-git.png" alt="CodePad" width="100%" />
</a>

- **真 gdb 调试**：gdbserver + 自研 DWARF 解析，Rust 的 `String` / `Vec` / 结构体能直接展开
- **补全**：clangd（C/C++）、rust-analyzer（Rust）
- **内置 git 2.56.1**：改动列表、单文件暂存、diff、提交、历史
- **HTML 实时预览**：改代码不保存，右侧页面就变
- 工具链随 APK 打包（约 220 MB），**不需要 Termux、不需要 root**；目前是实验版，别当日常工具用

### [纸阅](https://github.com/Brot588/paperread) —— Windows 上的离线 PDF 阅读器

> 打开文档、按词搜索、跳到命中位置，侧栏顺手给出目录、缩写表、图表索引和术语。
> **不接模型**，全部是确定性规则；1438 页的技术参考手册打开约 0.6 秒，全文索引加分析约 3 秒。

<a href="https://github.com/Brot588/paperread">
  <img src="https://raw.githubusercontent.com/Brot588/paperread/main/docs/concepts.png" alt="纸阅" width="100%" />
</a>

- **搜索**：命中高亮、结果列表、上下跳转，点结果直达那一页并滚到词上
- **概念面板**：从「中文（ABC）」抽缩写对照（`SPI = 串行外设接口`）、抓表/图标题建索引、按 IDF 挑术语，全部可追溯回原文
- **阅读**：页面虚拟化、Ctrl+滚轮锚点缩放、整页/适宽、记住进度与窗口位置、暗色夜读
- **Tauri + pdf.js + Rust**，安装包 3.6 MB，不联网、不上传任何文档

<p>
  <a href="https://github.com/Brot588/paperread/releases/latest">
    <img src="https://img.shields.io/badge/下载-MSI-2ea043?style=for-the-badge&logo=windows&logoColor=white" alt="Download" />
  </a>
  <img src="https://img.shields.io/github/v/release/Brot588/paperread?style=for-the-badge&color=4ea1ff" alt="Release" />
  <img src="https://img.shields.io/github/license/Brot588/paperread?style=for-the-badge&color=e0b25c" alt="License" />
</p>

## 📦 其它东西

| 项目 | 是什么 | 技术 |
| :-- | :-- | :-- |
| [**pixel-genesis**](https://github.com/Brot588/pixel-genesis) | 像素上帝模拟器：世界自己跑，你只能伸手干预，信仰值会记住你做过什么 | `Rust` · `macroquad` |
| [**mail**](https://github.com/Brot588/mail-rs) | 原生桌面邮件客户端：IMAP/SMTP、SQLite 本地缓存、多账户、会话聚合 | `Rust` · `GPUI` |
| [**HowToLiveBetter**](https://github.com/Brot588/HowToLiveBetter) | 高性价比人生指南：772 条建议，每条标成本、收益和证据等级 | `Markdown` |

## 🧰 顺手用的东西

<p>
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" />
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" />
  <img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white" />
  <img src="https://img.shields.io/badge/LLVM-262D3A?style=flat-square&logo=llvm&logoColor=white" />
  <img src="https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" />
</p>

## 📊 一些数字

<div align="center">

<img src="https://streak-stats.demolab.com?user=Brot588&theme=tokyonight&hide_border=true" />

<p>
  <img src="https://img.shields.io/github/followers/Brot588?style=flat-square&color=4ea1ff&label=followers" />
  <img src="https://img.shields.io/github/stars/Brot588/EspForge?style=flat-square&color=e0b25c&label=EspForge%20stars" />
  <img src="https://img.shields.io/github/stars/Brot588/CodePad-Android?style=flat-square&color=e0b25c&label=CodePad%20stars" />
  <img src="https://img.shields.io/github/stars/Brot588/paperread?style=flat-square&color=e0b25c&label=paperread%20stars" />
  <img src="https://img.shields.io/github/last-commit/Brot588/EspForge?style=flat-square&color=2ea043&label=EspForge%20last%20commit" />
</p>

</div>

> 想看更详细的统计，[点这里](https://github.com/Brot588?tab=repositories)。

## 📫 找我

有问题或想法，开个 [Issue](https://github.com/Brot588/paperread/issues) 就行 —— EspForge、CodePad 和纸阅都在收。

<div align="center">

<sub><i>注册了十几次 GitHub 才成功的那一次，现在还挺值。</i></sub>

</div>
