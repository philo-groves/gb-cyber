# gb-cyber

**Grok Build Cyber Skills** — A cohesive suite of aggressive, red-team oriented skills for authorized vulnerability research and bug bounty work.

These skills are designed to work together as an offensive toolkit, optimized for finding real, high-severity issues (especially critical and key-compromise class) rather than producing conservative audit reports.

## Philosophy

This plugin takes a deliberate **attacker mindset**:

- Generate and pursue attack hypotheses aggressively
- Log weak but interesting signals instead of prematurely de-escalating
- Focus on exploit chains and impact multiplication
- Produce proof packets and reports that are close to submission-ready
- Prioritize speed and real findings over excessive caution

The skills are intentionally less "defensive auditor" and more "red team operator."

## Included Skills

| Skill                         | Purpose |
|-------------------------------|---------|
| `code-vulnerability-review`   | Aggressive source code auditing with an offensive lens |
| `finding-tracker`             | Fast, offensive lead and finding management |
| `triage-verifier`             | High bar final proof gate — produces near-submission-quality PoCs |
| `exploit-chain-analysis`      | Actively composes findings into higher-impact chains |
| `binary-reversing`            | Bug-focused static reversing (not academic) |
| `binary-debugging`            | Offensive crash triage and exploitability analysis |
| `web-app-security-inspection` | Hypothesis-driven web/API testing |
| `cve-research`                | Variant hunting and attack surface prioritization using public intel |
| `report-writer`               | Turns strong proofed findings into high-quality bounty submissions |

## Recommended Workflow

1. Use `code-vulnerability-review`, `web-app-security-inspection`, or `binary-reversing` to generate leads
2. Log aggressively in `finding-tracker`
3. Develop chains with `exploit-chain-analysis`
4. Verify with `triage-verifier` (aiming for high-quality, realistic PoCs)
5. Write the report with `report-writer`

These skills work especially well when paired with long-running `/goal` loops.

## Installation

### As a Project Plugin (Recommended)
Clone or copy this directory into your project's `.grok/plugins/` folder:

```bash
git clone <repo-url> .grok/plugins/gb-cyber
```

Then reload plugins:
```
/plugins reload
```

### As a User Plugin
Copy or symlink the `gb-cyber` folder into `~/.grok/plugins/`:

```bash
ln -s /path/to/gb-cyber ~/.grok/plugins/gb-cyber
```

## Usage

After installation, the skills will be available automatically. You can also force a reload with:

```
/plugins reload
```

## Notes

- This plugin was built for Grok Build and is optimized for long-running autonomous research.
- The `triage-verifier` skill has been raised to expect **submission-quality** proof packets.
- `triage-theater` and `fuzz-harness-builder` are intentionally excluded (harness building is already strong in modern models, and theater is optional polish).

---

**Right > Fast.** These skills exist to help you actually find and prove serious issues on authorized targets.