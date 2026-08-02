# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 這個 repo 是什麼

RAG 加密貨幣情資資料庫的**文件交接區**，不是程式碼專案 — 沒有建置、測試或 lint 指令。內容只有情資來源清單（JSON／Markdown）與學術論文 PDF。整體結構與資料格式見 @README.md。

## 重要規則

- **預設以繁體中文回應**，文件內容也以繁體中文撰寫。
- **兩個 JSON 的權威關係**：`aws交給學長/情資列表/REALTIME AGENT CORE情資.json` 是來源主登記檔；`CRAWL RESOURCE.json` 是實際爬蟲狀態表（`crawled` / `not_crawled`），兩者刻意存在差異（爬蟲實作時的調整，如 CME_FedWatch → CME_OpenMarkets），不要把它們「同步成一致」。
- **新增情資來源時必須三檔同步**：主登記檔（用檔尾 `USER_TEMPLATE`）、`來源標題分類與HML價值清單.md`、以及 `CRAWL RESOURCE.json`（若納入爬蟲）。
- **H/M/L 價值分層**貫穿全 repo：JSON 的 `LEVEL` 欄位（HIGH/MEDIUM/LOW）與 ESSAY 資料夾 PDF 檔名前綴（`H-`/`M-`/`L-`）是同一套邏輯，新增檔案時要遵守。
- 目錄與檔名含中文（UTF-8/CJK），shell 指令記得加引號。
