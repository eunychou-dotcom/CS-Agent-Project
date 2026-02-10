# PowerBank AI Agent Project

## 專案概述
這是 PowerBank 品牌的客服 AI Agent，用於處理客戶的購物與售後問題。

## 專案結構
```
fo-and-fei/
├── CLAUDE.md              # 專案設定
├── agent_setting.json      # Agent 核心設定檔（狀態機、工具、全域 prompt）
├── api_setting.json        # LLM 模型與 API 管理設定
├── channel_setting.json    # 客服渠道串接管理設定
├── skills/                      # Claude Skills 定義
│   ├── global.md               # 全域規則
│   └── states/                 # 狀態分流 Skills
├── conversation_reference/      # 對話範例
├── knowledge_db/                # 知識庫
│   ├── products.json           # 產品資料
│   └── faq.json               # FAQ 資料
└── README.md
```

## Agent 設定
- **品牌名稱**: PowerBank
- **服務範圍**: 行動電源產品客服
- **支援語言**: 繁體中文

## Skills 使用說明
所有 Skills 位於 `/skills` 目錄，Agent 會根據對話情境自動載入對應的 State Skill。

## 設定檔說明

### agent_setting.json
Agent 核心設定，包含全域 prompt、狀態機定義、工具設定。透過 `api_setting_ref` 與 `channel_setting_ref` 引用外部設定檔。

### api_setting.json
LLM 模型與 API 管理設定，管理員可在此調整：
- `active_llm`：目前使用的模型與參數（provider、model、temperature 等）
- `available_models`：可選模型清單，方便快速切換
- `model_parameters`：各參數的說明與建議值
- `embedding_setting`：向量嵌入模型設定
- `vector_db_setting`：向量資料庫連線設定
- `api_keys`：各平台 API Key 統一管理

### channel_setting.json
客服渠道串接管理，包含：
- `admin_channel`：管理員專用渠道，可透過聊天室下指令控制 Agent（如切換模型、啟停渠道）
- `customer_channels`：客戶端渠道設定（LINE、WhatsApp、WeChat、官網即時客服）
- `global_channel_config`：全域渠道設定（服務時間、非上班時間自動回覆、轉接真人客服）

## 管理員渠道指令
管理員可透過 admin_channel 聊天室發送以下指令控制 Agent：
| 指令 | 說明 |
|------|------|
| `/status` | 查看 Agent 狀態與各渠道連線狀況 |
| `/switch_model <model>` | 切換 LLM 模型 |
| `/set_param <param> <value>` | 調整模型參數 |
| `/enable_channel <channel>` | 啟用客服渠道 |
| `/disable_channel <channel>` | 停用客服渠道 |
| `/channel_stats` | 查看各渠道對話統計 |
| `/broadcast <message>` | 向所有活躍渠道推播公告 |

## 開發指南
1. 修改 `agent_setting.json` 調整 Agent 核心行為（狀態機、工具）
2. 修改 `api_setting.json` 調整使用的 LLM 模型與參數
3. 修改 `channel_setting.json` 管理客服渠道串接
4. 編輯 `skills/` 目錄下的文件調整各狀態行為
5. 在 `conversation_reference/` 添加對話範例強化特定情境
6. 更新 `knowledge_db/` 中的產品與 FAQ 資料
