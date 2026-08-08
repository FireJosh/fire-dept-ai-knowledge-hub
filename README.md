# 臺東縣消防局智慧政務知識中樞系統設計文檔

## System Design Document for Fire Department Intelligent Governance Knowledge Hub（平戰結合・Qdrant混合搜尋・公文撰寫）

> 對應競賽提案：「你的痛，AI來醫－臺東縣政府流程優化創新競賽計畫」第一階段-探索型競賽提案（臺東縣消防局／資通作業科&科技救災分隊）。本文件為提案構想之延伸技術 PRD，供實際動工開發之工程團隊使用，非競賽 3 頁篇幅限制版本。
>
> **修訂說明**：本版本納入工程師會議（2026-08-09）決議之技術方向調整——導入 **Qdrant 向量資料庫**（地端 Docker 自架）與 **Obsidian** 搭配實現向量＋關鍵字**混合搜尋（Hybrid Search）**；LLM Provider 新增 **OpenAI**，與 Gemini 並列可切換；文件前處理管線導入微軟開源工具 **[microsoft/markitdown](https://github.com/microsoft/markitdown)** 取代原自訂清洗腳本；並新增「**公文撰寫**」為第四大功能模組。

### 目錄 / Table of Contents
1. [系統概述 / System Overview](#系統概述--system-overview)
2. [技術架構 / Technical Architecture](#技術架構--technical-architecture)
3. [系統模組架構 / Module Architecture](#系統模組架構--module-architecture)
4. [功能需求 / Functional Requirements](#功能需求--functional-requirements)
5. [資料模型 / Data Models](#資料模型--data-models)
6. [系統架構圖 / System Architecture Diagram](#系統架構圖--system-architecture-diagram)
7. [工作流程圖 / Workflow Diagrams](#工作流程圖--workflow-diagrams)
8. [組件規格 / Component Specifications](#組件規格--component-specifications)
9. [程式庫結構 / Repository Layout](#程式庫結構--repository-layout)
10. [開發規範 / Development Standards](#開發規範--development-standards)

## 系統概述 / System Overview

本系統為臺東縣消防局打造之**平戰結合智慧政務知識中樞**，將地端開源工具（Obsidian、Qdrant、AnythingLLM、LiteLLM、MarkItDown）與雲端企業級 API（OpenAI、Google Gemini）安全縫合，在「零伺服器預算（雲端服務零支出）、辦公電腦無獨立顯卡、缺乏專職軟體工程師」的財政與硬體制約下，同時服務**日常常態公務**與**天災應變中心（EOC）開設**兩種情境。系統服務對象涵蓋局處內外勤同仁，以及災時跨局處輪班進駐之聯絡人員；平時處理高頻率公文函釋與行政庶務報表，災時則需瞬間吞吐並整合巨量、非結構化的災情日誌、調度紀錄與決策裁量。

**核心價值主張：**
- 消除法規函釋與歷史災害處置日誌的「考古式」翻找，將數小時至數天的查找時間壓縮至秒級語意檢索
- 以 **Qdrant 向量資料庫**結合 Obsidian Markdown 語料，實現**向量語意＋關鍵字**混合搜尋（Hybrid Search），兼顧語意模糊查詢與精確法條/文號比對
- 新增**公文撰寫**功能：檢索歷史相似公文與範本後，由 LLM 生成初稿，同仁基於初稿修改定稿，大幅縮短擬稿時間
- 終結各分隊回傳格式紛雜（Word、Excel、LINE 訊息、圖片）行政報表的人工比對與剪貼重工
- 將特定資深同仁的隱性協調默契與行政裁量經驗結構化沉澱，弭平人員輪調與輪班交接斷層
- 以 Obsidian 雙向連結知識圖譜取代傳統結構化圖形資料庫（如 Neo4j），地端服務零雲端費用、不懼斷網
- 科室／分隊工作區與 Qdrant Collection 完全隔離，同時解決檢索精準度與機關內部「權責隔離」痛點
- 地端 PII 去識別化網閘層，確保機敏資訊在送出機關前即完成遮蔽，符合資安合規
- LLM Provider 採 **OpenAI（GPT-4o/4.1）與 Google Gemini 並列可切換**設計，並支援平時（免費/低成本額度）與災時高頻查詢（Pay-as-you-go 或地端 Llama 3／Gemma）的彈性算力模式
- 導入 **MarkItDown** 作為文件前處理標準管線，統一將 Word/Excel/PDF/圖片等異質檔案轉為結構清晰的 Markdown，取代自行維護的清洗腳本，降低前處理維護成本
- Hermes-Agent 雙向自動化閉環，將 Agent 功能從單向存檔升級為自動歸檔＋自動擬答回覆

**資料範疇：**
- 常態公文函釋：歷年局處公文、法規依據、行政庶務報表（裝備檢查、宣導業務等）
- EOC 應變日誌：災情通報、調度紀錄、跨機關協調紀錄、決策裁量
- 歷史公文範本庫：供「公文撰寫」模組檢索之相似前例與制式範本
- 跨科室歷史業務資料：依科室／分隊分流之獨立歷史檔案庫（Obsidian 資料夾 ＋ Qdrant Collection 雙重隔離）

## 技術架構 / Technical Architecture

| Layer | 選用技術 | 對應套件/服務 | 版本要求 |
|-------|---------|--------------|---------|
| **知識底座** | **Obsidian**（地端去中心化 Markdown 知識庫，雙向連結 Bi-directional Linking） | Obsidian Desktop | >=1.5.0 |
| **向量檢索層** | **Qdrant**（地端 Docker 自架向量資料庫，支援向量＋關鍵字 Hybrid Search） | `qdrant-client`, Docker image `qdrant/qdrant` | >=1.10.0 |
| **文件前處理管線** | **Microsoft MarkItDown**（Office/PDF/圖片統一轉換 Markdown，取代自訂清洗腳本） | `markitdown` | 最新穩定版 |
| **檢索前端** | **AnythingLLM 桌面版**（混合式檢索 Hybrid RAG、工作區隔離 Workspace Isolation，向量後端串接 Qdrant） | AnythingLLM Desktop | >=1.6.0 |
| **安全代理層** | **LiteLLM**（地端代理中轉、PII 去識別化網閘） | `litellm` | >=1.4.0 |
| **雲端 LLM 服務** | **OpenAI API**（GPT-4o/GPT-4.1）與 **Google Gemini API**（Gemini 2.5 Flash）並列可切換 | `openai`, `google-generativeai` | >=1.40.0 / >=0.8.0 |
| **地端備援模型** | **Ollama 本地模型**（Llama 3、Gemma，斷網或高頻降載時切換） | `ollama` | >=0.3.0 |
| **自動化 Agent** | **Hermes-agent**（LINE/Email 雙向自動回覆腳本）<br/>**Agentmemory**（動態記憶機制） | 團隊封裝腳本（基於 [nousresearch/hermes-agent](https://github.com/nousresearch/hermes-agent)、[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)） | 內部封裝版 |
| **資料前處理** | **Python 3.11+**（MarkItDown 呼叫、批次流程、Frontmatter 標註） | `python` | >=3.11 |
| **PII 去識別化** | **正規表示式規則引擎** + 在地特定詞庫過濾 | 內建實作 | - |
| **儲存格式** | **Markdown**（Obsidian vault，UTF-8）<br/>**向量索引**（Qdrant Collection，per-workspace 隔離）<br/>**JSON**（設定檔、歸檔中繼資料） | 純文字檔案系統 + Qdrant | - |
| **通訊整合** | **LINE Messaging API**（機關公務 LINE 帳號）<br/>**SMTP/IMAP**（電子郵件收發） | `line-bot-sdk`, `imaplib`/`smtplib` | 內建/最新穩定版 |
| **進度監控** | **Logging**（結構化日誌）<br/>**tqdm**（批次處理進度） | `logging`, `tqdm` | >=4.67.0 |

> **關於「零伺服器預算」**：Qdrant 採**地端 Docker 自架**於既有辦公電腦，不新增雲端服務訂閱費用，維持提案核心「零建置預算」精神；僅雲端 LLM 推理（OpenAI/Gemini）依用量計費或使用免費額度。

## 系統模組架構 / Module Architecture

### 模組角色定義

```mermaid
graph TB
    subgraph "系統四大模組 / Core Modules"
        KnowledgeGraph[知識圖譜模組<br/>Obsidian Knowledge Graph]
        RetrievalQA[檢索問答模組<br/>Qdrant Hybrid Search + AnythingLLM]
        DraftingModule[公文撰寫模組<br/>Document Drafting Assistant]
        AutomationAgent[自動化模組<br/>Hermes-Agent]
    end

    subgraph "外部資源 / External Resources"
        RawDocs[(原始文件<br/>公文/EOC日誌/報表)]
        MarkItDown[MarkItDown<br/>文件轉換管線]
        ObsidianVault[(Obsidian Vault<br/>Markdown 雙向連結庫)]
        QdrantDB[(Qdrant<br/>向量資料庫 地端Docker)]
        LLMProviders[OpenAI / Gemini API<br/>可切換 Provider]
        LineEmail[(LINE / Email<br/>公務通報管道)]
    end

    RawDocs --> MarkItDown --> KnowledgeGraph
    KnowledgeGraph --> ObsidianVault
    ObsidianVault -->|向量化索引| QdrantDB
    QdrantDB --> RetrievalQA
    RetrievalQA <--> LLMProviders
    RetrievalQA --> DraftingModule
    DraftingModule <--> LLMProviders
    DraftingModule -->|定稿歸檔| KnowledgeGraph
    RetrievalQA --> AutomationAgent
    AutomationAgent <--> LineEmail
    AutomationAgent -->|歸檔新知識| KnowledgeGraph

    %% 自動化回饋迴路：Agent 擷取通報內容回寫知識庫
    LineEmail -.->|自動擷取歸檔| AutomationAgent
```

### 模組職責規格

| 模組 | 核心職責 | 輸入 | 輸出 | 可配置項 |
|------|---------|------|------|---------|
| 知識圖譜模組 | 1. 透過 MarkItDown 統一將 Word/Excel/PDF/圖片轉為 Markdown<br/>2. 清洗去噪與 Frontmatter 標註<br/>3. 雙向連結錨定（法規依據、處置報告、機具、跨機關名冊）<br/>4. 節點（Node）與邊（Edge）網狀關聯自動織構 | 歷年公文、EOC 日誌、專案 PDF、科室報表 | 結構化 Markdown 知識庫（Obsidian Vault） | MarkItDown 轉換選項、清洗規則、Frontmatter 標籤 schema |
| 檢索問答模組 | 1. 科室／分隊工作區與 Qdrant Collection 雙重隔離管理<br/>2. **向量＋關鍵字混合搜尋**（Hybrid Search：Dense Vector + BM25/Sparse）<br/>3. 全景脈絡關聯檢索（跨檔案、跨年度）<br/>4. 答覆強制附原始 Markdown 跳轉 Link | 同仁口語化查詢、科室專屬 Workspace/Collection 資料 | 檢索答覆＋原文 Link（可回跳 Obsidian） | Embedding 模型、混合搜尋權重（vector/keyword 比例）、檢索 Top-K |
| 公文撰寫模組 | 1. 依公文類型/關鍵字混合搜尋歷史相似公文與制式範本<br/>2. 交由 LLM 生成公文初稿（含格式、稱謂、依據段落）<br/>3. 提供承辦同仁編輯介面與定稿確認<br/>4. 定稿後自動歸檔回知識圖譜供未來檢索 | 公文類型、主旨關鍵字、承辦人輸入要點 | 公文初稿（含引用前例來源）、定稿記錄 | 範本庫、生成語氣/格式模板、是否強制人工核稿 |
| 自動化模組 | 1. LINE/Email 監聽與自動巡檢<br/>2. 關鍵要素擷取轉 Markdown 自動歸檔<br/>3. 比對科室歷史庫生成精準擬答<br/>4. 動態記憶（Agentmemory）管理對話脈絡 | 各單位傳回之非結構化文檔、通報訊息 | 自動歸檔記錄、自動擬答回覆 | 巡檢頻率、信心分數閾值、回覆模板 |

### LLM Provider 配置策略

```json
{
  "llm_providers": {
    "peacetime_config": {
      "description": "平時常態行政 - 免費/低成本額度優先",
      "primary": "openai/gpt-4o-mini",
      "alternative": "google/gemini-2.5-flash",
      "billing": "usage_based_low_cost"
    },
    "high_quality_drafting_config": {
      "description": "公文撰寫 - 需較高生成品質",
      "primary": "openai/gpt-4.1",
      "alternative": "google/gemini-2.5-pro"
    },
    "eoc_high_frequency_config": {
      "description": "EOC 開設高頻查詢 - 企業計費模式",
      "primary": "openai/gpt-4o-mini",
      "alternative": "google/gemini-2.5-flash",
      "billing": "pay-as-you-go"
    },
    "offline_fallback_config": {
      "description": "斷網或成本控管 - 地端模型",
      "provider": "ollama/llama3.1:8b",
      "fallback_alt": "ollama/gemma2:9b"
    }
  },
  "provider_configs": {
    "openai": {
      "api_key": "${OPENAI_API_KEY}",
      "base_url": "https://api.openai.com/v1",
      "max_retries": 3,
      "timeout": 60
    },
    "gemini": {
      "api_key": "${GEMINI_API_KEY}",
      "base_url": "https://generativelanguage.googleapis.com/v1",
      "max_retries": 3,
      "timeout": 30
    },
    "ollama": {
      "base_url": "http://localhost:11434",
      "timeout": 60
    }
  },
  "qdrant": {
    "host": "localhost",
    "port": 6333,
    "collections_per_workspace": true,
    "hybrid_search": {
      "enabled": true,
      "vector_weight": 0.6,
      "keyword_weight": 0.4
    }
  },
  "mode_switch": {
    "trigger": "manual | eoc_activation_signal",
    "auto_revert_after_hours": 72
  },
  "monitoring": {
    "track_usage": true,
    "cost_tracking": true,
    "pii_masking_audit": true
  }
}
```

### 品質控制標準 / Quality Control Standards

#### PII 去識別化準確率標準 (0-10 分)
- **9-10 分**：所有人名、詳細地址、電話等機敏資訊完全遮蔽，無漏判
- **7-8 分**：高度遮蔽，僅有極少數邊緣案例（如罕見姓氏）未捕捉
- **5-6 分**：基本遮蔽，存在可接受之漏判率（需人工複核佐證）
- **0-4 分**：明顯漏判，須立即停用該規則並重新校正

#### 品質閾值設定
- **自動放行閾值**：PII 遮蔽準確率 >= 9.0（低於此值強制人工複核後才可送出雲端，無論 OpenAI 或 Gemini 皆適用）
- **檢索答覆連結完整率**：答覆附帶原文 Link 之比例須 >= 99%
- **混合搜尋召回率**：Top-5 結果須涵蓋人工標註之相關文件 >= 90%
- **公文初稿可用率**：承辦同仁採納初稿（僅需微調而非重寫）之比例須 >= 70%
- **自動回覆信心分數閾值**：Hermes-Agent 自動發送回覆需信心分數 >= 8.0，低於閾值轉人工複核佇列
- **工作區隔離驗證**：跨科室資料零洩漏（每次部署須執行 Obsidian 資料夾與 Qdrant Collection 雙重隔離驗證測試）

#### 具體評分細則
- **混合搜尋相關性分數 (0-10分)**：
  - 9-10分：答覆完全命中查詢意圖，向量語意與關鍵字精確比對皆命中
  - 7-8分：高度相關，僅缺少部分次要脈絡
  - 5-6分：基本相關，需同仁自行延伸查閱
  - 0-4分：答非所問或未檢索到有效節點

- **公文初稿品質分數 (0-10分)**：
  - 9-10分：格式、稱謂、法規依據段落完整正確，僅需微調用字
  - 7-8分：結構正確，部分內容需承辦人補充
  - 5-6分：格式大致正確，需明顯修改
  - 0-4分：格式錯誤或內容偏題，不具參考價值

- **知識圖譜連結完整度分數 (0-10分)**：
  - 10分：所有應錨定之法規/報告/名冊皆已雙向連結
  - 8-9分：絕大多數已連結，少量新節點待補
  - 6-7分：核心節點已連結，邊緣節點待補
  - 0-5分：連結稀疏，圖譜尚未成形

- **綜合品質分數計算公式**：
  ```
  overall_quality = (pii_masking_score * 0.30 +
                    hybrid_search_relevance_score * 0.30 +
                    drafting_quality_score * 0.20 +
                    graph_connectivity_score * 0.20)
  ```

#### 重試與人工複核觸發邏輯
- **PII 遮蔽準確率 < 9.0**：阻斷送出，轉人工複核佇列，不重試自動放行
- **自動回覆信心分數 < 8.0**：暫緩發送，標記待複核，由承辦同仁確認後手動發送
- **公文初稿一律強制人工核稿**：無論品質分數高低，定稿前須經承辦人確認後才可正式發文
- **檢索無結果**：記錄為知識缺口（Knowledge Gap），提示同仁可能需要新建 Markdown 節點

## 功能需求 / Functional Requirements

### 核心功能模組

| 模組 | 主要行為 | 優先級 | 估時 |
|------|---------|-------|------|
| **MarkItDown 文件前處理** | 導入 MarkItDown 批次轉換 Word/Excel/PDF/圖片為 Markdown，取代自訂清洗腳本 | P0 | 3d |
| **知識圖譜建構** | 清洗後之 Markdown 匯入 Obsidian Vault 並建立雙向連結 | P0 | 3d |
| **Qdrant 混合搜尋建置** | 地端 Docker 部署 Qdrant，建立向量＋關鍵字混合索引，串接 AnythingLLM 向量後端，並依科室建立獨立 Collection | P0 | 5d |
| **PII 去識別化安全代理** | 部署 LiteLLM 代理層，實作正規表示式＋在地詞庫過濾規則，毫秒級遮蔽人名/地址 | P0 | 3d |
| **答覆跳轉 Link 機制** | 檢索結果強制附原始 Markdown 文件路徑，前端一鍵跳轉回 Obsidian 查看脈絡 | P1 | 2d |
| **公文撰寫助手** | 混合搜尋檢索歷史相似公文/範本，交由 OpenAI/Gemini 生成初稿，提供承辦同仁編輯與定稿介面 | P1 | 5d |
| **Hermes-Agent 自動回覆與歸檔** | 對接機關 LINE 帳號與 Email，自動巡檢/擷取/生成擬答/回傳，並歸檔至知識庫 | P1 | 6d |
| **平戰模式切換** | 實作 EOC 開設觸發訊號，一鍵切換 Pay-as-you-go 計費或地端 Llama/Gemma 模型 | P1 | 2d |
| **進度監控與品質報表** | 實時處理進度、PII 遮蔽稽核紀錄、混合搜尋召回率、公文初稿採納率儀表板 | P2 | 2d |

### 功能詳細規格

#### 1. MarkItDown 文件前處理
- **統一轉換管線**：以 [microsoft/markitdown](https://github.com/microsoft/markitdown) 取代自訂 Python 清洗腳本，支援 Word/Excel/PowerPoint/PDF/圖片（含 OCR）等常見格式直接轉為結構清晰的 Markdown
- **RAG 前處理標準化**：轉換結果直接作為 Obsidian 節點內容與 Qdrant 向量化來源，減少格式落差
- **保留原始結構**：表格、標題階層盡量保留，利於後續切塊（chunking）與檢索精準度

#### 2. 知識圖譜建構
- **雙向連結自動錨定**：依 Frontmatter 標籤（法規依據、處置報告、機具、名冊）自動建立節點間連結
- **與 Qdrant 同步**：Obsidian Vault 內容變動時觸發向量重新索引，維持圖譜與向量庫一致性

#### 3. Qdrant 混合搜尋建置
- **Hybrid Search**：Dense Vector（語意相似度）＋ Sparse/BM25（關鍵字精確比對，如公文文號、法條編號）加權合併排序
- **科室隔離 Collection**：每個科室/分隊建立獨立 Qdrant Collection，與 AnythingLLM Workspace 一一對應
- **地端部署**：Docker Compose 佈署於辦公電腦或機關內部伺服器，不產生雲端訂閱費用

#### 4. PII 去識別化安全代理
- **地端執行**：提示詞與檢索片段在送出機關前，於 LiteLLM 層完成去識別化，不外流未遮蔽原文，無論後續送往 OpenAI 或 Gemini 皆一致套用
- **規則引擎**：正規表示式（電話、身分證字號格式）＋ 在地特定詞庫（地名、機關名稱白名單）
- **稽核留存**：每次遮蔽動作留下稽核紀錄，供資安合規複查

#### 5. 公文撰寫助手
- **前例檢索**：依公文類型、主旨關鍵字於 Qdrant 混合搜尋歷史相似公文與制式範本
- **初稿生成**：LLM（預設 OpenAI GPT-4.1，可切換 Gemini）依範本格式與前例內容生成初稿，附上引用前例來源
- **人工核稿強制關卡**：初稿一律需承辦同仁編輯確認後才可定稿發文，不可繞過
- **定稿回饋歸檔**：定稿內容自動轉 Markdown 歸檔回知識圖譜，成為下次檢索之新前例

#### 6. Hermes-Agent 自動回覆與歸檔
- **雙向閉環**：由單向存檔升級為自動歸檔＋主動回覆
- **月底盤點/災後撤除情境**：自動巡檢各單位傳回之非結構化文檔，擷取關鍵要素轉 Markdown 歸檔
- **精準擬答**：比對科室專屬歷史庫，針對常見行政庶務或災害通報問題自動生成擬答並回傳原通報管道

#### 7. 平戰模式切換
- **觸發機制**：手動觸發或 EOC 開設訊號自動觸發
- **降級路徑**：雲端高頻查詢成本超標時，一鍵切換地端 Llama 3 / Gemma 模型，維持服務不中斷

## 資料模型 / Data Models

### 常數定義

科室清單、PII 規則詞庫、Qdrant Collection 命名規則、品質標準閾值等常數將於實作時定義於 `src/constants/`。

### 資料類型定義

```python
from dataclasses import dataclass, field
from enum import Enum
from typing import List, Dict, Optional, TypedDict
import time


# ----------------------------------------------------------------------------
# region                            核心資料模型 (Core Data Models)
# ----------------------------------------------------------------------------

# region 枚舉類型 (Enum Types)

class DocumentSource(Enum):
    """文件來源枚舉"""
    OFFICIAL_DOCUMENT = "official_document"   # 常態公文函釋
    EOC_LOG = "eoc_log"                       # EOC 應變日誌
    ADMIN_REPORT = "admin_report"             # 行政庶務報表
    LINE_MESSAGE = "line_message"             # LINE 訊息匯出
    IMAGE_OCR = "image_ocr"                   # 圖片 OCR 擷取
    DRAFTING_TEMPLATE = "drafting_template"   # 公文制式範本

class WorkspaceRole(Enum):
    """科室/分隊工作區枚舉（對應 AnythingLLM Workspace 與 Qdrant Collection）"""
    INFO_COMM_DIVISION = "資通作業科"
    TECH_RESCUE_TEAM = "科技救災分隊"
    OTHER_DIVISION = "其他科室"

class PIIEntityType(Enum):
    """機敏資訊類型枚舉"""
    PERSON_NAME = "person_name"
    DETAILED_ADDRESS = "detailed_address"
    PHONE_NUMBER = "phone_number"
    NATIONAL_ID = "national_id"
    OTHER_SENSITIVE = "other_sensitive"

class OperationMode(Enum):
    """平戰模式枚舉"""
    PEACETIME = "peacetime"          # 常態行政
    EOC_ACTIVATED = "eoc_activated"  # 應變中心開設中

class ReplyChannel(Enum):
    """自動回覆管道枚舉"""
    LINE = "line"
    EMAIL = "email"

class LLMProviderType(Enum):
    """LLM Provider 枚舉"""
    OPENAI = "openai"
    GEMINI = "gemini"
    OLLAMA_LOCAL = "ollama_local"

class SearchMode(Enum):
    """檢索模式枚舉"""
    VECTOR_ONLY = "vector_only"
    KEYWORD_ONLY = "keyword_only"
    HYBRID = "hybrid"

class DraftingStatus(Enum):
    """公文撰寫狀態枚舉"""
    DRAFT_GENERATED = "draft_generated"     # LLM 已生成初稿
    UNDER_REVIEW = "under_review"           # 承辦人編輯中
    FINALIZED = "finalized"                 # 已定稿歸檔
    REJECTED = "rejected"                   # 初稿不採用

class ProcessingStatus(Enum):
    """處理狀態枚舉"""
    PENDING = "pending"
    PROCESSING = "processing"
    COMPLETED = "completed"
    FAILED = "failed"
    NEEDS_MANUAL_REVIEW = "needs_manual_review"

class ErrorType(Enum):
    """錯誤類型枚舉"""
    API_CONNECTION = "api_connection"
    PII_MASKING_LOW_CONFIDENCE = "pii_masking_low_confidence"
    QDRANT_INDEX_FAILURE = "qdrant_index_failure"
    MARKITDOWN_CONVERSION_FAILURE = "markitdown_conversion_failure"
    TIMEOUT = "timeout"
    AUTHENTICATION = "authentication"
    RATE_LIMIT = "rate_limit"
    CHANNEL_SEND_FAILURE = "channel_send_failure"
    OTHER = "other"

# endregion

# region 核心資料結構 (Core Data Structures)

class NodeMetadata(TypedDict, total=False):
    """知識節點元數據結構"""
    tag: str                    # 節點標籤/類別
    workspace: str              # 所屬科室工作區
    qdrant_collection: str      # 對應 Qdrant Collection 名稱
    linked_regulations: List[str]  # 連結之法規依據
    linked_equipment: List[str]    # 連結之機具名冊

@dataclass
class KnowledgeNode:
    """知識圖譜節點（Obsidian Markdown 文件，經 MarkItDown 轉換產出）"""
    id: str
    title: str
    content: str
    source: DocumentSource
    file_path: str                  # Obsidian vault 內相對路徑
    backlinks: List[str] = field(default_factory=list)   # 雙向連結節點 ID
    metadata: NodeMetadata = field(default_factory=dict)
    vector_indexed: bool = False    # 是否已於 Qdrant 完成向量化索引
    created_at: float = field(default_factory=time.time)

@dataclass
class HybridSearchQuery:
    """混合搜尋請求"""
    query_id: str
    workspace: WorkspaceRole
    raw_question: str
    masked_question: str            # 經 PII 遮蔽後之問題
    search_mode: SearchMode = SearchMode.HYBRID
    vector_weight: float = 0.6
    keyword_weight: float = 0.4
    top_k: int = 5
    timestamp: float = field(default_factory=time.time)

@dataclass
class HybridSearchResult:
    """混合搜尋答覆結果"""
    query_id: str
    answer: str
    source_node_ids: List[str]
    vector_scores: Dict[str, float] = field(default_factory=dict)   # node_id -> 向量分數
    keyword_scores: Dict[str, float] = field(default_factory=dict)  # node_id -> 關鍵字分數
    jump_links: List[str] = field(default_factory=list)   # Obsidian 跳轉連結
    combined_relevance_score: Optional[float] = None
    llm_provider: LLMProviderType = LLMProviderType.OPENAI
    timestamp: float = field(default_factory=time.time)

@dataclass
class DraftingRequest:
    """公文撰寫請求"""
    request_id: str
    workspace: WorkspaceRole
    document_type: str              # 公文類型（函/簽/公告等）
    subject_keywords: List[str]
    author_notes: str               # 承辦人輸入之要點
    reference_node_ids: List[str] = field(default_factory=list)  # 混合搜尋命中之前例
    timestamp: float = field(default_factory=time.time)

@dataclass
class DraftingResult:
    """公文撰寫結果"""
    request_id: str
    draft_content: str
    source_precedent_ids: List[str] = field(default_factory=list)
    llm_provider: LLMProviderType = LLMProviderType.OPENAI
    quality_score: Optional[float] = None      # 0-10 分
    status: DraftingStatus = DraftingStatus.DRAFT_GENERATED
    reviewer: Optional[str] = None
    finalized_node_id: Optional[str] = None    # 定稿後回寫知識圖譜之節點 ID
    timestamp: float = field(default_factory=time.time)

@dataclass
class PIIMaskingResult:
    """PII 去識別化結果"""
    original_text_hash: str         # 不存原文，僅存 hash 供稽核比對
    masked_text: str
    detected_entities: List[PIIEntityType] = field(default_factory=list)
    masking_confidence: float = 0.0    # 0-10 分
    processing_time_ms: float = 0.0
    timestamp: float = field(default_factory=time.time)

@dataclass
class AutoReplyRecord:
    """Hermes-Agent 自動回覆記錄"""
    record_id: str
    channel: ReplyChannel
    incoming_message: str
    generated_reply: str
    confidence_score: float             # 0-10 分
    auto_sent: bool                     # 是否已自動發送（低於閾值則為 False）
    reviewer: Optional[str] = None
    timestamp: float = field(default_factory=time.time)

@dataclass
class ArchiveRecord:
    """自動歸檔記錄"""
    record_id: str
    source_channel: ReplyChannel
    extracted_node: KnowledgeNode
    workspace: WorkspaceRole
    timestamp: float = field(default_factory=time.time)

@dataclass
class WorkspaceConfig:
    """科室工作區設定"""
    workspace: WorkspaceRole
    vault_subfolder: str
    qdrant_collection: str
    embedding_model: str
    isolated: bool = True

# endregion

# region 處理與狀態管理 (Processing & State Management)

@dataclass
class ErrorRecord:
    """錯誤記錄"""
    error_type: ErrorType
    error_message: str
    timestamp: float
    retry_attempt: int
    component_name: str
    recovery_action: str
    context_data: Dict[str, str] = field(default_factory=dict)

@dataclass
class ProcessingState:
    """單筆處理流程狀態"""
    current_document: KnowledgeNode
    pii_masking_result: Optional[PIIMaskingResult]
    search_result: Optional[HybridSearchResult]
    drafting_result: Optional[DraftingResult]
    auto_reply_record: Optional[AutoReplyRecord]
    processing_status: ProcessingStatus = ProcessingStatus.PENDING
    operation_mode: OperationMode = OperationMode.PEACETIME
    error_history: List[ErrorRecord] = field(default_factory=list)

# endregion

# ----------------------------------------------------------------------------
# endregion
# ----------------------------------------------------------------------------


# ----------------------------------------------------------------------------
# region                      批次與報告模型 (Batch & Report Models)
# ----------------------------------------------------------------------------

class ProcessingConfig(TypedDict, total=False):
    """處理配置結構"""
    max_retries: int
    timeout_seconds: int
    batch_size: int
    pii_confidence_threshold: float
    reply_confidence_threshold: float
    hybrid_search_vector_weight: float

@dataclass
class QualityReport:
    """單一批次品質報告"""
    batch_id: str
    total_documents: int
    processed_documents: int
    pii_masking_avg_score: float
    hybrid_search_relevance_avg_score: float
    drafting_quality_avg_score: float
    graph_connectivity_avg_score: float
    overall_quality_score: float
    manual_review_count: int
    error_summary: Dict[ErrorType, int] = field(default_factory=dict)
    batch_start_time: float = field(default_factory=time.time)
    batch_end_time: Optional[float] = None

# ----------------------------------------------------------------------------
# endregion
# ----------------------------------------------------------------------------
```

## 系統架構圖 / System Architecture Diagram

```mermaid
graph TB
    subgraph "資料準備與圖譜清洗層 / Data Pre-processing Layer"
        RawInput[原始文件<br/>公文/EOC日誌/PDF/報表]
        MarkItDownEngine[MarkItDown<br/>統一文件轉Markdown]
    end

    subgraph "地端知識底座 / Local Knowledge Base"
        ObsidianVault[(Obsidian Vault<br/>雙向連結知識圖譜)]
        QdrantDB[(Qdrant<br/>向量資料庫 地端Docker<br/>Per-Workspace Collection)]
    end

    subgraph "前端交互與科室隔離檢索層 / Frontend & Isolated Search Layer"
        AnythingLLMFrontend[AnythingLLM 桌面版]
        WorkspaceRouter[科室分流路由<br/>Workspace Router]
        HybridSearchEngine[混合搜尋引擎<br/>Vector + Keyword/BM25]
    end

    subgraph "公文撰寫層 / Document Drafting Layer"
        DraftingAssistant[公文撰寫助手<br/>前例檢索 + LLM生成初稿]
        HumanReview[承辦人人工核稿]
    end

    subgraph "安全中轉與資安合規網閘層 / Security & Proxy Layer"
        LiteLLMProxy[LiteLLM 代理中轉]
        PIIMasking[PII 去識別化規則引擎<br/>正規表示式 + 在地詞庫]
    end

    subgraph "雲端算力外包與智能自動回覆層 / LLM Inference & Auto-Reply Layer"
        OpenAIAPI[OpenAI API<br/>GPT-4o / GPT-4.1]
        GeminiAPI[Google Gemini API<br/>可切換 Provider]
        OllamaLocal[Ollama 本地模型<br/>Llama 3 / Gemma]
        ModeSwitcher[平戰模式切換器<br/>Mode Switcher]
        HermesAgent[Hermes-Agent<br/>雙向自動回覆腳本]
    end

    subgraph "通報管道 / Notification Channels"
        LineBot[機關 LINE 帳號]
        EmailChannel[電子郵件]
    end

    subgraph "監控層 / Monitoring Layer"
        AuditLog[PII 遮蔽稽核日誌]
        QualityDashboard[品質報表儀表板]
    end

    RawInput --> MarkItDownEngine --> ObsidianVault
    ObsidianVault -->|向量化索引| QdrantDB
    QdrantDB --> HybridSearchEngine
    AnythingLLMFrontend --> WorkspaceRouter --> HybridSearchEngine
    HybridSearchEngine --> LiteLLMProxy
    LiteLLMProxy --> PIIMasking
    PIIMasking --> ModeSwitcher
    ModeSwitcher --> OpenAIAPI
    ModeSwitcher --> GeminiAPI
    ModeSwitcher --> OllamaLocal
    OpenAIAPI --> AnythingLLMFrontend
    GeminiAPI --> AnythingLLMFrontend
    OllamaLocal --> AnythingLLMFrontend
    AnythingLLMFrontend -->|附跳轉 Link| ObsidianVault

    HybridSearchEngine --> DraftingAssistant
    DraftingAssistant <--> ModeSwitcher
    DraftingAssistant --> HumanReview
    HumanReview -->|定稿歸檔| MarkItDownEngine

    HermesAgent <--> LineBot
    HermesAgent <--> EmailChannel
    HermesAgent -->|自動歸檔| MarkItDownEngine
    HermesAgent <--> LiteLLMProxy

    PIIMasking --> AuditLog
    ModeSwitcher --> QualityDashboard
    HermesAgent --> QualityDashboard
    DraftingAssistant --> QualityDashboard
```

## 工作流程圖 / Workflow Diagrams

### 1. 同仁查詢整體流程（Qdrant 混合搜尋）
```mermaid
sequenceDiagram
    participant U as 同仁
    participant ALM as AnythingLLM
    participant QD as Qdrant
    participant LLP as LiteLLM Proxy
    participant PII as PII遮蔽引擎
    participant LLM as OpenAI/Gemini
    participant OBS as Obsidian Vault

    U->>ALM: 口語化提問
    ALM->>QD: 科室 Collection 混合搜尋（向量+關鍵字）
    QD-->>ALM: Top-K 候選節點 + 分數
    ALM->>LLP: 送出提示詞 + 檢索片段
    LLP->>PII: 執行去識別化
    PII-->>LLP: 回傳遮蔽後文本 + 信心分數

    alt 遮蔽準確率 >= 9.0
        LLP->>LLM: 送出遮蔽後內容（HTTPS，依模式選 OpenAI 或 Gemini）
        LLM-->>LLP: 生成答覆
        LLP-->>ALM: 回傳答覆 + 原文跳轉 Link
        ALM-->>U: 顯示答覆（含 Link）
        U->>OBS: 一鍵跳轉查看雙向連結脈絡
    else 遮蔽準確率 < 9.0
        LLP-->>ALM: 標記待人工複核
        ALM-->>U: 提示需人工協助確認
    end
```

### 2. 知識圖譜建構流程（含 MarkItDown）
```mermaid
flowchart TD
    Start([開始]) --> Collect[蒐集原始文件<br/>公文/EOC日誌/報表/PDF]
    Collect --> MarkItDownStep[MarkItDown 統一轉換為 Markdown]
    MarkItDownStep --> Tag[標註 Frontmatter<br/>科室/類別/連結對象]
    Tag --> Link[Obsidian 雙向連結自動錨定]
    Link --> Index[向量化並寫入 Qdrant Collection]
    Index --> Validate{圖譜連結完整度<br/>是否達標}
    Validate -->|是| Store[存入 Obsidian Vault]
    Validate -->|否| ManualLink[人工補充連結]
    ManualLink --> Store
    Store --> End([結束])
```

### 3. 公文撰寫助手流程
```mermaid
flowchart TD
    Start([開始]) --> Input[承辦人輸入公文類型/主旨關鍵字/要點]
    Input --> HybridSearch[Qdrant 混合搜尋歷史相似公文與範本]
    HybridSearch --> RankPrecedent[排序並選取 Top-K 前例]
    RankPrecedent --> GenerateDraft[LLM 生成公文初稿<br/>附引用前例來源]
    GenerateDraft --> ReviewStep[承辦人編輯/核稿]
    ReviewStep --> Decision{是否採用}
    Decision -->|採用並定稿| Finalize[定稿]
    Decision -->|不採用| Reject[標記 REJECTED<br/>記錄供後續優化 Prompt]
    Finalize --> ArchiveBack[轉 Markdown 歸檔回知識圖譜]
    ArchiveBack --> ReIndex[Qdrant 重新索引]
    ReIndex --> End([結束])
    Reject --> End
```

### 4. Hermes-Agent 自動歸檔與回覆流程
```mermaid
flowchart TD
    Start([開始]) --> Monitor[監聽 LINE / Email]
    Monitor --> Detect{偵測到新通報}
    Detect -->|是| Extract[擷取關鍵要素]
    Extract --> ArchiveMD[MarkItDown/轉化為 Markdown 並歸檔至知識庫]
    ArchiveMD --> Compare[比對科室專屬歷史庫]
    Compare --> GenerateReply[生成精準擬答]
    GenerateReply --> CheckConfidence{信心分數 >= 8.0}
    CheckConfidence -->|是| AutoSend[自動發送回原通報管道]
    CheckConfidence -->|否| QueueReview[轉人工複核佇列]
    QueueReview --> HumanApprove[承辦同仁確認後手動發送]
    AutoSend --> End([結束])
    HumanApprove --> End
```

### 5. 平戰模式切換流程
```mermaid
flowchart TD
    Start([開始]) --> Monitor2[監控查詢頻率 / EOC 開設訊號]
    Monitor2 --> CheckTrigger{偵測到 EOC 開設<br/>或高頻查詢超標}
    CheckTrigger -->|是| SwitchMode[切換至 EOC 高頻模式]
    SwitchMode --> ChooseFallback{雲端額度是否足夠}
    ChooseFallback -->|是| PayAsYouGo[切換 Pay-as-you-go 計費<br/>OpenAI/Gemini 依成本擇優]
    ChooseFallback -->|否/斷網| LocalModel[切換 Ollama 本地模型<br/>Llama 3 / Gemma]
    PayAsYouGo --> End2([持續服務])
    LocalModel --> End2
    CheckTrigger -->|否| StayPeacetime[維持平時免費/低成本額度模式]
    StayPeacetime --> End2
```

## 組件規格 / Component Specifications

### 1. MarkItDownPreprocessor 組件

**功能**：統一文件轉換前處理
- 呼叫 [microsoft/markitdown](https://github.com/microsoft/markitdown) 將 Word/Excel/PowerPoint/PDF/圖片 OCR 轉為 Markdown
- 取代原自訂 Python 清洗腳本，降低維護成本
- 轉換失敗自動記錄 `MARKITDOWN_CONVERSION_FAILURE` 並保留原檔供人工處理

### 2. ObsidianKnowledgeBase 組件

**職責**：地端去中心化知識圖譜維護
- 管理 Markdown vault 之節點（Node）與邊（Edge）結構
- 雙向連結（Bi-directional Linking）自動錨定與維護
- 不佔用額外運算資源，斷網環境下仍可完整檢視

### 3. QdrantHybridSearchEngine 組件

**職責**：向量＋關鍵字混合搜尋
- 地端 Docker 部署，依科室/分隊建立獨立 Collection，與 Obsidian 資料夾一一對應
- Dense Vector（語意）＋ Sparse/BM25（關鍵字精確比對）加權合併排序
- Obsidian Vault 內容變動時觸發增量重新索引

### 4. AnythingLLMRetrieval 組件

**職責**：前端交互與科室隔離管理
- 依科室/分隊建立完全獨立之 Workspace，向量後端串接 Qdrant
- 答覆強制附上原始 Markdown 文件之跳轉 Link

### 5. LiteLLMProxy 組件

**職責**：安全代理中轉與 PII 去識別化
- 地端執行正規表示式＋在地詞庫過濾規則
- 毫秒級完成人名、詳細地址等機敏資訊遮蔽
- 遮蔽動作留存稽核紀錄，未達信心分數閾值則阻斷送出（無論後續呼叫 OpenAI 或 Gemini）

### 6. DocumentDraftingAssistant 組件

**職責**：公文撰寫輔助
- 依公文類型與主旨關鍵字，透過 QdrantHybridSearchEngine 檢索歷史相似公文與範本
- 呼叫 LLM（OpenAI 優先，可切換 Gemini）生成初稿，附引用前例來源
- 強制人工核稿關卡，定稿後回寫知識圖譜並觸發 Qdrant 重新索引

### 7. ModeSwitcher 組件

**職責**：平戰模式彈性切換
- 偵測 EOC 開設訊號或查詢頻率超標
- 一鍵切換 OpenAI/Gemini Pay-as-you-go 計費模式
- 斷網或成本控管情境降級至 Ollama 本地模型（Llama 3、Gemma）

### 8. HermesAgentAutomation 組件

**職責**：雙向自動化閉環
- 監聽並自動巡檢機關 LINE 帳號與電子郵件
- 擷取關鍵要素轉 Markdown 自動歸檔至知識庫
- 比對科室歷史庫生成精準擬答，信心分數達標即自動回覆，未達標轉人工複核

## 程式庫結構 / Repository Layout

```
project-root/
├── pyproject.toml
├── uv.lock
├── main.py                          # 主程式入口
├── docker-compose.yml               # Qdrant 地端服務定義
├── README.md
├── LICENSE
│
├── docs/
│   ├── system-design.md             # 本文檔
│   ├── pii-masking-rules.md         # PII 去識別化規則規格
│   └── deployment-guide.md          # 部署與模式切換指南
│
├── obsidian_vault/                  # Obsidian 知識庫（地端 Markdown）
│   ├── 資通作業科/
│   ├── 科技救災分隊/
│   ├── eoc_logs/                    # EOC 應變日誌節點
│   ├── regulations/                 # 法規依據節點
│   └── drafting_templates/          # 公文制式範本
│
├── qdrant_config/
│   ├── collections_schema.json      # 各科室 Collection 定義
│   └── hybrid_search_config.yaml
│
├── anythingllm_config/
│   ├── workspaces/                  # 各科室/分隊工作區設定（向量後端指向 Qdrant）
│   └── embedding_config.json
│
├── litellm_config/
│   ├── proxy_config.yaml            # LiteLLM 代理設定
│   └── pii_rules/                   # 正規表示式與在地詞庫
│       ├── phone_patterns.py
│       ├── address_patterns.py
│       └── local_terms.json
│
├── hermes_agent/
│   ├── __init__.py
│   ├── line_listener.py             # LINE 監聽模組
│   ├── email_listener.py            # Email 監聽模組
│   ├── auto_reply.py                # 自動擬答生成
│   └── archive_writer.py            # 自動歸檔至 Markdown
│
├── scripts/
│   ├── ingest_documents.py          # 呼叫 MarkItDown 批次匯入腳本
│   ├── build_knowledge_graph.py     # 知識圖譜建構腳本
│   └── reindex_qdrant.py            # Qdrant 向量重新索引腳本
│
└── src/
    ├── __init__.py
    │
    ├── constants/
    │   ├── __init__.py
    │   ├── workspaces.py            # 科室/分隊常數
    │   ├── quality.py               # 品質標準常數
    │   └── llm.py                   # LLM 服務常數
    │
    ├── models/
    │   ├── __init__.py
    │   ├── knowledge.py             # 知識節點類型定義
    │   ├── search.py                # 混合搜尋類型定義
    │   ├── drafting.py              # 公文撰寫類型定義
    │   ├── pii.py                   # PII 遮蔽類型定義
    │   ├── automation.py            # 自動化記錄類型定義
    │   └── __tests__/
    │       ├── test_knowledge.py
    │       ├── test_search.py
    │       ├── test_drafting.py
    │       ├── test_pii.py
    │       └── test_automation.py
    │
    ├── services/
    │   ├── __init__.py
    │   ├── markitdown_service.py    # MarkItDown 轉換整合
    │   ├── qdrant_service.py        # Qdrant 混合搜尋整合
    │   ├── retrieval_service.py     # AnythingLLM 檢索整合
    │   ├── drafting_service.py      # 公文撰寫生成服務
    │   ├── pii_masking_service.py   # PII 去識別化服務
    │   ├── llm_router_service.py    # 平戰模式 LLM 路由（OpenAI/Gemini/Ollama）
    │   └── __tests__/
    │       ├── test_qdrant_service.py
    │       ├── test_retrieval_service.py
    │       ├── test_drafting_service.py
    │       ├── test_pii_masking_service.py
    │       └── test_llm_router_service.py
    │
    ├── core/
    │   ├── __init__.py
    │   ├── mode_switcher.py         # 平戰模式切換核心邏輯
    │   └── __tests__/
    │       └── test_mode_switcher.py
    │
    └── config/
        ├── __init__.py
        ├── settings.py               # 系統設定
        ├── llm_config.py             # LLM Provider 配置
        └── logging_config.py         # 日誌配置
```

## 開發規範 / Development Standards

### 1. 模組設計原則

#### 單一職責原則
每個模組專注於特定任務領域，避免功能重疊：
- 知識圖譜模組：專注於資料清洗（MarkItDown）與雙向連結建構
- 檢索問答模組：專注於 Qdrant 混合搜尋與工作區隔離
- 公文撰寫模組：專注於前例檢索與初稿生成，不涉及最終發文權限（人工核稿為關卡）
- 自動化模組：專注於通報監聽、自動歸檔與擬答回覆

#### 模組通信規範
- 使用明確定義的資料結構（見「資料模型」章節）進行模組間通信
- 所有模組輸入輸出皆須有型別標註
- 敏感資訊一律不落地明文儲存，僅保留 hash 供稽核比對

### 2. Qdrant 混合搜尋設計規範

- **Collection 命名規則**：`{workspace}_{document_source}`，確保科室隔離與來源可追溯
- **向量/關鍵字權重**：預設 vector_weight=0.6、keyword_weight=0.4，可依科室查詢型態微調
- **增量索引**：Obsidian 文件新增/修改須觸發增量向量化，避免全量重建造成服務中斷
- **地端部署**：Docker Compose 統一管理，不對外開放連接埠，僅供內網存取

### 3. PII 去識別化規則設計規範

- **正規表示式規則**：電話號碼、身分證字號、車牌等格式化資訊採正規表示式偵測
- **在地詞庫維護**：地名、機關名稱、常見人名採可維護之詞庫檔案（`local_terms.json`），由資通作業科定期更新
- **雙層防護**：正規表示式與詞庫比對皆未命中之可疑內容，預設保守遮蔽（寧可誤判也不可漏判）
- **Provider 無差別套用**：無論後續呼叫 OpenAI 或 Gemini，皆須經同一套去識別化流程，不得因切換 Provider 而繞過
- **稽核留存**：每次遮蔽動作記錄時間戳、規則命中項目、信心分數，供資安複查，且不得記錄原始明文

### 4. 公文撰寫功能規範

- **強制人工核稿**：LLM 生成之初稿一律不可直接發文，須經承辦同仁編輯確認
- **來源可追溯**：初稿必須標註引用之前例節點 ID，供核稿時交叉比對
- **定稿回饋循環**：定稿內容歸檔後應標註為新前例，持續豐富範本庫

### 5. 錯誤處理與重試機制詳細規格

**錯誤分類與處理策略：**
- **API 連線錯誤**（OpenAI/Gemini 逾時、網路中斷）：指數退避重試，最多 5 次，超過則自動降級至 Ollama 本地模型
- **PII 遮蔽信心不足**（分數 < 9.0）：不重試，直接阻斷送出並轉人工複核
- **Qdrant 索引失敗**：記錄錯誤並重試 3 次，失敗則保留原始 Markdown 供下次批次重建索引
- **MarkItDown 轉換失敗**：保留原始檔案並標記人工處理，不阻斷其餘批次
- **自動回覆信心不足**（分數 < 8.0）：不自動發送，轉人工複核佇列
- **LINE/Email 發送失敗**：指數退避重試，最多 3 次，失敗後標記待人工處理
- **系統性錯誤**（模型異常）：記錄錯誤並通知資通作業科手動處理

**斷點續傳機制：**
- 批次文件匯入每 50 筆自動儲存進度
- 支援從任意中斷點恢復處理
- 失敗記錄單獨隔離，不影響後續處理

**重試邏輯配置：**
```python
RetryPolicy = {
    "max_retries": {
        "api_connection": 5,
        "qdrant_index_failure": 3,
        "markitdown_conversion_failure": 2,
        "channel_send_failure": 3,
    },
    "backoff_strategy": {
        "api_connection": "exponential",  # 1s, 2s, 4s, 8s, 16s
        "qdrant_index_failure": "exponential",
        "channel_send_failure": "exponential",
    },
    "no_retry_on": [
        "pii_masking_low_confidence",   # 直接轉人工複核
        "reply_low_confidence",         # 直接轉人工複核
    ]
}
```

### 6. LLM 使用規範

#### Prompt 設計原則
- 使用結構化 Prompt 模板，明確任務描述與預期輸出格式
- 強制要求答覆附上原始 Markdown 文件路徑（供產生跳轉 Link）
- 公文撰寫 Prompt 須包含正確公文格式（受文者、主旨、依據、辦法段落結構）
- 針對消防局公文/災害應變場景優化用語與術語

#### LLM 服務管理
- 實作重試機制與錯誤處理，監控 API 使用量與成本（OpenAI 與 Gemini 分別追蹤）
- 平戰模式各自對應獨立 Provider 配置（見「LLM Provider 配置策略」）
- 所有送往雲端之內容須先經 PII 遮蔽層處理，不得繞過

### 7. 資安與合規規範

- **權責隔離驗證**：每次部署須執行跨科室 Obsidian 資料夾與 Qdrant Collection 雙重隔離測試，確保零資料洩漏
- **去識別化稽核留存**：PII 遮蔽紀錄至少保留一年，供資安查核
- **最小權限原則**：Hermes-Agent 僅可存取所屬機關公務 LINE/Email 帳號，不得存取個人帳號
- **本地優先**：所有原始文件、知識圖譜與向量索引僅存於機關地端電腦，僅遮蔽後之語意片段透過 HTTPS 送往雲端 LLM

### 8. 測試覆蓋率要求

- 核心模組（PII 遮蔽、Qdrant 混合搜尋、公文撰寫生成、自動回覆決策邏輯）測試覆蓋率 >= 90%
- 工具函數（MarkItDown 轉換封裝、Markdown 處理）測試覆蓋率 >= 95%
- 整合測試涵蓋主要工作流程：查詢流程、圖譜建構流程、公文撰寫流程、自動歸檔回覆流程、平戰模式切換流程
