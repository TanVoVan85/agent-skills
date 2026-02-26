# Flash Bootloader (FBL) Testing Skills — Agent Skill

**Version:** 1.0.0 | **License:** MIT

A comprehensive agent skill for AI-assisted development of CAPL test scripts targeting Flash Bootloader (FBL) validation on automotive ECUs. Provides coding rules, test patterns, and diagnostic workflows aligned with ISO 14229 (UDS), ISO 15765-2 (ISO-TP), and OEM-specific FBL programming requirements.

## Folder Structure

```
fbl-testing-skills/
├── SKILL.md              # Skill entry point — read by AI agents on activation
├── AGENTS.md             # Detailed agent instructions (coding rules, patterns, workflow)
├── README.md             # This file — project overview and contributing guide
└── rules/                # Individual rule files (one rule per file)
    ├── _template.md      # Template for creating new rules
    ├── fbl-uds-*.md      # UDS flash sequence rules
    ├── fbl-security-*.md # Security access rules
    ├── fbl-memory-*.md   # Memory verification rules
    ├── fbl-error-*.md    # Error handling and NRC rules
    ├── fbl-session-*.md  # Programming session management rules
    ├── fbl-tp-*.md       # Transport layer (ISO-TP) rules
    ├── fbl-fault-*.md    # Fault injection rules
    └── fbl-report-*.md   # Reporting and verdict rules
```

## Rule Naming Convention

Each rule file follows the pattern: **`prefix-description.md`**

| Prefix | Domain |
|--------|--------|
| `fbl-uds-` | UDS flash download service sequence |
| `fbl-security-` | Security access seed/key handling |
| `fbl-memory-` | Memory verification (CRC, address, length) |
| `fbl-error-` | NRC response handling, timeouts, retries |
| `fbl-session-` | Programming/default session transitions |
| `fbl-tp-` | ISO-TP transport layer configuration |
| `fbl-fault-` | Fault injection during flash programming |
| `fbl-report-` | Test verdict and reporting patterns |

## How to Use This Skill

### For AI Agents

1. Read `SKILL.md` to understand the skill scope and activation triggers
2. Follow `AGENTS.md` for detailed coding rules and patterns during CAPL code generation
3. Reference individual `rules/*.md` files for specific rule details and code examples

### For Human Developers

1. Browse `rules/` to find rules relevant to your current FBL test task
2. Each rule file contains:
   - **Frontmatter** with impact level and tags for quick filtering
   - **Incorrect** CAPL code example showing the anti-pattern
   - **Correct** CAPL code example showing the recommended approach
   - **Reference** to the relevant standard clause

## Standards Covered

| Standard | Scope |
|----------|-------|
| **ISO 14229 (UDS)** | Unified Diagnostic Services — diagnostic and flashing services |
| **ISO 15765-2 (ISO-TP)** | Transport layer over CAN for multi-frame diagnostic messages |
| **ISO 26262** | Functional safety requirements influencing bootloader design |
| **OEM FBL Specs** | OEM-specific extensions for erase, download, and check routines |

## Contributing

### Adding a New Rule

1. Copy `rules/_template.md` to `rules/prefix-description.md`
2. Fill in the frontmatter:
   ```yaml
   ---
   title: Descriptive Rule Title
   impact: HIGH | MEDIUM | LOW
   impactDescription: One sentence explaining why this rule matters for FBL testing
   tags: fbl-prefix, keyword1, keyword2, relevant-standard
   ---
   ```
3. Write the rule explanation, keeping it concise
4. Include **Incorrect** and **Correct** CAPL code examples (both are mandatory)
5. Add a `Reference:` line citing the relevant standard clause
6. Use the appropriate filename prefix from the naming convention table

## License

MIT License. See individual standard references for their respective terms.
