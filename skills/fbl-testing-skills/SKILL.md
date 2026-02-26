---
name: fbl-testing-skills
description: CAPL best practices for Flash Bootloader (FBL) testing in automotive ECUs. This skill should be used when writing, reviewing, or refactoring CAPL scripts for FBL validation, flash programming sequences, UDS-based flashing, security access, and memory verification. Triggers on tasks involving bootloader reprogramming, UDS services (0x10, 0x27, 0x34, 0x36, 0x37, 0x31), CAPL test automation for FBL, CANoe/vTESTstudio FBL test suites, CRC/checksum verification, or fault injection during flashing.
license: MIT
metadata:
  author: automotive-embedded-engineering
  version: "1.0.0"
---

# Flash Bootloader (FBL) Testing — CAPL Best Practices

Comprehensive CAPL coding guidelines for FBL testing in automotive ECU development. Contains rules across key categories: UDS flash sequences, security access, memory verification, error handling, and programming session management. Aligned with ISO 14229 (UDS), ISO 15765-2 (CAN Transport Layer), and OEM-specific FBL requirements.

## When to Apply

Reference these guidelines when:
- Writing CAPL scripts to test ECU flash programming via UDS services
- Implementing security access (0x27) for FBL test automation
- Verifying memory content after flash download (CRC, checksum)
- Handling transport layer errors (NRC, timeout, wrong sequence counter)
- Transitioning ECU between programming and default diagnostic sessions
- Testing boot mode triggering (hardware pin, software request)
- Validating FBL pre- and post-conditions (voltage, communication, valid app)
- Implementing fault injection during the flash programming sequence

## Rule Categories

| Priority | Category | Impact | Prefix |
|----------|----------|--------|--------|
| 1 | UDS Flash Sequence | CRITICAL | `fbl-uds-` |
| 2 | Security Access | CRITICAL | `fbl-security-` |
| 3 | Memory Verification | HIGH | `fbl-memory-` |
| 4 | Error Handling | HIGH | `fbl-error-` |
| 5 | Programming Session Management | HIGH | `fbl-session-` |
| 6 | Transport Layer | HIGH | `fbl-tp-` |
| 7 | Fault Injection | MEDIUM | `fbl-fault-` |
| 8 | Reporting & Verdict | MEDIUM | `fbl-report-` |

## Quick Reference

### 1. UDS Flash Sequence (CRITICAL)
- `fbl-uds-flash-sequence` — Follow correct UDS service order for flash download
- `fbl-uds-request-download` — Use RequestDownload (0x34) with correct parameters
- `fbl-uds-transfer-data` — Chunk TransferData (0x36) correctly per block size
- `fbl-uds-transfer-exit` — Always send RequestTransferExit (0x37) after data transfer
- `fbl-uds-erase-routine` — Erase memory with RoutineControl (0x31) before download

### 2. Security Access (CRITICAL)
- `fbl-security-access` — Implement security access seed/key exchange (0x27) correctly
- `fbl-security-seed-handling` — Handle seed request and key computation safely
- `fbl-security-delay-timer` — Respect security access delay timer after failed attempts

### 3. Memory Verification (HIGH)
- `fbl-memory-verification` — Verify flashed memory with CheckMemory routine (0x31)
- `fbl-memory-crc-check` — Validate CRC/checksum after flash download
- `fbl-memory-address-length` — Validate address and length parameters in CAPL

### 4. Error Handling (HIGH)
- `fbl-error-handling` — Handle all NRC responses and timeout conditions
- `fbl-error-nrc-recovery` — Implement NRC-specific recovery strategies
- `fbl-error-timeout-retry` — Use configurable retry logic with back-off

### 5. Programming Session Management (HIGH)
- `fbl-session-programming` — Transition to programming session (0x10 0x02) correctly
- `fbl-session-tester-present` — Maintain session with TesterPresent (0x3E) during flash
- `fbl-session-default-recovery` — Return to default session after flash completion

## How to Use

Read individual rule files for detailed explanations and CAPL code examples:

```
rules/fbl-uds-flash-sequence.md
rules/fbl-security-access.md
rules/fbl-memory-verification.md
```

Each rule file contains:
- Brief explanation of why it matters in FBL testing
- Incorrect CAPL code example with explanation
- Correct CAPL code example with explanation
- Relevant standard references (ISO 14229, ISO 15765-2)

## Full Compiled Document

For the complete guide with all rules expanded: `AGENTS.md`
