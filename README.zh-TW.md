# Sure Again?

## 你的 Agent 真的發揮了 100%，還是只把「可能」兩個字刪掉了？

![Sure Again? 海報：I’M MAYBE RIGHT. 中的 MAYBE 被紅筆劃掉](sure-again-poster.png)

一個只有一份 `SKILL.md` 的小工具。讓 AI 送出前找個具體理由反駁自己，連續三輪沒改口才定稿。

[English](README.md) · [查看 Skill](SKILL.md) · [下載版本](https://github.com/focaxisdev/sure-again/releases)

## 它怎麼運作？

1. 先寫草稿，草稿不算一輪。
2. 每輪回到原題和證據，找一個反例、漏掉的要求，或值得查證的事實。
3. **連續三輪的結論與足以影響決策的前提都一致**，才送出答案。結論改了就重新計數，只改措辭不算。
4. **最多五輪**。還沒穩定就明說哪裡不確定，只回答證據支持的部分。

不用裝套件、不用開另一個模型，也不需要額外 API 金鑰。每輪是同一個 agent 的自我覆核，不是獨立驗證。

## 怎麼試？

從 [Releases](https://github.com/focaxisdev/sure-again/releases) 下載並解壓，把裡面的 `SKILL.md` 放進你的專案：

| 工具 | 檔案位置 | 呼叫示例 |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/sure-again/SKILL.md` | `$sure-again 先挑戰這個答案，再給我結論。` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/sure-again/SKILL.md` | `/sure-again 先挑戰這個答案，再給我結論。` |

只想試一下，也可以把檔案內容直接貼進對話。

## 例子

「測試週四做完了，週五可以上線嗎？還需要法務核准，但不知道核准了沒。」

草稿可能說「可以」。第一輪發現漏了法務條件，改成「還不能確定」。接著兩輪再試著找有沒有其他證據或例外。最後答：「測試做完了，但法務還沒確認，不能承諾週五上線。」這是示意，不是模型實測成績。

適合用在漏掉一個前提就會改變結論的任務。它會多花一點時間和 token，而且 AI 也可能很有自信地錯三次。**三次沒改口，不代表三次都答對。** 重要的資訊還是要查證。

試過後，歡迎開 issue 分享它抓到真問題或原地打轉的例子。請使用公開或合成資料。

[MIT 授權](LICENSE)
