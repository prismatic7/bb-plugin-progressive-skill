# Skill lists that stay inside a budget

A large skill catalogue is useful until it is pasted into every prompt. Progressive skill ranks it instead: skills you actually use rise, skills nobody touches decay, and the list is trimmed to a character budget.

A port of the Hermes `progressive-skill` plugin's decision core to BB's plugin model.

## Tools

- `progressive_skill_list` — the catalogue ranked by usage with recency decay, capped to a token budget, with a `★` on promoted skills.
- `progressive_skill_used` — record that a skill was actually used, so the ranking learns.

## How the ranking works

- Recency decay — `score = count × exp(-Δdays / 30)`. Ten uses a month ago score lower than three uses yesterday.
- Promote threshold — a decayed score of 2.0 or more marks a skill `★`.
- Budget cap — the ranked list is trimmed to a character budget, default 4600 characters (roughly 1150 tokens), keeping the highest-scored skills.

Usage is stored in the plugin's key-value store, so it persists across sessions and restarts.

## Settings

`budgetChars` and `promoteScore` are exposed, so the budget and the promotion bar are yours to set rather than baked in.
