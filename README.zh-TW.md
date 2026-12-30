# Hakenly

**在你的 Mac 上，指揮 AI 寫程式的團隊。**

你已經有 Claude Code、Codex 或 Gemini 了。Hakenly 給它們名字、角色和工作的地方。你只要派任務、看誰在做什麼，有人需要你的時候再出手。

[English](README.md) · [更新內容](https://github.com/JasonSung0724/hakenly-app/releases)

![總覽：辦公室裡看得出誰在工作、誰在等你、誰在休息](screenshots/zh-TW/overview.png)

## 下載

**[下載最新版](https://github.com/JasonSung0724/hakenly-app/releases/latest)** · macOS 15 以上 · Apple 晶片與 Intel · 免費

1. 打開 `.dmg`，把 Hakenly 拖進「應用程式」再打開。不需要 Hakenly 帳號。
2. 至少安裝並登入一個引擎：[Claude Code](https://claude.com/claude-code)、[Codex](https://developers.openai.com/codex)，或 Gemini（透過 Google 的 Antigravity CLI）。Hakenly 用的是你自己的訂閱。

之後的新版本會直接在 App 裡更新。Gemini 是新加入的，目前測試還不多。

## 它做什麼

### 一眼看懂的辦公室

每個 Agent 都有名字、角色和自己的位子。工作中的人坐在桌前，一起做同一個任務的人會坐同一桌。等你回覆的人在休閒區，休息中的人在床上。旁邊的小框寫著他們手上的任務。

### 不用開終端機就能回覆

點任何一個人，就能看到他的每個任務：做到哪、最後說了什麼、需要你做什麼。直接在那裡回覆就好。

<img src="screenshots/zh-TW/reply.png" alt="一個 Agent 的任務，其中一個在等你回答" width="380">

### 一位可以直接對話的主管

用白話告訴主管你要什麼。他會拆成任務、交給合適的 Agent、追進度，再回報給你。

不在電腦前？用你自己的 Telegram、Slack 或 Discord 機器人傳訊息給他。交辦的 Agent 做完後，結果會回到同一個聊天。只有你配對的聊天能找到他。你的 Mac 要開著，Hakenly 也要開著。

### 每個任務都有成果

任務可以是寫程式、回一則訊息，或整理一張工單。做完後，任務頁最上面會寫明結論、怎麼驗證的、還有什麼沒解決。

![任務的成果和流程](screenshots/zh-TW/task.png)

### 會自己交接的流程

步驟只要定義一次，每一步都有負責的角色，或是你自己。Agent 做完自己那一步，下一個角色就帶著書面交接接手。任何一步都可以退回。

![流程](screenshots/zh-TW/workflows.png)

### 交給最適合的人

選 Agent、選資料夾、選他不用問就能做到什麼程度。兩個 Agent 要動同一個 repo？Claude Code 的 Agent 可以在自己的副本裡工作，不會互相踩到。

<img src="screenshots/zh-TW/assign.png" alt="開始工作階段" width="420">

### 整齊的記憶

Agent 在專案裡學到的事分成四類：規則、決定、開發、維運。每個主題都寫明什麼時候該看，所以他們只會打開跟工作有關的。需要整理時主管會動手，你也可以全部自己改。

<img src="screenshots/zh-TW/memory.png" alt="專案的記憶" width="520">

### 角色用管理的，不用每次貼提示詞

每個角色都寫明負責什麼、怎麼做、哪些留給別人。可以為角色加上技能和連線，還有一份所有 Agent 都會讀的團隊提示詞。改一次，之後每個新的工作階段都照做。

![角色](screenshots/zh-TW/roles.png)

### 一天的事都在同一頁

「今天」列出到期的、等你處理的、今天的成果，以及稍後還會執行的事。排程會在你設定的時間啟動 Agent 或腳本。

![今天](screenshots/zh-TW/today.png)

### 檔案、變更和留言

檔名、資料夾、內容都能搜尋。看變更時可以在某一行留言，交給寫的那位 Agent。在檔案或資料夾上按右鍵，也能直接交給別人。

![變更，以及給 Agent 的留言](screenshots/zh-TW/files.png)

### 知道什麼事需要你

等你審查的 PR、失敗的 CI、部署狀態：監控頁用你自己登入的 `gh` 或 `glab` 去看，在你把事情交給 Agent 之前不花任何 token。

![監控](screenshots/zh-TW/monitor.png)

### 接上你的工具，守住你的機密

GitHub、Jira、Linear、Notion、Google、Slack、Discord、Supabase、Sentry、你自己的 API 等等。每個 Agent 只能用給他的連線。機密留在 macOS 鑰匙圈；Agent 要用你的名義發訊息時，Hakenly 會先問你，除非你關掉。

![連線](screenshots/zh-TW/connections.png)

## 在你的 Mac 上，屬於你

- **本機。** 沒有 Hakenly 伺服器。任務、筆記和紀錄都在你 Mac 上的一個資料夾裡。
- **隱私。** 沒有使用分析。Hakenly 會到 GitHub 檢查新版本；其他內容只會用你自己的帳號，送到你接上的引擎和服務。
- **外觀隨你。** 淺色與深色、多種主題、English 與繁體中文。

![淺色模式](screenshots/zh-TW/overview-light.png)

**先知道一下：** 任務完成、Agent 也結束後，過一小時會刪除那個 Agent 的對話。成果、筆記和文件都會保留。可以在「設定 → 一般 → 工作階段」更改。

另外有一段 [40 秒示範影片](media/hakenly-demo.mp4)，是用較早的版本錄的，有些畫面跟現在不同。

## 問題與回報

請[開一個 issue](https://github.com/JasonSung0724/hakenly-app/issues)，說明你做了什麼、預期什麼、實際發生什麼。

## 條款

Hakenly 可免費使用，依現狀提供，不附任何保證。原始碼不公開。Hakenly 與 Anthropic、OpenAI、Google 無關；Claude Code、Codex、Gemini 與 Antigravity 為其各自所有者的產品。

© 2026 Probizio
