# 貢獻指南 · Contributing

感謝你願意貢獻 **OLITHM**。這個專案由 OLITHM 維護，社群的回報、範例與文件修正都會直接改善它。

## 這個倉庫是什麼

這個倉庫是 OLITHM 的 GitHub 個人檔案、系列索引與共用社群文件。

## 可以貢獻什麼

- 修正失效連結、錯字、排版與無障礙問題。
- 改善英文翻譯與跨語言一致性。
- 補充 Mousai Atelier 系列的使用範例與導覽。
- 回報產品資訊、下載入口或方案說明的過時內容。

## 回報問題

請使用倉庫的 Issue 表單，並提供：

- 專案版本或 commit。
- 使用的 Agent／作業系統／瀏覽器與版本。
- 最小重現步驟、實際結果、預期結果。
- 相關日誌、截圖或 prompt 片段（請先移除敏感資訊）。

使用問題與開放式討論請走 [Discussions](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/discussions)。帳號、付款、授權與企業合作請走 [官方支援](https://www.olithm.com/support)。

## 提交 Pull Request

1. Fork 倉庫，從 `main` 建立描述性分支，例如 `docs/fix-install-link`。
2. 只改與 PR 目標相關的內容；避免順手重排整個檔案。
3. 本地提交請使用 `git commit -s`，讓 commit 包含 `Signed-off-by`。
4. 在 PR 模板中說明變更、原因、驗證方式與風險。
5. 如果變更涉及行為或路由，請附上修改前後的範例。

```bash
git clone https://github.com/dirty1234dirty-dev/dirty1234dirty-dev.git
cd dirty1234dirty-dev
git switch -c docs/your-change
# edit files
git commit -s -m "docs: explain your change"
git push origin docs/your-change
```

## 提交前請確認

- 不加入個人聯絡資訊、金鑰、追蹤參數泄漏或未經授權的商標素材。
- 產品名稱、價格、可用性與連結以官網為準。
- 大型視覺變更請先開 Issue 討論，避免風格分裂。
- 中英文 README 的結構與連結保持對應。

## 不要提交

- API Key、token、密碼、私鑰、資料庫連線字串。
- 他人的個人資料、客戶資料、未公開的商業資訊。
- 從其他專案複製的程式碼、圖片或文件，除非授權相容且明確標註。
- 與 PR 無關的格式化、依賴升級或大規模搬檔。

## 審查與合併

維護者會盡量在 3 個工作天內回覆。PR 可能被要求縮小範圍、補測試或補說明。合併方式依倉庫設定，可能使用 squash、rebase 或 merge commit；請保留 commit sign-off。

## 授權

- 技能倉庫的貢獻依 MIT 授權提交。
- 產品文件與個人檔案庫的貢獻依 CC BY 4.0 提交；產品軟體與二進位檔案仍為專有。
- 提交 PR 即表示你有權提供該內容，並同意依上述授權發布。

## 英文摘要

Open an issue with version, environment, reproduction steps, expected result, and actual result. For code or docs changes, fork the repository, create a focused branch, commit with `git commit -s`, and fill in the pull request template. Never include secrets or personal data. Usage questions belong in Discussions; account, billing, licensing, and partnership requests belong in <https://www.olithm.com/support>.
