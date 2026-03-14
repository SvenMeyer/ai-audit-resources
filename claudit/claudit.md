

https://x.com/i/status/2029447981821288940

Your AI agent now has access to 20k+ smart contract audit findings.

claudit - one-line install, works with Claude Code & Codex CLI, searches across all @SoloditOfficial findings, open source.

Huge shoutout to @Cyfrin for opening the Solodit API 🫡

https://github.com/marchev/claudit

---

Right now claudit is a structured search layer. The agent queries Solodit with filters and gets back matching findings. It works well for targeted lookups but the agent has to know what to ask for.

The next step I'm thinking about is RAG. Embedding the findings and letting the agent retrieve semantically similar vulnerabilities based on the code it's currently looking at. So instead of the agent deciding "I should search for reentrancy" (which would be hard), it would automatically surface relevant prior findings based on the code patterns it sees. That's where the real leverage is imho.

https://x.com/i/status/2029659872539857224

