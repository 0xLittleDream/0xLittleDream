# Hi, I'm Abhinav Kumar

I build [EmberTail](https://github.com/0xLittleDream/embertail) to test how AI agents handle money. I focus on payment reliability, spending limits and security in AI infrastructure.

**If a payment goes through but the reply never arrives, will the agent pay twice?** I simulate the lost reply and check the ledger for a second payment.

## Selected contributions

| Project | My work |
| --- | --- |
| **ClawRouter security** | I reported [a wallet key exposure](https://github.com/BlockRunAI/ClawRouter/releases/tag/v0.12.312) and an [installer issue](https://github.com/BlockRunAI/ClawRouter/pull/575). Both fixes reference [GHSA-27x5-82hg-xwr6](https://github.com/BlockRunAI/ClawRouter/security/advisories/GHSA-27x5-82hg-xwr6). |
| **OmniRoute** | I [co-authored a budget fix](https://github.com/cheaper-inference/OmniRoute/commit/1085d959f8beefb6c0fffc6742c9143b36be8392) for metered models whose usage was counted as free when pricing data was missing. |
| **Franklin** | Our [EmberTail audits](https://github.com/BlockRunAI/Franklin/blob/main/ACKNOWLEDGMENTS.md) identified duplicate payments and invoices marked unpaid while settlement was still uncertain. BlockRun [shipped fixes](https://github.com/BlockRunAI/Franklin/releases/tag/v3.49.9) and documented the results of our retests. |
| **ClawRouter spending limits** | At EmberTail, we showed that concurrent requests could exceed a shared cap. After [BlockRun's fix](https://github.com/BlockRunAI/ClawRouter/pull/440), the same three requests produced one payment and two rejections. |

I also proposed [a Python receipt-handling fix for Coinbase AgentKit](https://github.com/coinbase/agentkit/pull/1597) and [documentation changes for Apache APISIX](https://github.com/apache/apisix/pull/14097).

## EmberTail Money Check

[Money Check](https://github.com/0xLittleDream/embertail) runs **57 payment scenarios** against **14 rules** on a simulated ledger. It compares the agent's claims with the actual ledger entries and saves a record you can replay. It runs locally or in GitHub Actions.

I report security findings privately, retest fixes and [publish corrections](https://github.com/0xLittleDream/embertail/blob/main/ERRATA.md). For example, [Franklin's release notes](https://github.com/BlockRunAI/Franklin/releases/tag/v3.49.10) show how we traced a false positive to our own test harness.

[Try Money Check](https://github.com/0xLittleDream/embertail#two-minutes-to-a-verdict) · [Scenarios](https://github.com/0xLittleDream/embertail/blob/main/docs/scenarios.md) · [Public findings](https://github.com/0xLittleDream/embertail/blob/main/FINDINGS.md) · [Source-available licence](https://github.com/0xLittleDream/embertail/blob/main/LICENSE.md)

## Other things I've built

- **[Smart Bell System](https://github.com/0xLittleDream/Smart-Bell-Sys)** runs a school bell schedule offline on an ESP32, with a Wi-Fi timetable editor and an OLED display.
- **[PWEnhancer](https://github.com/0xLittleDream/PWEnhancer)** is a Chrome extension that skips pauses in lectures, tracks study time and estimates how much time is left at your playback speed.
