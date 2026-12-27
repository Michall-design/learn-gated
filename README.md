# Learn Gated (`learn_gated`)

A `SKILL.md` rulebook to stop AI from dumping walls of text when you're trying to learn something.

## Why I built this

- AI gives answers too fast and dumps too much text at once.
- Long progress bars break focus, so progress stays hidden by default.
- Saying "got it" doesn't mean you learned it. You stay on the current step until you pass.

## What it does

- **Checks context first (Step 0):** Confirms your platform (e.g., macOS `zsh`) and clears up ambiguous acronyms (`EM`, `PD`, `DR`, `CDR`) before teaching.
- **Goal + Quick Quiz:** You pick what you need (**read / discuss / use**). A 1–2 question quiz checks your starting level instead of asking you to guess.
- **Flexible time (`Timebox Cap`):** Estimates total time from your goal and level. Enter how many minutes you have right now, and it tells you what you can finish today, with break prompts at 15, 45, or 90 minutes.
- **Small steps & strict gates:** One short point per turn (100–200 words). A simple check per step, and a new scenario at the end of each stage.
- **Less clutter:** Collapsible `<details>` progress bar, skips unused jargon, re-tests old weak spots, and compares estimated vs. actual time.

## How to use

Put `skills/learn_gated/SKILL.md` into your agent's skills folder (or paste it into custom instructions), then run:

```text
@learn_gated <topic>
```

Any feedback or suggestions are welcome. Feel free to open an issue or start a discussion.

---

# Learn Gated (`learn_gated`) — 中文說明

這是一個純文字規則檔（`SKILL.md`），用來管住 AI，別讓它教東西時一次倒出一堆字。

## 為什麼要做這個？

- AI 給答案太快、一次給太多字，很容易直接看傻。
- 看到落落長的進度條會焦慮、想放棄，所以預設折起來。
- 隨便回一句「懂了」其實沒真懂。答錯就卡關，真的會了才准往下走。

## 運作方式

- **先對焦再教（Step 0）：** 先確認平台（例如 macOS `zsh`）和多義英文縮寫（像 `EM`、`PD`、`DR`、`CDR`），免得教錯方向。
- **看目的＋快篩定程度：** 先選學完想做到哪（**看得懂／能溝通／能運用**），再用 1–2 題快篩讓 AI 判斷你現在程度到哪。
- **彈性填時間（`Timebox Cap`）：** 依目標和程度差距算總時間。填上今天只有幾分鐘，它會直接跟你說這段時間能學到哪，並在 15、45 或 90 分鐘左右提醒休息。
- **一次一小步、答對才放行：** 每步只講一個重點（100–200 字）。平時考單一動作，每個階段結束出全新的綜合題驗收。
- **減少干擾：** 進度條預設收起來、用不到的術語直接刪掉、抽考之前卡過的地方，順便對照預估跟實際花的時間。

## 怎麼用？

把 `skills/learn_gated/SKILL.md` 放進你的 Skill 資料夾（或貼到自訂指令），輸入：

```text
@learn_gated <想學的主題>
```

有任何建議指教歡迎提出討論！
