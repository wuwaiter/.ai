# Skills 索引

`D:\WadeDev\.ai\.skills` 是共用 skill 庫。各專案用 junction 接到自己的 `.agents/skills`。

專案自己的自動套用規則在該專案根目錄的 `AGENTS.md`。下面只列這個目錄裡有 `SKILL.md` 的項目。

## 共用

| Skill | 觸發時機 |
|---|---|
| `cicd` | 使用者說 CI、CD、deploy、workflow、husky。本機 commit 跑測試，push 跑 gitignore 與安全掃描；PR 與非 main 只跑 CI；main 才建置並部署。 |
| `git-commit` | 使用者說 commit、提交、存版本。建本地分支、跑 test:ci、寫結構化訊息，不 push。只說檢查時只跑驗證、不 commit。 |
| `version` | 每次功能變更後更新版本紀錄。 |
| `sa-loop` | 使用者要求跑 SA loop、多角色審查或指定 loop 圈數。啟動前用預設順序確認角色；沒有圈數或順序不啟動。 |
| `senior-sa` | sa-loop 的角色，或單獨要求資深 SA 審查。業務邏輯、資料、介面、邊界。 |
| `ui-engineer` | sa-loop 的角色，或單獨要求 UI 工程師審查。畫面、元件、狀態、互動順序。 |
| `content-manager` | sa-loop 的角色，或單獨要求內容管理員審查。欄位說明、錯誤訊息、文案、資料範圍。 |
| `general-user` | sa-loop 的角色，或單獨要求以一般用戶走一次。第一次使用、步驟數、能否自救。 |
| `i-have-adhd` | 每次回覆都套用：第一行給可做的動作、步驟編號、清單上限 5。 |
| `eli5` | 使用者明確要求 ELI5、零基礎、最簡單解釋時。一般回答不要啟用。 |
| `mono-color-skill` | 使用者要單色或雙色印刷、編輯海報、risograph、zine poster。 |
| `example-skill` | 建立新 skill 時的格式範本。內文仍是 TXF Pipeline 的目錄樹。 |

## TXF Pipeline（`txf/`）

| Skill | 觸發時機 |
|---|---|
| `txf-pipeline` | 修改目錄結構、新增服務、調整設定管理、UI 元件對照 |
| `CodingStyle` | 新增或修改任何 `src/` Python 檔案、Code Review、重構 |
| `Shioaji` | 修改永豐金 API 串接、訂閱邏輯、流量處理 |
| `Redis` | 新增 Redis 操作、擴充 Stream Key、調整指令通道 |
| `InfluxDB-Schema` | 修改 InfluxDB 查詢、新增 Measurement 或 Field |
| `frontend-ui-style` | 新增或修改 `frontend/` 的 HTML、CSS、動畫 |
| `docker` | 操作 docker-compose（啟動／重建／log／除錯）、修改 Dockerfile 或 docker-compose.yml |

## 已拿掉

`PreCommitCheck` 不再單獨存在。檢查已收進 `git-commit`。
舊名 `CICD_Define` 改為資料夾 `cicd`。
2026-11-01：資料夾全部改小寫，並與 `name:` 一致：`CICD`→`cicd`、`GitCommit`→`git-commit`、`Version`→`version`、`TXF`→`txf`、`TXF/Docker`→`txf/docker`、`TXF/UIStyleDefine`→`txf/frontend-ui-style`。
