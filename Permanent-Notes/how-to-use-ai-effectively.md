---
title: How to use AI effectively
modified: 2027-01-02
---

> The dumbest person you know is currently being told “You’re absolutely right!” by ChatGPT.

---

**AI 是想法的「放大器/加速器」，而不是想法的「產生器」。**[^1]

> 一種是找「陪練」，一種是請「代打」。

The intended roles AI should play: Treat it as a collaborative partner—an _assistant_, _co-worker_, _helper_, _coach_, or _adviser_—not a _contractor_ to whom you completely delegate your tasks and offload your responsibilities. <mark>Remember: What you outsource will _atrophy_.</mark>

AI is an eager intern or new grad hire, not a senior engineer. Give it the work nobody else wants, check every output, and never hand mission-critical work to it.

Analogy:

* 「0 到 1」的突破仰賴人類的創造力，而 AI 工具則擅長將「1 到 100」的流程高效擴展。
* 備料 → 煮飯 — 人類準備原料（想法、脈絡、上下文、線索），AI 負責烹調上菜
* 點 → 線 + 面 — 人類提供零散點子，AI 將其串聯成有結構的成果
* AI 是龍；人類是騎士

---

# [The Bicycle of the Mind](https://chengweihu.com/six-tiny-musings-on-ai/)

AI is not just a tool, but an extension of our will, allowing us to accomplish feats that were once thought impossible.

> [“We humans are tool builders. [...] And so for me, a computer has always been a bicycle of the mind. Something that takes us far beyond our inherent abilities.” — Steve Jobs](https://allaboutstevejobs.com/videos/misc/future_of_pc_1990)

* 人類的價值：定義問題＋用全域視野調度 AI 工具
* 人：決定什麼是對的事；AI：負責把事情給做對

---

# 自己是最大的瓶頸（The Human Bottleneck）

* For many tasks, the human is the bottleneck, not the model, because the difficult part is in communicating to the model exactly what kind of solution the human wants. The information is “in the model” already, but it takes a very smart human to pull it out.
* Human completes the modal.
* AI doesn’t start at a fixed level of intelligence — it interacts with you at your current level of ability, understanding, or skill, and then helps you improve from there.
* 所有的瓶頸（Bottleneck）最終都回歸到人類自己身上，也就是「你的認知能力」與「你知不知道自己要／不要什麼」
* 越來越多事情變得可以做，懂得如何取捨、[說不](how-to-say-no-with-grace-and-style.md)，決定 [不做](focus-is-about-saying-no.md) 哪些事情 [^2]，就變得至關重要。[^3] [^4] [^5]

	> [“No amount of automated asset generation is going to fix a broken steering wheel.” — Luke Dicken](https://80.lv/articles/game-ai-expert-explains-where-ai-actually-belongs-in-game-development-and-the-risks)

---

* **I think before I prompt.** I clarify the problem, my perspective, and what I actually believe before asking a machine to weigh in.
* **I write before I refine.** I force myself to produce a bad first draft before touching any tools.
* **I decide before I optimize.** I form an initial core judgement by myself, then use tools to pressure-test or improve it.

---

1. [Prompt Engineering](prompt-engineering.md) (提示詞工程)
2. Context Engineering (脈絡工程)
3. Harness Engineering (駕馭工程)

---

**[Remember to be kind to AI.](https://www.reddit.com/r/singularity/comments/xi51fn/remember_to_be_nice/)** Saying “please” can actually improve accuracy by signaling to the model that you’re issuing a command rather than asking a question, which helps narrow the search space.

---

# A/B Testing

Develop an _[experimental mindset](the-growth-mindset.md)_ when using AI—treating it as a partner to learn from through trial and error.

---

# For software development

AI tools are a force multiplier. **Not for code generation** [^6], but for the hardest part of software development: learning new things, and _applying them appropriately_. **Don’t use it solely to gather information.** Treat it as a personalized learning companion/tutorial to explore ideas and deepen your understanding of key concepts. [^7] Be sure to [take notes](note-taking.md) along the way.

---

**Never consume “LLM copy-pasta” without scrutiny.** [^8] Always validate the information and think critically using your own understanding.

> In my opinion, the biggest issue is the complete lack of problem-solving and debugging skills. The second is an over-reliance—you can’t do anything without it guiding you step by step.

---

A good LLM serves as a great groove-greaser / a productivity catalyst—helping you dive into focused work (e.g., boilerplates) or more informed research faster. It’s invaluable for <mark>filling in the gaps</mark>. [^9] For example, onboarding faster into unfamiliar codebases—ask AI to explain, summarize, or navigate the code.

---

[AI tools are ironically way more useful for experienced devs than novices.](https://www.reddit.com/r/ExperiencedDevs/comments/1jzpzkm/ai_tools_are_ironically_way_more_useful_for)

* Bad programmer + AI = Lots of bad code
* Medium programmer + AI = Lots of medium code
* Great programmer + AI = Lots of great code

> Low-skill developers can produce bad code much faster, while high-skill developers can produce good code even faster.

---

## [Best practices for using AI in VS Code](https://code.visualstudio.com/docs/copilot/copilot-tips-and-tricks)

* ⭐️ Write natural language comments before coding:
	* Helps in generating **more relevant** code
	* Works well for boilerplate and repetitive tasks
* Use Copilot **as an assistant, not a replacement** :
	* Still apply **your own coding knowledge**
	* Use Copilot to explore **alternative solutions**
	* Never **blindly accept** Copilot’s suggestions—review for:
		* **Correctness** (logic, syntax, and expected output)
		* **Security risks** (avoiding hardcoded secrets or unsafe patterns)
		* **Performance considerations**
* Keep chat history relevant. Provide the right context.
	* Reference files, folders, or symbols in your prompt by using `#<file name>`, `#<folder name>`, or `#<symbol>`.
	* Drag and drop files, folders, or editor tabs onto the chat prompt.
	* Add problems, test failures, or terminal output to your prompt.
	* Add images or screenshots to your prompt.

---

[How I Work with Agents](https://huam.ing/how-i-work-with-agents)

[^1]: 修潤，而非生成。
[^2]: Rework is the expensive part of software. The longer a wrong direction runs before anyone catches it, the more the reversal costs. Measure that, not tool speed.
[^3]: [當我們什麼都能做，還知道自己想做什麼嗎？](https://ryo.lu/journal/when-we-can-do-anything)
[^4]: [用 AI 開發的三個體悟](https://wiwi.blog/blog/three-ai-takeaways)
[^5]: [Less is more, more or less](https://jakub.kr/writing/less-is-more)
[^6]: Why? They often hallucinate confidently.（一本正經地胡說八道/講幹話、似是而非、包裝得煞有其事）
[^7]: Surface knowledge is easy. Real knowledge still has to be earned.
[^8]: Even when you copy code from elsewhere, you should always type it out manually. Why? It helps reinforce the syntax and structure in your mind. By physically typing the code, you engage more actively with it, which can lead to better understanding and retention.
[^9]: Most of a software engineer’s work doesn’t involve writing everything from scratch, but rather adapting new requirements into layers of code shaped by generations of other engineers. In these situations, what’s truly needed is **[patience](a-man-who-is-a-master-of-patience-is-master-of-everything-else.md)**—and a deep understanding of how others have built and thought through the system.
