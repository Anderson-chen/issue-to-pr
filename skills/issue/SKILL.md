---
name: issue
description: 開 issue、改現有的 issue 時使用（由主 session 執行，是工作流程的第一步）。先進 plan mode 問清楚，使用者核准 issue 草稿後才執行 `gh issue create`。內容是 issue 的標題、欄位、驗收條件、label 怎麼寫，issue 和 PR 各寫什麼，以及太大的 issue 怎麼拆成 sub-issue。
disable-model-invocation: true
---

# issue

修改者、審核者、投票者都讀不到這段對話，只讀得到 issue；對話裡沒問清楚的，修改者只能猜，而 subagent 問不了使用者。所以要問使用者的事，都在這一步問完。

## 步驟

1. 用 `EnterPlanMode` 進 plan mode，讀相關的程式碼和文件。
2. 用 `AskUserQuestion` 問使用者，問到這兩件事都做到才停。讀程式碼、文件查得到的不問。
   - 模板的每個欄位都寫得出來，不用猜。
   - 每條驗收條件都能判斷過或沒過，反例也問到。
3. 照下面的寫法寫好 issue 草稿。使用者在對話裡另外交代的事，也寫進 issue。
4. 判斷大小：數草稿的驗收條件條數、改到哪塊的 label 個數，跟專案 `.claude/project.md` 的「拆 issue 的門檻」比，任一個超過就照「拆成 sub-issue」拆。project.md 沒有這一段就不判斷；改現有的 issue 也不判斷，已經開好的不回頭拆。
5. 把草稿（要拆的話是拆法清單）當成 plan 交給 `ExitPlanMode`。使用者核准後才執行 `gh issue create`（改現有的 issue 用 `gh issue edit`）。

## 寫法

- 讀完 issue 標題和前兩個欄位（Task 是「目標」「現況」，Bug 是「症狀」「預期」），就要知道哪裡有問題、做完會怎樣。用字照 `writing` skill。
- issue 標題：寫做完之後變成怎樣，跟 PR 標題同一種寫法（見 [commit skill](../commit/SKILL.md)）但不加 `類型(範圍):`（類型等開 PR 時再決定），PR 標題才能直接從它改寫。
  - 問題寫看得到的症狀，例如 `app 換 IP 後 nginx 還連舊的，API 回 502`。
  - epic 寫 `epic(範圍): 名稱`，例如 `epic(run): 上線後觀測`；範圍有對應的 label 就用同一個字。
  - 網頁上開 issue 選 `.github/ISSUE_TEMPLATE/` 的模板（有寫入權限的人選單裡還有空白 issue，不要選）。
- issue 和 PR 各寫各的，不重複：

  | | issue | PR |
  |---|---|---|
  | 什麼時候寫 | 動手前 | 改完 |
  | 寫什麼 | 為什麼要做、打算怎麼做、做完怎麼算過關（驗收條件） | 實際改了什麼、執行過的證據 |
  | 不寫 | 做完的結果（測試輸出、截圖） | 問題的背景、目標：用 `Closes #N` 連到 issue |

  做到一半發現做法跟 issue 寫的不同，PR 寫實際的做法和為什麼改，issue 的「做法」不回頭改。
- issue 內文：照對應模板的欄位，用 `### 欄位名稱` 分段（名稱跟模板的 `label` 一樣，例如 `目標`、`驗收條件`），每個欄位用條列（表格、有順序的步驟照原樣），沒內容的欄位寫 `_No response_`。
  網頁表單產生的就是這個格式而且改不了；`gh issue create` 開的不經過模板，要自己照這個格式寫，
  模板的 `labels`、`projects` 也用 `--label`、`--project` 帶上，兩邊才一致（`--project` 要用 `.claude/project.md` 寫的看板名稱，不是模板寫的 `<owner>/<編號>`）。
  - 模板裡 `required: true` 的欄位，CLI 開的也不能寫 `_No response_`。
  - 「驗收條件」（做完的證據）一條一個 `- [ ]`，每條都能判斷過或沒過，反例也各寫一條；做完一條勾一條，看 issue 就知道還剩幾條。
  - 卡在別張 issue 時設 blocked by 關係，內文不另外寫依賴；issue 標題下方會顯示 `Blocked by` 和在等哪一張。
    - 網頁：issue 右側的 `Relationships`。
    - CLI（Bash）：`gh api -X POST repos/{owner}/{repo}/issues/<被卡住的編號>/dependencies/blocked_by -F issue_id=$(gh api repos/{owner}/{repo}/issues/<卡住它的編號> -q .id)`（`issue_id` 要的是內部 id，不是編號）。
  - 欄位以外的小段落（參考資料、刻意不做…）用 `####` 放在最接近的欄位底下，不另外開 `###`，欄位才對得上模板。
- label：開的時候就貼好，看板和 issue 列表才篩得出來。有哪些 label、每一種貼幾個、怎麼選，照專案 `.claude/project.md` 的「label」。

## 拆成 sub-issue

一張 issue 太大，修改者一個 session 做不完，審核也要好幾輪。拆成幾張，每張小到一個 session 做得完，各自走 `open-pr`、各自開 PR。

### 怎麼拆

- 縱向切：每張都是貫穿各層的一小段（資料庫、API、畫面、測試），做完就能單獨驗證。不切成「後端一張、前端一張」。
- 重構先做：要先整理的程式碼拆成第一張，其他張 blocked by 它。
- 大範圍的機械改動（例如改欄位名稱，一改就有很多地方壞掉）用 expand–contract：先加新的寫法，分批改用到的地方，最後刪掉舊的，每一步各一張。
- 每張 sub-issue 各自有驗收條件，照「寫法」寫；原本的驗收條件分到各張，不重複也不漏掉。

### plan 裡寫什麼

拆完先不開 issue，把拆法清單寫進 plan 交給 `ExitPlanMode`，使用者核准後才開。清單：

- 父 issue：標題，以及整體的目標和拆法。
- 每張 sub-issue 一列：標題、blocked by 哪幾張、做完能驗證什麼、分到的驗收條件條數。
- 每張 sub-issue 的完整草稿放在清單後面。

### 怎麼開

1. 先開父 issue，內文寫整體的目標和拆法，驗收條件寫「各張 sub-issue 都關閉」。
2. 依序開每張 sub-issue，用 GitHub 的 sub-issue 關係掛在父 issue 底下：
   - 網頁：父 issue 的 `Create sub-issue` 或 `Add existing issue`。
   - CLI（Bash）：`gh api -X POST repos/{owner}/{repo}/issues/<父 issue 編號>/sub_issues -F sub_issue_id=$(gh api repos/{owner}/{repo}/issues/<sub-issue 編號> -q .id)`（跟 blocked by 一樣要內部 id）。
3. 有先後關係的照「寫法」設 blocked by。
4. label 照「寫法」，每張各自判斷改到哪塊；放在哪、優先度跟父 issue 一樣。

## 下一步

issue 開好之後，執行 `branch` skill 開分支，分支名稱用這張 issue 的編號。修改者回報 issue 要猜才能改時，回到這個 skill 問使用者、改 issue。
