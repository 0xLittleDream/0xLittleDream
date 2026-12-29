<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/0xLittleDream/embertail/main/assets/mark-dark.png">
  <img alt="EmberTail" src="https://raw.githubusercontent.com/0xLittleDream/embertail/main/assets/mark-light.png" width="86" align="right">
</picture>

# Hi, I'm Abhinav Kumar

I build **[EmberTail](https://github.com/0xLittleDream/embertail)** to test how AI agents handle money. I work on payment reliability, spending limits and security in AI infrastructure.

[![Money Check release](https://img.shields.io/github/v/release/0xLittleDream/embertail?label=Money%20Check&color=f2591d&style=flat-square)](https://github.com/0xLittleDream/embertail/releases/latest)
[![Continuous integration](https://img.shields.io/github/actions/workflow/status/0xLittleDream/embertail/ci.yml?label=CI&style=flat-square)](https://github.com/0xLittleDream/embertail/actions/workflows/ci.yml)
[![ClawRouter security advisory](https://img.shields.io/badge/security-advisory-f2591d?label=ClawRouter&style=flat-square)](https://github.com/BlockRunAI/ClawRouter/security/advisories/GHSA-27x5-82hg-xwr6)
[![Public findings](https://img.shields.io/badge/research-findings-278457?label=Public&style=flat-square)](https://github.com/0xLittleDream/embertail/blob/main/FINDINGS.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/0xLittleDream/embertail/main/assets/stats-dark.svg">
  <img alt="EmberTail in October 2026. Over 200,000 money checks, 9,000 scenario runs, 30 projects tested and 25 confirmed findings." src="https://raw.githubusercontent.com/0xLittleDream/embertail/main/assets/stats-light.svg" width="100%">
</picture>

<sub>EmberTail testing figures, October 2026 · [How we counted](https://github.com/0xLittleDream/embertail/blob/main/FINDINGS.md#by-the-numbers)</sub>

## Security and open source

| Project | Contribution |
| --- | --- |
| **ClawRouter** | I reported a [wallet key exposure](https://github.com/BlockRunAI/ClawRouter/releases/tag/v0.12.312) and an [installer issue](https://github.com/BlockRunAI/ClawRouter/pull/575). Both fixes reference [GHSA-27x5-82hg-xwr6](https://github.com/BlockRunAI/ClawRouter/security/advisories/GHSA-27x5-82hg-xwr6). |
| **OmniRoute** | I [co-authored a fix](https://github.com/cheaper-inference/OmniRoute/commit/1085d959f8beefb6c0fffc6742c9143b36be8392) for a budget check that counted metered usage as free when a price was missing. |
| **Coinbase AgentKit** | I [proposed a Python fix](https://github.com/coinbase/agentkit/pull/1597) so agents can distinguish a successful transfer from one that reverted. |
| **Apache APISIX** | I [proposed documentation changes](https://github.com/apache/apisix/pull/14097) showing how token usage fields differ across AI APIs. |

## What changed after our reports

### ClawRouter · Spending limits

Three simultaneous requests each cost 0.008 test tokens against a shared cap of 0.012. Before [BlockRun's fix](https://github.com/BlockRunAI/ClawRouter/pull/440), all three went through. Afterward, one settled and two were rejected.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/0xLittleDream/embertail/main/assets/clawrouter-before-after-dark.svg">
  <img alt="A cap of 0.012. Concurrent spend fell from 0.024 to 0.008. With a lost reply, spend fell from 0.016 to 0.008." src="https://raw.githubusercontent.com/0xLittleDream/embertail/main/assets/clawrouter-before-after-light.svg" width="100%">
</picture>

### Franklin · Duplicate payments

**If a payment goes through but the reply never arrives, will the agent pay twice?** We simulated lost replies and checked the ledger. After [BlockRun changed how Franklin handles pending payments](https://github.com/BlockRunAI/Franklin/releases/tag/v3.49.7), we reran the audit.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/0xLittleDream/embertail/main/assets/franklin-before-after-dark.svg">
  <img alt="Franklin 3.49.6 to 3.49.7. Double payments fell from three to zero, and incorrect unpaid records fell from four to zero." src="https://raw.githubusercontent.com/0xLittleDream/embertail/main/assets/franklin-before-after-light.svg" width="100%">
</picture>

<sub>[BlockRun's acknowledgment](https://github.com/BlockRunAI/Franklin/blob/main/ACKNOWLEDGMENTS.md) · [Retest results](https://github.com/BlockRunAI/Franklin/releases/tag/v3.49.10) · [Our correction to the retest](https://github.com/0xLittleDream/embertail/blob/main/ERRATA.md)</sub>

## EmberTail Money Check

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

## Other things I've built

- **[Smart Bell System](https://github.com/0xLittleDream/Smart-Bell-Sys)** runs a school bell schedule offline on an ESP32, with a Wi-Fi timetable editor and an OLED display.
- **[PWEnhancer](https://github.com/0xLittleDream/PWEnhancer)** is a Chrome extension that skips pauses in lectures, tracks study time and estimates how much time is left at your playback speed.
