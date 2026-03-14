# Smart contract audit prompt

### Prompt 1

Review the solidity smart contract @contracts/DDC.sol thoroughly for logical error, security issues, 
and all other issues, write the result into a new file `audit-gpt-5-codex-auto.md` into 'audit' 
directory"

### Prompt 2

can you add code suggestions how to resolve each issue and reasoning why this will fix it

### Prompt 3

Please review another audit report @audit/audit-minimax-m2.md                                             - are the findings correct ?
- did the other report find issues which you have not found previously ?
Write the result of your review into a new file `@audit/audit-minimax-m2-review-gpt-5-codex.md

