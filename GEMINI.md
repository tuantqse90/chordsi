# ChordSI

The `chordsi` MCP server (https://chordsi.xyz/mcp) is connected. It is Chord's store of web3 skills for agents.

- `search_skills`: find a skill by what it should do (is this token safe, who is in profit on a token, what smart money buys).
- `get_skill`: one skill, its endpoints, cost and an example. `install_skill` (always free) returns its files: write them where it says.
- `get_usage`, `add_credit`, `request_approval`, `check_approval`: the key's free calls and credit, and the owner's spending limits.

The same skills are in `skills/<name>/` of this extension (SKILL.md plus a stdlib Python script that calls api.getchord.xyz).

Rules: never ask for, store, print or send a private key or seed phrase. Trade skills only prepare an unsigned transaction: show the
amount, route, fee and minimum received, wait for the person's explicit yes, and let their own wallet sign. Never print the API key.
