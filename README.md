# 三語本地化同步 i18n Localization Sync

核對繁體中文（香港用字）、簡體中文、英文介面文字齊全一致，追蹤缺譯、過時譯文同佔位符錯誤。

## 用途
呢個係一個俾 AI 助手（例如 Muse）用嘅 Skill：將上面嘅工作流程寫成 `SKILL.md`，助手喺相關任務時按流程做，唔使每次重新交代規則。

## 適用場景
- 核對繁體中文（香港用字）、簡體中文、英文介面文字齊全一致，追蹤缺譯、過時譯文同佔位符錯誤。
- 需要可重複、可核實、講清限制嘅交付，而唔係即興估算。

## 點裝
1. 將呢個倉庫嘅 `SKILL.md`（同 `skill.yaml`，如有）複製到你助手嘅 custom-skills 目錄下一個新資料夾，例如 `custom-skills/i18n_localization_sync/`。
2. 重新載入／重啟助手，確認技能清單搵到呢個技能。
3. 唔需要額外 API Key；如流程涉及第三方服務，會先問你先用。

> 唔同助手平台嘅技能目錄位置可能唔同，請跟返你平台嘅文件；本倉庫唔提供官方安裝指令。

## 點用（例子）
- 「幫我對照三語 locale 檔，列出缺譯、佔位符唔一致同可能溢出嘅字串。」
- 「Sync the en / zh-Hant / zh-Hans strings and report untranslated keys.」

## 限制同安全邊界
- 唔好部分翻譯扮齊全：未譯、機器草稿未覆核會如實列明。
- 唔自動用第三方翻譯服務；用戶文字唔送去第三方，除非用戶明確選用。

## 授權
MIT，見 [LICENSE](LICENSE)。內容為原創撰寫；如有借鑑概念來源，已喺 `SKILL.md` 致謝並註明授權，唔複製原文。

---

## English

Keep Traditional Chinese (HK), Simplified Chinese and English UI strings in sync: missing keys, stale translations and placeholder checks.

**Install:** copy `SKILL.md` (and `skill.yaml` if present) into a new folder under your assistant's custom-skills directory, then reload the assistant. No extra API key is required; third-party services are only used with your explicit choice.

**Use:** ask in your own language, for example: “Sync the en / zh-Hant / zh-Hans strings and report untranslated keys.”

**Limits:** see the Chinese section above — findings only cover what was actually checked, unverified items are labelled, and private data is not uploaded to third parties.

**License:** MIT. Original writing; any concept sources are credited in `SKILL.md`.
