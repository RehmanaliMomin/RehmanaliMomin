### Rehmanali Momin

I'm a staff engineer in Bengaluru. I build security for AI coding agents, developer tools, and the data platforms underneath them.
The open source work below is mostly small Go CLIs: one binary each, local by default, installable from a single Homebrew tap.

#### AI agent security

- [**secretrail**](https://github.com/RehmanaliMomin/secretrail): finds the API keys, tokens and private keys you have already sent to coding agents, by scanning Claude Code, Codex, Cursor, Gemini CLI and OpenClaw transcripts on your machine. Masked output only. `brew install RehmanaliMomin/tap/secretrail`

- [**lurewatch**](https://github.com/RehmanaliMomin/lurewatch): finds "paste this command" and password-zip malware lures in agent skills, plugins and GitHub issue comments, as a CLI and a GitHub Action. Never runs anything. `brew install RehmanaliMomin/tap/lurewatch`

#### Developer workflow

- [**dafuq**](https://github.com/RehmanaliMomin/dafuq): fixes your previous console command. A single-binary Go rebuild of thefuck with all 169 rules passing its test suite, a local-first AI fallback and a mode agents can call. `brew install RehmanaliMomin/tap/dafuq`
- [**git-confess**](https://github.com/RehmanaliMomin/git-confess): writes your standup from git and your coding agent history, with an `--honest` mode for what really happened. `brew install RehmanaliMomin/tap/git-confess`
- [**busfactor**](https://github.com/RehmanaliMomin/busfactor): finds the code only one person (or nobody still here) understands, from git history. Per-directory bus factor, a CODEOWNERS audit and a CI gate. `brew install RehmanaliMomin/tap/busfactor`
- [**womm**](https://github.com/RehmanaliMomin/womm): works out what a project really needs (toolchains, versions, services, env vars) and generates a reproducible devcontainer. `brew install RehmanaliMomin/tap/womm`

#### Just for fun

- [**agentswrapped**](https://github.com/RehmanaliMomin/agentswrapped): your year with AI coding agents, Spotify Wrapped style, in the terminal. `brew install RehmanaliMomin/tap/agentswrapped`
- [**rigged-wheel**](https://github.com/RehmanaliMomin/rigged-wheel): a spin-the-wheel that always lands on the tiny slice. For settling arguments.

#### Other experiments

[inkreel](https://github.com/RehmanaliMomin/inkreel) (hand-drawn explainer reels made by an agent), [logopile](https://github.com/RehmanaliMomin/logopile) (a physics pile of SaaS logos with natural-language search), [TetrisGame_Laya](https://github.com/RehmanaliMomin/TetrisGame_Laya) (Tetris played by a decision model, no search).

#### Writing

I write about coding agents, reliability and engineering judgement at [rehmanalimomin.github.io/thoughts](https://rehmanalimomin.github.io/thoughts/).

All tools: `brew tap RehmanaliMomin/tap`. Most of this code was written with AI assistance and reviewed by me.
