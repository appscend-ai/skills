# AppScend skills

Agent skills that publish your iOS app to the App Store and get it approved: your coding agent checks the app for what Apple would reject, fixes it on branches you review, sets up App Store Connect (in-app purchases, subscriptions, screenshots, review notes), submits, answers a rejection and ships updates. For Expo, React Native, Flutter and Swift apps.

## Install

    npx skills add appscend-ai/skills

| Skill | What it does | Just this one |
| --- | --- | --- |
| `app-store-review` | Get an iOS app through Apple's App Review with AppScend | `npx skills add appscend-ai/skills --skill app-store-review` |
| `app-store-release` | Prepare and ship a new version with AppScend | `npx skills add appscend-ai/skills --skill app-store-release` |

## They work through AppScend's MCP server

The skills call AppScend's tools, so your agent needs AppScend's MCP server too:

- Claude Code, Codex or Cursor: the AppScend plugin (appscend-ai/appscend-plugin on GitHub) brings the server, these skills, commands and an App Store subagent in one install.
- Any agent that takes an MCP server: add `https://api.appscend.ai/mcp`. On a Mac, `npx appscend agents` adds it to every coding agent it finds and asks first.

The first call opens AppScend's sign-in in your browser: you choose which apps the agent sees and what it may do. Keys are never typed into the chat. A free AppScend account scans your apps; publishing an app needs its one-time Approval Pass (see appscend.ai/pricing).

## What each plan lets your agent do

- Free: 1 agent that reads and does the work; publishing comes with the app’s Approval Pass.
- Pro: up to 3 agents that read, do the work and publish (each publish asks first).
- Studio: up to 10 agents that read, do the work and publish (each publish asks first).

## Your code and your keys

- The work runs on your Mac: scans, fixes, test runs and App Store Connect changes. `npx appscend` links it to AppScend.
- A scan sends facts (SDK names, settings, file and line locations, the text people see) and, with AppScend's checking model on, your source code with comments and secrets removed. The model reads it and it's dropped. Your code is never stored, except a few lines: the cleaned code lines where a check was proven right or wrong on an app with an Approval Pass (you can turn that off), snippets you choose to send to correct a check, the one line each problem your coding agent finds quotes as its evidence, and the compiler’s errors when a test run’s build fails. `npx appscend facts` prints exactly what a scan sends; `--quick` sends only the most relevant files, `--no-excerpts` facts only.
- Your App Store Connect key and your other keys stay in your Mac's Keychain. Calls to Apple are made from your Mac.
- Fixes are made by your own coding agent, each on its own git branch. Nothing reaches your main branch until you merge it.

## It asks first

Anything that reaches Apple, the App Store or money (submitting, App Store Connect changes, uploads) shows you what it will do and waits for your yes: in your agent's chat, or as a link to approve on AppScend's website. Changes come with Undo where App Store Connect allows it. The test run never spends real money: it cancels Apple's purchase sheet, or buys in a free StoreKit test store on your Mac that never reaches Apple.

## License

MIT: see LICENSE. The AppScend service it connects to is under AppScend's [Terms](https://appscend.ai/terms).
