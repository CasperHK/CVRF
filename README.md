# 🚀 Custom Vue 3 Rspack Framework (CVRF)

一個基於 **Rspack** 與 **Vue 3** 生態系打造的極致效能、零水合地雷（No Hydration Hell）的企業級單頁應用（SPA）現代化開發框架。

## 🌟 核心設計理念

本框架旨在消除 Nuxt 在非 SEO 場景（如後台、SaaS）下的伺服器維護成本與 SSR 開發地雷，同時透過 **Rspack (Rust)** 與一眾 **Unplugin 插件**，完美重現 Nuxt 的**約定式路由**與**自動引入**等極致開發體驗。

## 🛠️ 技術棧組合 (Tech Stack)

*   **⚡ 構建引擎**: [Rspack / Rsbuild](https://rspack.rs) - Rust 驅動的極速打包工具，毫秒級熱更新。
*   **💚 核心框架**: [Vue 3](https://vuejs.org) - 使用 `<script setup>` 與 Composition API。
*   **🚦 路由管理**: [Vue Router](https://vuejs.org) + `unplugin-vue-router` 实现**約定式自動路由**。
*   **🍍 狀態管理**: [Pinia](https://vuejs.org) - 僅存放純前端本地狀態，輕量高效。
*   **📡 資料獲取**: [TanStack Query (Vue Query)](https://tanstack.com) - 強大的伺服器狀態與非同步快取管理。
*   **🧰 工具外掛**: [VueUse](https://vueuse.org) - 數百個開箱即用的響應式組合式函數（Hooks）。
*   **🧪 測試框架**: [Vitest](https://vitest.dev) - 基於 Vite/Rspack 生態的極速單元與元件測試。

---

## 📂 目錄結構 (Directory Structure)

本框架採用比照 Nuxt 規格的結構化目錄，讓專案管理井然有序：

```text
my-spa-framework/
├── .rsbuild/               # Rsbuild / Rspack 編譯設定
├── src/
│   ├── components/         # 通用元件 (自動引入，免 import)
│   ├── layouts/            # 頁面佈局模版 (如 default.vue, admin.vue)
│   ├── pages/              # 約定式路由資料夾 (新增檔案即自動生成路由)
│   │   ├── index.vue       # 對應路徑 /
│   │   ├── about.vue       # 對應路徑 /about
│   │   └── user/
│   │       └── [id].vue    # 動態路由，對應路徑 /user/:id
│   ├── stores/             # Pinia 狀態管理中心
│   ├── composables/        # 自訂的 Hooks (自動引入)
│   ├── App.vue             # 根元件 (處理動態 Layout 切換)
│   └── main.ts             # 應用程式進入點
├── src/__tests__/          # Vitest 測試程式碼
├── rsbuild.config.ts       # 框架核心設定檔
└── tsconfig.json           # TypeScript 設定
```

---

## ✨ 核心框架功能特性 (Framework Features)

### 1. 🤖 智慧自動引入 (Auto Imports)
您**完全不需要**在程式碼中寫 `import { ref, computed } from 'vue'` 或手動引入自訂元件與 VueUse 工具。
*   **Vue / VueUse API**: 直接使用即可。
*   **自訂組件**: 只要放在 `src/components/` 下，即可在任何頁面直接調用（支援 TS 型別提示）。

### 2. 📁 約定式路由 (File-based Routing)
無需手動維護龐大的 `router.ts` 路由表。
*   在 `src/pages/` 下建立檔案，編譯器會自動生成對應的 Vue Router 路由。
*   支援 `[id].vue` 語法，自動轉換為動態路由參數（動態路由自帶強型別驗證）。

### 3. 🎯 完美的狀態分工 (Pinia 🤝 TanStack Query)
*   **本地狀態 (Pinia)**：只儲存如 `isSidebarOpen`、`themeMode`、`jwtToken`。
*   **伺服器狀態 (TanStack Query)**：所有 API 請求（List/Detail/Update）全權交由 `useQuery` 與 `useMutation` 處理，內建自動快取、背景重刷與悲觀/樂觀更新。

### 4. 🎛️ 動態佈局系統 (Layouts)
在 `src/layouts/` 定義不同的版面（例如 `admin.vue`、`blank.vue`），並透過路由的 `meta` 欄位在 `App.vue` 中動態切換，實作最靈活的介面包裹。

---

## 🚀 快速開始 (Quick Start)

### 1. 安裝依賴
```bash
# 推薦使用 pnpm
pnpm install
```

### 2. 本地開發 (極速啟動)
```bash
pnpm dev
```
*啟動與熱更新（HMR）通常在 **50-100ms** 內完成。*

### 3. 建構生產環境檔案
```bash
pnpm build
```
*編譯完成後，`dist/` 資料夾內僅包含純靜態檔案（HTML/CSS/JS），可直接佈署至 AWS S3、GitHub Pages、Vercel 等任何靜態空間，**無任何伺服器維護成本**。*

### 4. 執行單元測試
```bash
pnpm test
```

---

## 🏆 相比 Nuxt 的優勢 (Why This Framework?)

1.  **⚡ 速度更快**：底層移除 Nuxt 沉重的 SSR 轉譯邏輯，搭配 Rspack 頂級 Rust 編譯優化，速度達到極致。
2.  **🛡️ 零前端地雷**：100% 客戶端渲染（CSR）。可放心大膽在任何地方調用 `window`、`document`、`localStorage`，永久告別 `Hydration Mismatch` 錯誤。
3.  **💸 運維成本為零**：不需要 Node.js 伺服器運行環境，主機永遠不會因為流量過大或記憶體洩漏（Memory Leak）而崩潰。
