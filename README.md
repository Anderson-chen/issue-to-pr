# issue-to-pr

一張 issue 從開 issue 到開 PR 的 Claude Code 工作流程，以 plugin 的形式發佈。改動由修改者、審核者、文案審查員、三個不同模型的投票者分工，兩票通過才開 PR。寫作和註解的規則也放在這裡。

## 安裝

在專案的 `.claude/settings.json` 加上這兩個設定並 commit，換電腦或在雲端 session 開啟這個專案時都會安裝：

```json
{
  "extraKnownMarketplaces": {
    "issue-to-pr": {
      "source": { "source": "github", "repo": "Anderson-chen/issue-to-pr" },
      "autoUpdate": true
    }
  },
  "enabledPlugins": {
    "issue-to-pr@issue-to-pr": true
  }
}
```

只想裝在自己的電腦上，不 commit 設定的話，在 Claude Code 裡執行：

```
/plugin marketplace add Anderson-chen/issue-to-pr
/plugin install issue-to-pr@issue-to-pr
```

plugin 的 agent、skill 是 session 開始時載入的，更新之後要開新的 session。

改了 README 以外的檔案（agent、skill、manifest），合併前要調高 `.claude-plugin/plugin.json` 的 `version`：`claude plugin update` 和自動更新都看版本號判斷要不要更新，版本號沒變的話，已經安裝的電腦拿不到新的內容。版本號照 [Semantic Versioning](https://semver.org/)：只修正寫法用 patch，加了規則或步驟用 minor，改了 `.claude/project.md` 要寫的段落或 agent 的名稱用 major。

要啟動時自動更新，在 `extraKnownMarketplaces` 的這個 marketplace 加上 `"autoUpdate": true`：第三方 marketplace 預設不自動更新。

## 專案要準備的設定

專案專屬的值寫在專案的 `.claude/project.md`，skill 和 agent 執行時讀它。每一段的標題要跟下表一樣，skill 用標題找內容：

| 段落標題 | 寫什麼 | 誰讀 |
|---|---|---|
| 第 3 級的路徑 | 改到哪些路徑要執行 `/security-review` | `review-levels` |
| 照改到的地方驗證 | 改到什麼要執行哪些測試，開 PR 前執行 | `open-pr`、`commit`、`vote` |
| 測試種類 | PR 描述列測試檔時用的分類，或寫在哪份文件 | `open-pr` |
| 看板 | `gh issue create --project` 用的看板名稱 | `issue`、`setup` |
| label | 有哪些 label、每一種貼幾個、怎麼選 | `issue` |
| 拆 issue 的門檻 | 驗收條件超過幾條、改到哪塊的 label 超過幾個，就拆成 sub-issue | `issue` |
| 文件和圖片的位置 | ADR 放哪裡，文件要引用的圖放哪裡 | `comments`、`open-pr` |

專案自己的規則（例如要先問使用者才能執行的指令）照樣放在 `.claude/rules/`，每個 session 自動載入。

寫好 `.claude/project.md` 之後，在專案裡執行 `/issue-to-pr:setup`，把 issue 模板、PR 模板寫進專案的 `.github/`：GitHub 網頁開 issue、開 PR 時只讀專案自己的 `.github/`，讀不到 plugin 裡的檔案。模板原始的那份在 `skills/setup/templates/`，改模板時改這裡，再到各專案執行一次 `/issue-to-pr:setup` 同步。

## 工作流程

使用者打 `/issue`（從開 issue 開始）或 `/open-pr`（issue 和分支已經有了）時，照下表的順序做，每一步執行那一列的 skill。主 session 指使用者正在對話的那個 session。

```mermaid
flowchart TD
    start(["使用者打 /issue"]) --> issue["1. 開 issue、改 issue<br/>issue"]
    issue --> branch["2. 開分支、檢查名稱<br/>branch"]
    branch --> author
    openpr(["使用者打 /open-pr"]) --> author

    subgraph loop["3. open-pr"]
        author["3-1 修改者 pr-author<br/>修改、commit"]
        reviewer{"3-2 審核者 pr-reviewer<br/>有要退回的問題？"}
        copy{"3-3 文案審查員 copy-reviewer<br/>審核者或文案審查員<br/>有列不影響行為的問題、句子？"}
        fixcopy["3-1 修改者只改這些"]
        vote{"3-4 三個投票者<br/>兩票通過？"}

        author --> reviewer
        reviewer -. 有 .-> author
        reviewer -- 沒有 --> copy
        copy -- 有 --> fixcopy
        fixcopy -- 不再審核 --> vote
        copy -- 沒有 --> vote
        vote -. 沒過 .-> author
    end

    vote -- 通過 --> pr(["執行測試、開或改 PR"])
```

虛線是往回走的循環。下表列出每一步執行的 skill：

| 步驟 | 誰執行 | 做什麼 | 執行的 skill |
|---|---|---|---|
| 1 | 主 session | 開 issue、改 issue：先進 plan mode 問清楚，分支名稱要用到 issue 編號 | `issue` |
| 2 | 主 session | 開分支；分支已經建好（例如桌面 app 開 session 時建的）也要看名稱合不合規則 | `branch` |
| 3 | 主 session | 依序呼叫下面的 3-1 到 3-4，兩票通過後執行測試、開或改 PR | `open-pr` |
| 3-1 | 修改者（`pr-author`） | 修改、commit | `commit`、`review-levels`、`writing`、`comments`（預先載入） |
| 3-2 | 審核者（`pr-reviewer`） | 審核：問題分成「要退回的問題」「不影響行為的問題」兩張表；前一張有列就回到 3-1 | `review-levels`、`writing`、`comments`（預先載入） |
| 3-3 | 文案審查員（`copy-reviewer`） | 「要退回的問題」沒列之後審一次改到的中文；審核者的「不影響行為的問題」或文案審查員的句子有列，修改者改完直接到 3-4，不再審核 | `writing`（預先載入） |
| 3-4 | 三個投票者（`pr-voter-fable`、`pr-voter-opus`、`pr-voter-sonnet`） | 投票：各投一票；兩票通過才執行測試、開 PR，沒過就回到 3-1 | `vote`（預先載入） |

括號裡是 `agents/` 的 subagent 名稱，呼叫時要加上 plugin 的前綴，例如 `issue-to-pr:pr-author`。「預先載入」指定義檔的 `skills:`。

`issue`、`branch`、`open-pr`、`setup` 設了 `disable-model-invocation: true`，只有使用者打指令才會執行。設了這個的 skill，定義檔的 `skills:` 也預先載入不了，所以 agent 要用的內容放在沒設的 skill：`commit`、`review-levels`、`vote`、`writing`、`comments`。

## 規則為什麼是 skill

`writing`、`comments` 是每次寫文字、寫註解都要照的規則，在專案裡原本放 `.claude/rules/`，每個 session 自動載入。plugin 根目錄的 `rules/`、`CLAUDE.md` 不會自動載入（Claude Code 2.1.323 實測），所以改成 skill：

- agent 用定義檔的 `skills:` 預先載入。
- 主 session 由專案的 `CLAUDE.md` 指過來，寫文字、寫註解之前執行這兩個 skill。

## 新增一步

skill 放進 `skills/<名稱>/SKILL.md`，最後一段寫下一步執行哪個 skill，並在「工作流程」的流程圖和表加上這一步。agent 要預先載入的 skill 不設 `disable-model-invocation`。專案專屬的值不寫進 skill，寫進專案的 `.claude/project.md`，並在「專案要準備的設定」加一行。
