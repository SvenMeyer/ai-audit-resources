# zac.eth - zscole/ADVERSARIAL-CONSENSUS

https://x.com/0xzak

https://x.com/i/status/2019634341899346316

Spent too long watching agents rubber-stamp each other's work. "Looks good" isn't a review. It was becoming a real circle jerk.

So I added a step before anything ships. The reviewer spawns a fresh agent whose only job is to find problems. Fresh context. No loyalty to the artifact. Just the spec and a mandate to break things.

Y’all know I’m a fan of adverserial agentic protocols (can I coin that term?), so I called it Adversarial Consensus. The dissenter has to cite concrete failure modes and specific fixes or stfu. No vague "this might be an issue" crap is allowed.

In the first real test with the formal design, dissenter caught 6 bugs in code that passed normal review, including a critical vulnerability. Builder and reviewer both missed it. The dissenter didn't care about their feelings.

Incidentally, this initial design assumes two separate agent instances who can each spawn independent subagents, but it can be modeled for greater sets.

I will expand on this with a more effective plugin soon, but for now, you can simply use the following prompt that’s in the gist below. You can copy/paste it as is or you can say something like “This is our process now. Write it to memory. MaKe No MiStAkEs.”

Lmk if you like it or run some benchtests.

https://gist.github.com/zscole/0981ea42ae8ef042e41fbe26484a361d

