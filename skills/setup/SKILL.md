---
name: setup
description: 把 issue-to-pr 用的 issue 模板、PR 模板寫進目前這個 repo 的 `.github/`，或跟 plugin 附的版本比對差異。新的 repo 裝好 plugin 之後執行一次；plugin 的模板更新之後，再執行一次同步。
disable-model-invocation: true
---

# setup

GitHub 網頁開 issue、開 PR 時只讀 repo 自己的 `.github/`，讀不到 plugin 裡的檔案；`issue`、`open-pr` skill 也照 repo 的 `.github/` 寫。所以模板要放進每個 repo。這個 skill 資料夾的 `templates/` 是原始的那份，各 repo 的 `.github/` 由這個 skill 產生，改模板時改 `templates/`，不在各 repo 各改各的。

## 步驟

1. 在 repo 根目錄執行。讀這個 skill 資料夾的 `templates/`，和 repo 的 `.claude/project.md`。
2. 把模板裡的 `{{看板}}` 換成看板：
   - 看板名稱寫在 project.md 的「看板」。用 `gh project list --owner <repo 的擁有者> --format json` 找標題相同的看板，換成 `<擁有者>/<看板編號>`，例如 `Anderson-chen/6`。
   - project.md 沒有「看板」，或找不到那個看板，就把 `projects:` 那一行和它上面的註解拿掉，並告訴使用者 issue 不會自動加進看板。
3. 檢查模板會貼的 label（`bug`、`epic`）在這個 repo 有沒有：`gh label list --json name`。沒有的列出來，問使用者要不要建立；網頁上開 issue 時，不存在的 label 不會貼上。
4. 跟 repo 現有的 `.github/` 比對，列給使用者看：
   - 會新增的檔案。
   - 會改的檔案，附上差異。
   - 內容一樣的檔案，只列檔名。
   - repo 有、`templates/` 沒有的檔案（例如 workflow）不動，也不刪。
5. 使用者確認後才寫入。使用者可以只選其中幾個檔案。寫入後不 commit，告訴使用者改了哪些檔案。

## repo 要不一樣時

每個 repo 不同的值放在 `.claude/project.md`，模板只寫通用的內容，所以 label 的說明寫「照 `.claude/project.md`『label』一段選」，不寫各 repo 的 label。

repo 真的要改模板本身時，下次執行這個 skill 會列出那些改動被蓋掉的差異。使用者可以不選那個檔案；所有 repo 都適用的改動，就改回 plugin 的 `templates/`。
