# Hakenly

**在你的 Mac 上，指揮 AI 寫程式的團隊。**

你已經有 Claude Code 或 Codex 了。Hakenly 給它們名字、角色和工作的地方——你只要派任務、看誰在做什麼，有人需要你的時候再出手。

[English](README.md)

![總覽](screenshots/overview.png)

## 下載

**[下載最新版](https://github.com/JasonSung0724/hakenly-app/releases/latest)** · macOS 15 以上 · 免費

> 第一個公開版本即將推出。追蹤這個 repo 的 Releases 就會收到通知。

打開 `.dmg`，把 Hakenly 拖進「應用程式」，打開就能用。不用註冊、不用帳號，之後會自動更新。

你需要先安裝並登入 [Claude Code](https://claude.com/claude-code) 或 [Codex](https://developers.openai.com/codex)——Hakenly 用的是你自己的訂閱。

## 它做什麼

### 一個團隊，而不是一堆終端機

雇用 agent 並給每個一個角色：開發、架構、QA、DevOps、資安。每個人有自己的設定、記憶和連線。總覽頁一眼看出誰在工作、誰有空、誰在等你。

![Agent](screenshots/agents.png)

### 以任務為中心

任務可以是寫程式、回一則訊息，或整理一張工單。交給 agent 之後，它會沿著你的流程走——需求、開發、審查、測試——做完一步就自動交給下一個角色。

![任務](screenshots/task.png)

### 一位可以直接對話的主管

用白話告訴主管你要什麼。它會拆成任務、交給對的人、追進度、再回報給你。不在電腦前的時候，從 Telegram、Slack 或 Discord 找它，結果也會回到那裡。

### 知道什麼事需要你

等你審查的 PR、失敗的 CI、部署狀態：監控頁用你自己的 `gh` 登入去看，在你把事情交給 agent 之前不花任何 token。

![監控](screenshots/monitor.png)

### 接上你的工具，守住你的機密

GitHub、Jira、Linear、Notion、Slack、Supabase、Sentry、你自己的 API、你的 Telegram 帳號。每個 agent 只拿得到你給它的連線。機密留在 macOS 鑰匙圈，不會交到 agent 手上——當它要用你的名義發訊息時，Hakenly 會先問你。

![連線](screenshots/connections.png)

## 在你的 Mac 上，屬於你

- **本機。** 沒有伺服器，也沒有 Hakenly 帳號。任務、筆記和紀錄都在你 Mac 上的一個資料夾裡。
- **隱私。** Hakenly 不會把任何東西傳到別處。agent 送出的內容，是用你自己的帳號送到你接上的服務。
- **安靜。** 淺色與深色、多種主題、English 與繁體中文。

![淺色模式](screenshots/overview-light.png)

## 問題與回報

請[開一個 issue](https://github.com/JasonSung0724/hakenly-app/issues)，說明你做了什麼、預期什麼、實際發生什麼。

## 條款

Hakenly 可免費使用，依現狀提供，不附任何保證。原始碼不公開。Hakenly 與 Anthropic、OpenAI 無關；Claude Code 與 Codex 為其各自所有者的產品。

© 2026 Probizio
