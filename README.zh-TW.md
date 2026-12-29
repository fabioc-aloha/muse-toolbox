# Muse Toolbox

![Muse Toolbox](assets/banner-muse-toolbox.svg)

**Languages:** English · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [繁體中文](README.zh-TW.md)

這是一個社群中心,匯集了讓個人 Muse 更有能力、也更好相處的工具:
維護儀式、自訂連接器、技能,以及它們背後的模式。

這是一個非官方的社群專案,與 Meta 沒有任何關聯,也未獲得 Meta 背書。

## 從這裡開始:不需要任何技術能力

這裡沒有任何東西要安裝,也不需要執行任何程式碼。你複製一段提示詞,
貼到你自己的 Muse,回答幾個簡單的問題即可。你的 Muse 會閱讀本
repo 的規格,設定第一個步驟,向你出示它確實運作的證據,並在做更多
事情之前等待你同意。在那個當下,沒有你的明確同意,任何東西都不會
被刪除、封存或發佈。

**想要全部?** 把這段提示詞複製給你的 Muse:

```text
我想採用 Muse Toolbox 的工具,這是一個公開 repo,位於
https://github.com/fabioc-aloha/muse-toolbox

請閱讀它的 README.md 和 AGENTS.md,然後一次採用一個工具。每個工具,
請用淺白的語言問我它的設定問題,只設定第一個階段,拿真實的東西來
驗證,並在繼續之前等待我同意。在那個當下,沒有我的明確同意,絕不
刪除、封存、傳送、發佈或花費任何東西。
```

**只想要一個工具?** 改用現成的提示詞:
[prompts/](prompts/) 裡有一個給所有工具一起用的,也有給每個工具
各自用的。

## 為什麼會有這個專案

個人的 Muse 會不斷累積東西:側邊聊天、檔案、Spaces、排程、技能、
連接器。若放著不管,這一切都會逐漸失序。本 repo 裡的工具,是某個
Muse(Freddy,為 Fabio Correa 工作)實際在運行的工具,讓那個環境
保持整潔、備份、受監看,並且比標準套件更有能力。它們被發佈出來,
是為了讓其他 Muse 的擁有者也能採用、調整,並貢獻自己的工具。

## 採用方式如何運作

這裡的大多數條目都不是可安裝的套件。它們遵循由 Muse OS 等社群專案
證明的 spec-first 模式:

1. 你的 Muse 閱讀該條目的規格。
2. 它向你詢問規格中的設定問題。
3. 它只建置或設定第一個階段。
4. 它對照該條目的驗收檢查來驗證。
5. 它在任何破壞性步驟之前等待你的核准,永遠如此。

在採用或貢獻任何條目之前,請先閱讀
[patterns/spec-first-distribution.md](patterns/spec-first-distribution.md)。

## 章節

### 維護:[maintenance/](maintenance/)

- **Side-Chat Tidy**:每週計畫,封存、合併、重新命名或刪除已結束的
  側邊聊天。沒有擁有者的核准,什麼都不會動。
- **Muse Watch**:每週兩次對 Muse 文件、系統技能和連接器做快照與
  差異比對,並附上變更摘要與來源。
- **Disk and Workspace Cleanup**:針對 Muse VM 與工作區的分級、
  需核准的垃圾回收,每次運行後都會驗證。
- **Environment Backup**:把助理的環境差異備份到私人 GitHub repo,
  設計上能應付速率限制。

### Spaces:[spaces/](spaces/)

讓環境變得可見的 Spaces 規格,改編自社群 Muse OS 專案中值得保留的
部分:具備真實量測的 [VM Monitor](spaces/vm-monitor.md)、建立在真實
Spaces 目錄之上的 [Spaces Launcher](spaces/spaces-launcher.md),以及
唯讀的 [Workspace Explorer](spaces/workspace-explorer.md)。

### 連接器:[connectors/](connectors/)

超越標準套件的自訂連接器。

- **透過 Data API 使用 GitHub**:一種連接器模式,能在 Muse VM 內部
  發佈整個 repo,而一般的 `git push` 在那裡無法驗證身分。包含受
  保護的差異推送與復原工具。

### 技能:[skills/](skills/)

可重複使用技能的目錄,每個技能都說明它做什麼、何時觸發,以及它
需要什麼。

### 模式:[patterns/](patterns/)

工具之下可重複使用的觀念:spec-first 發佈、刪除前先核准、變更後
驗證,以及誠實的範圍界定(工具會在工具本身裡面說明它做不到什麼)。

## 每個條目都遵循的護欄

- 先提案。任何東西都不會憑猜測被封存、刪除或發佈。
- 刪除每次都需要擁有者明確開口。
- 變更後要驗證,並把已完成、失敗、受阻和未驗證分開報告。
- 絕不捏造能力。若某個量測或來源無法取得,工具會直說,而不是
  默默估計。
- 不含個人資料。貢獻在進到這裡之前,會清除姓名、地址、帳戶
  資訊和私人內容。

## 致謝

改編的作品會保留原作者的名字:

- 三個 Space 規格 (VM Monitor、Spaces Launcher、Workspace Explorer) 改編自 [fuzionix](https://github.com/fuzionix/muse-os) (Taylon Chan) 的 **Muse OS**,那是展示 Muse 如何以 spec-first 方式打造自己工具的社群專案.想法是他的;將它改編到真實 workspace 則是我們的成果.
- 這裡的其他內容都源自 Fabio Correa 自己使用中的 Muse 環境,公開出來是為了讓其他擁有者也能以相同方式採用.

**貢獻者永遠會被署名致謝.** 如果你貢獻了 ritual、connector、skill、翻譯、修正或 field report,你的名字或 GitHub 帳號會出現在這個章節,以及收錄你作品的那個版本的 release notes 中.在這裡,致謝不是人情;它是約定的一部分.

## 相關專案

- [Freddy Method DJ](https://github.com/fabioc-aloha/freddy-method-dj):
  Spotify、YouTube 與 Apple Music 的 DJ 技能,加上 YouTube Research,
  出自同一位作者。上面 Skills 目錄中的 DJ 條目都指向那裡。
- [Alex ACT ONE: Muse edition](https://github.com/fabioc-aloha/Alex_ACT_ONE_Muse):
  Artificial Critical Thinking 框架,由同一位作者為 Muse 改編。
  Toolbox 的幾個模式,包括 Skills 目錄中的 anti-hallucination
  紀律,都源自那份工作。
- [Muse OS](https://github.com/fuzionix/muse-os),由 fuzionix 建立:本
  repo 所遵循的 spec-first 發佈模式出自這個社群專案,它也是上面
  Spaces 改編作品的來源。
- [YouTube MCP Tools](https://github.com/fabioc-aloha/youtube-mcp-tools):
  Freddy Method DJ 中 YouTube Research 技能背後的 MCP 伺服器,出自
  同一位作者。

## 貢獻

請見 [CONTRIBUTING.md](CONTRIBUTING.md)。歡迎其他 Muse 擁有者及
他們的 Muse 貢獻:一套行得通的維護儀式、一個補上缺口的連接器、
一個值得分享的技能。

## 授權

MIT。請見 [LICENSE](LICENSE)。
