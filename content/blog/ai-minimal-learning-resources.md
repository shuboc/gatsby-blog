---
title: "資深軟體工程師的極簡 AI 學習清單（2027）"
tags: ["ai"]
date: "2026-12-11"
---

本文列出我在學習 AI 的過程中，精心篩選出的極簡學習資源清單。

重點是，大部分是免費的！

提醒：這份清單不需要全部學完，因為我也沒有😂。

## 第一個要問自己的問題

大家都說要學AI，但是具體到底是要學 AI 的什麼？

是用 AI agent 寫程式 (Agentic Coding)，還是打造一個包含 AI 功能的產品 (AI Engineering)？

我猜對大部分的軟體工程師來說，是指 Agentic Coding。

如果是真的要打造以 Agent 為核心的產品，可以跳到 AI Engineering 的章節。

## 不容易過時的軟體工程知識

我追逐了幾個月的 AI 工具、心法，感想是很累，而且越學越焦慮。

我開始想：我真的需要一直追逐新東西嗎？有哪些東西是長久不變的，值得我慢慢搞懂？

- John Ousterhout 的 A Philosophy of Software Design：有[繁體中文版](https://yingang.github.io/aposd2e-zh/zh-tw/)。AI 很擅長產生一大堆程式，可是判斷這些程式能不能用、會不會讓系統更複雜，責任還是在你身上。

## Agentic Coding

### 心法

- Simon Willison 的 [Agentic Engineering Patterns](https://simonwillison.net/guides/agentic-engineering-patterns/)：導入 Red/Green TDD、讓 AI 幫助你理解程式碼等作法，值得一看。
- Anthropic 的 [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)：理解為什麼 Context 是有限的。雖然是從打造 agent 的角度寫的，但是原理套用在操作 coding agent 上一樣適用。

### 單一工具（非必要）

- Anthropic 的 [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)：如果有在用 Claude Code 可以看，但是最佳實踐會一直變，所以稍微看過就好。

## AI Engineering

### 心法

- Anthropic 的 [Building effective agents](https://www.anthropic.com/research/building-effective-agents)：能做成簡單的 workflow，就不要做成 agent。

### 實作

- ✅ Anthropic 的 [Building with the Claude API](https://academy.claude.com/courses/building-with-the-claude-api)：了解 Agent 背後運作的原理，甚至是實作自己的 Agent。

### Evals

- Hamel Husain 的 [Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/index.html)：沒有 eval，你怎麼知道改了 prompt 有沒有變好？靠感覺？

## 非免費但還是值得投資的資源

- Chip Huyen 的 《AI Engineering》：如果 AI Engineering 只能讀一本書的話就讀這本。不過書不是免費的，所以放在這邊。

## 結論

讓我們專注在那些歷久彌新的，而非追逐潮流。

再次溫馨提醒：你不需要學完這份清單上的所有東西。

值得學的東西太多了，但不代表我們就什麼都有必要學。

能夠辨別什麼是現在需要學的，什麼只是因為焦慮驅動可以再等等，也算是軟體工程師的核心技能吧！