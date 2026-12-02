---
name: review-levels
description: 開 PR 前的審查分級表：改到什麼要審多深，修改者、審核者各執行哪些審查指令。由 `pr-author`、`pr-reviewer` 用定義檔的 `skills:` 預先載入；主 session 呼叫 agent 的順序見 `open-pr`。
---

# 審查分級

這份跟 `open-pr` 分開放：`open-pr` 設了 `disable-model-invocation: true`，定義檔的 `skills:` 就預先載入不了。修改者、審核者要用的分級表放在這份，`open-pr` 只寫主 session 的步驟。

審多深看改到什麼，跨好幾級就照最高的那級。第一輪看整個分支，第二輪起只看這一輪的 diff，見「第二輪起」。專案沒有 `.claude/project.md`，或沒寫「第 3 級的路徑」時，停下來回報，不猜哪些路徑算第 3 級。出錯的代價不同：改一行文件跟改部署流程審得一樣深，前者浪費、後者不夠。

| 級 | 改到什麼 | 修改者在第一輪回報前執行 | 審核者執行 |
|---|---|---|---|
| 1 | 只有文件、規則、模板 | 不用 | `/code-review medium <分支>` |
| 2 | 程式碼（含腳本、workflow） | `/simplify <分支>` | `/code-review high <分支>` |
| 3 | 專案 `.claude/project.md`「第 3 級的路徑」列的路徑 | `/simplify <分支>` | `/code-review high <分支>` 和 `/security-review` |

- `/code-review` 找 bug，文件寫錯路徑、說錯行為也算；等級要寫明，不寫會沿用上次輸入的等級。
- `/simplify` 找重複、可以簡化的地方，會直接改檔案，所以由修改者執行，審核者才審得到最後進 PR 的那一版。
  - 先 commit 再執行，改到的檔案另外 commit：`/simplify` 讀的是已經 commit 的 diff。
  - 分支名稱要給：還沒 push 的分支沒有 upstream，不給的話 `/simplify` 只讀最後一個 commit 的 diff。
- `/security-review` 不接受分支參數，審的是工作目錄 checkout 的分支。
- 第 3 級的 `/code-review high` 和 `/security-review` 同時執行：在同一則訊息呼叫兩個指令，兩個指令開的 subagent 都回報之後，再寫回報。兩個都只讀檔案，依序執行的話每一輪要多等 4～9 分鐘。
- 改到中文的分支，文案審查由主 session 在第一輪審核前呼叫 `copy-reviewer` 做一次，見 [open-pr skill](../open-pr/SKILL.md) 的「順序」。
- 第 3 級裡出錯難收拾的（資料遷移、刪資源），由人手動執行 `/code-review ultra`：這是雲端多 agent 審查、另外計費，只能由人啟動。

## 第二輪起

審核者第二輪起的級別照這一輪要審的 diff 決定：`git diff <上一輪審核看的 commit>..<分支>`，上一輪審核看的 commit 寫在上一輪審核者的回報第一行。測試沒過、回到修改者之後的審核也照這一節，diff 一樣從上一輪審核看的 commit 算起。

| 這一輪的 diff 改到什麼 | 審核者執行 |
|---|---|
| 只有第 1 級的檔案（文件、規則、模板），或程式碼檔裡只改到註解 | 不執行 `/code-review`、`/security-review`：核對上一輪的問題，再自己讀這段 diff |
| 程式碼，沒碰第 3 級的路徑 | `/code-review high <分支>`，不執行 `/security-review` |
| 第 3 級的路徑裡的程式碼 | `/code-review high <分支>` 和 `/security-review`，同時執行 |

- 第 3 級的路徑裡只改到文件或註解，算第一種，兩個指令都不執行。
- 把程式碼註解掉、取消註解，算改到程式碼。
- 第一輪照上面的分級表看整個分支，不看最後一個 commit：最後一個 commit 只改文字，前面改到程式碼的話照樣執行。
- 只改文字的那一輪，文件把路徑或行為寫錯，由審核者自己讀這段 diff 擋下。第二輪起每一輪都照整個分支執行的話，`/code-review` 多半只找到要使用者決定的事或註解寫法，每一輪卻要花 9～21 分鐘。

## 下一步

修改者照這張表執行列給修改者的指令後回報；審核者照這張表審完後回報。主 session 接著照 [open-pr skill](../open-pr/SKILL.md) 的順序做。
