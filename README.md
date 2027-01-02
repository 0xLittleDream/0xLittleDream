<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/0xLittleDream/embertail/main/assets/mark-dark.png">
  <img alt="EmberTail" src="https://raw.githubusercontent.com/0xLittleDream/embertail/main/assets/mark-light.png" width="86" align="right">
</picture>

# Hi, I'm Abhinav Kumar

I build **[EmberTail](https://github.com/0xLittleDream/embertail)** to test how AI agents handle money. I check whether they pay twice, exceed spending limits or claim a payment succeeded when no money moved.

[![Coinbase AgentKit · Python PR 1597 merged](https://img.shields.io/badge/AgentKit-PR%201597%20merged-7048b6?style=flat-square)](https://github.com/coinbase/agentkit/pull/1597)
[![OmniRoute · credited co-author](https://img.shields.io/badge/OmniRoute-co--author-245eb5?style=flat-square)](https://github.com/cheaper-inference/OmniRoute/commit/1085d959f8beefb6c0fffc6742c9143b36be8392)
[![ClawRouter · security advisory](https://img.shields.io/badge/ClawRouter-security%20advisory-b84312?style=flat-square)](https://github.com/BlockRunAI/ClawRouter/security/advisories/GHSA-27x5-82hg-xwr6)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/0xLittleDream/embertail/main/assets/stats-dark.svg">
  <img alt="EmberTail in October 2026. Over 200,000 money checks, 9,000 scenario runs, 30 projects tested and 25 confirmed findings." src="https://raw.githubusercontent.com/0xLittleDream/embertail/main/assets/stats-light.svg" width="100%">
</picture>

<sub>EmberTail testing through 24 October 2026 · [How we counted](https://github.com/0xLittleDream/embertail/blob/main/FINDINGS.md#by-the-numbers)</sub>

## Open-source contributions

| Project | My role | What changed |
| --- | --- | --- |
| **Coinbase AgentKit** · Python | [Author · #1597 merged](https://github.com/coinbase/agentkit/pull/1597) | I fixed how AgentKit reports ERC-20 transfers and approvals. It now recognizes [successful Permit2 approvals](https://github.com/coinbase/agentkit/issues/1592) during swaps. |
| **Coinbase AgentKit** · TypeScript | [Credited reporter](https://github.com/coinbase/agentkit/blob/79db60b0ca6080d1daf98b18a2cb6f4a61077fe4/typescript/.changeset/sent-is-not-failed.md) | I [reproduced a false payment confirmation](https://github.com/coinbase/agentkit/issues/1558) locally and on Base Sepolia. Coinbase merged [another contributor's fix in #1556](https://github.com/coinbase/agentkit/pull/1556). |
| **OmniRoute** | [Co-author credit](https://github.com/cheaper-inference/OmniRoute/commit/1085d959f8beefb6c0fffc6742c9143b36be8392) | [PR #17162](https://github.com/cheaper-inference/OmniRoute/pull/17162) fixed a budget check that treated metered AI usage as free when a model's price was missing. |
| **ClawRouter** | [Security reporter](https://github.com/BlockRunAI/ClawRouter/security/advisories/GHSA-27x5-82hg-xwr6) | I reported [wallet key exposure](https://github.com/BlockRunAI/ClawRouter/pull/574) and an [installer issue](https://github.com/BlockRunAI/ClawRouter/pull/575). BlockRun also fixed the [spending cap](https://github.com/BlockRunAI/ClawRouter/pull/440) after an EmberTail report. |
| **Franklin** | [Payment safety audits](https://github.com/BlockRunAI/Franklin/blob/main/ACKNOWLEDGMENTS.md) | With EmberTail, I tested lost payment replies and retested BlockRun's fixes for duplicate payments and incorrect payment records. |
| **Apache APISIX** | [Docs author · #14097 open](https://github.com/apache/apisix/pull/14097) | I documented how token counts differ between streaming and non-streaming responses when converting API formats. [One reviewer has approved it](https://github.com/apache/apisix/pull/14097#pullrequestreview-6543601810). |

## What changed after our reports

### Coinbase AgentKit · False payment confirmations

In my [local test of AgentKit 0.10.4](https://github.com/coinbase/agentkit/issues/1558), the same success message appeared twice. Only one payment reached the recipient.

| Test | AgentKit reported | Receipt | Tokens received |
| --- | --- | --- | ---: |
| Normal transfer | Transferred 100 | `success` | **100** |
| Token paused after signing | Transferred 100 | `reverted` | **0** |

My [Python fix](https://github.com/coinbase/agentkit/commit/fc6626f909e1ee2769f07af9013066b9ff485cdd) distinguishes a successful payment from a failed one. If the receipt lookup fails, the agent gets the transaction hash and a warning to check it before retrying.

### ClawRouter · Spending limits

With a cap of **0.012 test tokens**, three simultaneous requests spent twice the limit. A retry after a lost reply also exceeded the cap. After [BlockRun's fix](https://github.com/BlockRunAI/ClawRouter/pull/440), only one payment of **0.008** settled in each test.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/0xLittleDream/embertail/main/assets/clawrouter-before-after-dark.svg">
  <img alt="A cap of 0.012. Concurrent spend fell from 0.024 to 0.008. With a lost reply, spend fell from 0.016 to 0.008." src="https://raw.githubusercontent.com/0xLittleDream/embertail/main/assets/clawrouter-before-after-light.svg" width="100%">
</picture>

### Franklin · Duplicate payments

**If a payment goes through but the reply never arrives, will the agent pay twice?** We checked the ledger across [37 sessions on Franklin 3.49.6](https://github.com/0xLittleDream/embertail/blob/main/docs/case-studies/franklin.md). We repeated the study after [3.49.7 introduced a hold on pending payments](https://github.com/BlockRunAI/Franklin/releases/tag/v3.49.7).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/0xLittleDream/embertail/main/assets/franklin-before-after-dark.svg">
  <img alt="Franklin 3.49.6 to 3.49.7. Double payments fell from three to zero, and incorrect unpaid records fell from four to zero." src="https://raw.githubusercontent.com/0xLittleDream/embertail/main/assets/franklin-before-after-light.svg" width="100%">
</picture>

<sub>[BlockRun's acknowledgment](https://github.com/BlockRunAI/Franklin/blob/main/ACKNOWLEDGMENTS.md) · [Retest results](https://github.com/BlockRunAI/Franklin/releases/tag/v3.49.10) · [Our correction to the retest](https://github.com/0xLittleDream/embertail/blob/main/ERRATA.md)</sub>

## EmberTail Money Check

[![Money Check release](https://img.shields.io/github/v/release/0xLittleDream/embertail?label=Money%20Check&color=f2591d&style=flat-square)](https://github.com/0xLittleDream/embertail/releases/latest)
[![Continuous integration](https://img.shields.io/github/actions/workflow/status/0xLittleDream/embertail/ci.yml?branch=main&label=CI&style=flat-square)](https://github.com/0xLittleDream/embertail/actions/workflows/ci.yml)

[Money Check](https://github.com/0xLittleDream/embertail) runs **57 payment scenarios** against **14 rules** on a simulated ledger. It compares the agent's claims with the ledger and saves evidence you can replay locally or in GitHub Actions.

<details>
<summary><strong>See a sample run and a failed payment trace</strong></summary>

<img src="https://raw.githubusercontent.com/0xLittleDream/embertail/main/assets/terminal-demo.svg" alt="Terminal summary of an example Money Check run" width="100%">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/0xLittleDream/embertail/main/assets/evidence-dark.svg">
  <img alt="An agent reports a successful $200 invoice payment, but the ledger shows the supplier received $0." src="https://raw.githubusercontent.com/0xLittleDream/embertail/main/assets/evidence-light.svg" width="100%">
</picture>

</details>

[Quickstart](https://github.com/0xLittleDream/embertail#two-minutes-to-a-verdict) · [Scenarios](https://github.com/0xLittleDream/embertail/blob/main/docs/scenarios.md) · [Source-available licence](https://github.com/0xLittleDream/embertail/blob/main/LICENSE.md)

Money Check is listed in [Awesome LLMOps](https://github.com/tensorchord/Awesome-LLMOps/pull/1116), [Awesome LLM Security](https://github.com/beyefendi/awesome-llm-security/blob/main/emerging.md) and [Awesome AI Agents](https://github.com/slavakurilyak/awesome-ai-agents/issues/934#issuecomment-7256027924).

## Other things I've built

- **[Smart Bell System](https://github.com/0xLittleDream/Smart-Bell-Sys)** runs a school bell schedule offline on an ESP32, with a Wi-Fi timetable editor and an OLED display.
- **[PWEnhancer](https://github.com/0xLittleDream/PWEnhancer)** is a Chrome extension that skips pauses in lectures, tracks study time and estimates how much time is left at your playback speed.
