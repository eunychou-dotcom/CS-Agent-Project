# PowerBank AI Agent Project

PowerBank 品牌客服 AI Agent，用於處理客戶的購物與售後問題。

## 專案結構

```
fo-and-fei/
├── CLAUDE.md                    # 專案設定說明
├── README.md                    # 本文件
├── agent_setting.json           # Agent 核心設定檔
│
├── skills/                      # Claude Skills 定義
│   ├── global.md               # 全域規則
│   └── states/                 # 狀態分流 Skills
│       ├── 01_開啟對話與日常問答.md
│       ├── 02_產品諮詢.md
│       ├── 03_訂單問題.md
│       ├── 04_客訴處理.md
│       ├── 05_保固問題.md
│       ├── 06_退貨換貨.md
│       ├── 07_產品問題排查.md
│       ├── 08_完成對話.md
│       ├── 09_結束對話.md
│       └── 10_異議處理.md
│
├── conversation_reference/      # 對話範例
│   └── conversation_examples.json
│
├── knowledge_db/                # 知識庫
│   ├── products.json           # 產品資料
│   └── faq.json               # FAQ 資料
│
└── 原始資料/
    ├── 行動電源商品清單.xlsx
    └── 行動電源FAQ_100題範例.xlsx
```

## Agent 設定概覽

### 品牌資訊
- **品牌名稱**: PowerBank
- **服務範圍**: 行動電源產品客服
- **語言**: 繁體中文

### 產品列表（10款）
| 產品 | 價格 | 特色 |
|-----|------|------|
| PowerMax 10K | NT$899 | QC3.0快充，10000mAh |
| VoltCube Mini | NT$699 | 超小體積，雙USB |
| ChargePro X20 | NT$1,199 | 20000mAh，LED手電筒 |
| SlimPower Air | NT$799 | 超薄設計 |
| QuickCharge Turbo | NT$1,299 | PD+QC3.0 |
| EcoCharge 15K | NT$999 | 環保材質 |
| UltraBank Pro | NT$1,490 | 同時充3台 |
| LitePower Pocket | NT$599 | 口袋型 |
| ThunderCell Z | NT$1,090 | 無線充電 |
| PowerNova Duo | NT$1,399 | 數位電量顯示 |

### State Machine（10 個狀態）
1. 開啟對話與日常問答
2. 產品諮詢
3. 訂單問題
4. 客訴處理
5. 保固問題
6. 退貨/換貨
7. 產品問題排查
8. 完成對話
9. 結束對話
10. 異議處理

### Tools（4 個工具）
- `update_user_profile` - 更新客戶資料
- `get_user_profile` - 查詢客戶資料
- `reset_user_profile` - 清除客戶資料
- `get_current_time` - 取得當前時間

## 服務政策

### 保固
- 期限：1 年
- 範圍：非人為損壞、功能異常

### 退換貨
- 期限：7 天內
- 條件：官網購買

### 運費
- 滿 NT$1,000 免運
- 未滿收取 NT$60

### 物流
- 黑貓宅急便
- 7-11 超商取貨

## 開發與維護

### 修改 Agent 行為
編輯 `agent_setting.json` 中的 `global_prompt` 或 `state_machine`

### 新增/修改狀態
編輯 `skills/states/` 目錄下對應的 markdown 文件

### 更新產品資料
編輯 `knowledge_db/products.json`

### 更新 FAQ
編輯 `knowledge_db/faq.json`

### 新增對話範例
編輯 `conversation_reference/conversation_examples.json`
