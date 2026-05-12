# CUDA Compile Pipeline Visualizer

> 互動式展示 Rust → CUDA 編譯流程與 GPU 記憶體配置，靈感來自 Nvidia CUDA-Oxide

## 功能特色
- 🔧 **五階段編譯流程** — Rust → LLVM IR → PTX → CUBIN → GPU Execute
- 🦀 **互動式程式碼檢視** — Rust / PTX / CUBIN 三標籤切換
- 📦 **GPU 記憶體配置** — 可視化顯示 Kernel Code、Global、Shared、Textures 等配置
- 📊 **效能統計** — Binary Size、Registers/Thread、Shared Memory、Throughput
- ▶️ **即時編譯模擬** — 帶時間軸的編譯流程動畫
- 🖥️ **編譯日誌** — 即時輸出編譯階段資訊

## 控制選項
- **GPU 選擇** — RTX 4090 / A100 / H100 / V100
- **最佳化等級** — O0 ~ O3 / Oz
- **Architecture** — SM 8.6 (Ampere) / SM 8.9 (Ada) / SM 9.0 (Hopper)

## 快速開始

直接用瀏覽器開啟 `index.html`，點擊「▶ Compile & Run」開始互動演示。

## 技術規格
- 單一 HTML 檔案（31KB）
- 純 HTML + CSS + Vanilla JS
- 零外部依賴
- 響應式設計

## 開發背景
此工具由 AI 自動生成，靈感來自 2026-05-12 Hacker News 熱門話題 CUDA-Oxide（Nvidia 官方 Rust→CUDA 編譯器，347 points）。

生成日期：2026-05-12

## 授權
MIT License
