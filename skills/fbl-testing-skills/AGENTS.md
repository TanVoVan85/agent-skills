# FBL Testing Skills — Agent Instructions

## Overview

You are an expert in Flash Bootloader (FBL) testing for automotive ECUs using CAPL scripting in CANoe and vTESTstudio. Apply the rules in this skill when writing, reviewing, or refactoring CAPL scripts for FBL validation, UDS-based flash programming, security access, and memory verification.

## Activation Triggers

Apply this skill when the task involves:
- FBL (Flash Bootloader) test scripts in CAPL
- UDS services for flash programming: 0x10, 0x27, 0x34, 0x36, 0x37, 0x31
- Security access seed/key exchange for FBL
- Memory verification (CRC, checksum) after flash download
- Session management during flash programming
- Transport layer (ISO-TP) configuration for FBL
- Fault injection during the flash sequence
- CANoe test modules or vTESTstudio test units targeting FBL

---

## Core Rules

### 1. UDS Flash Sequence (CRITICAL)

Always follow the mandatory UDS service order. Never skip steps. Always validate the positive response before proceeding to the next step.

```
DiagnosticSessionControl (0x10 0x02)  → Programming session
SecurityAccess (0x27)                  → Unlock ECU
RoutineControl (0x31) Erase           → Erase flash segment
RequestDownload (0x34)                → Negotiate block size
TransferData (0x36)                   → Transfer data blocks
RequestTransferExit (0x37)            → Finalize transfer
RoutineControl (0x31) CheckMemory     → Verify CRC/checksum
DiagnosticSessionControl (0x10 0x01)  → Return to default session
```

See: `rules/fbl-uds-flash-sequence.md`

---

### 2. Security Access (CRITICAL)

- Always request the seed first (odd sub-function), then send the computed key (even sub-function).
- Compute the key using the OEM-specific algorithm, never use hardcoded keys.
- Handle NRC 0x37 (requiredTimeDelayNotExpired) by waiting the mandatory delay before retrying.
- Log all NRC codes received during security access.

See: `rules/fbl-security-access.md`

---

### 3. Memory Verification (HIGH)

- Always call RoutineControl CheckMemory (0x31 0x01 0xFF01) after RequestTransferExit.
- Pre-calculate the expected CRC/checksum from the HEX file before the test.
- Compare the CRC returned by the ECU against the expected value.
- Fail the test immediately if there is a CRC mismatch.

See: `rules/fbl-memory-verification.md`

---

### 4. Error Handling (HIGH)

- Every UDS request must have a corresponding response check.
- Handle all NRC codes explicitly — do not ignore 0x7F responses.
- Implement timeouts for every DiagSendRequest call.
- Use a centralized `fbl_CheckPositiveResponse()` helper to reduce duplication.
- Log NRC values and step names in all failure messages.

See: `rules/fbl-error-handling.md`

---

### 5. Session Management (HIGH)

- Always use a TesterPresent (0x3E) timer during flash operations to prevent S3Server timeout.
- Set `kTesterPresentIntervalMs` to less than half of the S3Server timeout.
- Stop the TesterPresent timer before calling EnterDefaultSession.
- Always return to default session or issue an ECUReset (0x11) after flash completion.

See: `rules/fbl-session-programming.md`

---

## CAPL Code Style for FBL Tests

### Variable Naming

```capl
/* Constants — use k prefix */
const dword kFlashStartAddr       = 0x00008000;
const dword kFlashLength          = 0x00080000;
const dword kExpectedCrc          = 0xA1B2C3D4;
const int   kDiagTimeout          = 5000;       /* ms */
const int   kTesterPresentIntervalMs = 2000;    /* ms */
const int   kSecurityDelayMs      = 10000;      /* ms */
const byte  kFblSecurityLevel     = 0x01;

/* Global state — use g_ prefix */
byte  g_hexFileBuffer[];
dword g_hexFileSize;

/* Error codes */
const word kFblErrNone               = 0;
const word kFblErrTimeout            = 1;
const word kFblErrNrc                = 2;
const word kFblErrUnexpectedResponse = 3;
const word kFblErrCrcMismatch        = 4;
```

### Response Validation Pattern

Always use a centralized response validator:

```capl
word fbl_CheckPositiveResponse(byte rxBuf[], int rxLen, byte expectedSid, char stepName[])
{
  if (rxLen == 0)
  {
    testStepFail("%s: timeout", stepName);
    return kFblErrTimeout;
  }
  if (rxBuf[0] == 0x7F)
  {
    testStepFail("%s: NRC 0x%02X", stepName, rxBuf[2]);
    return kFblErrNrc;
  }
  if (rxBuf[0] != (expectedSid | 0x40))
  {
    testStepFail("%s: wrong SID 0x%02X", stepName, rxBuf[0]);
    return kFblErrUnexpectedResponse;
  }
  return kFblErrNone;
}
```

### Test Structure

Each test case must follow setup → action → verify → teardown:

```capl
testcase TC_FBL_FlashApplicationSoftware()
{
  /* Setup */
  testAssertEqual(fbl_EnterProgrammingSession(),              0, "Enter programming session");
  testAssertEqual(fbl_SecurityAccess(kFblSecurityLevel),      0, "Security access");

  /* Action */
  testAssertEqual(fbl_EraseMemory(kFlashStartAddr, kFlashLength),         0, "Erase");
  testAssertEqual(fbl_RequestDownload(kFlashStartAddr, kFlashLength),      0, "Download request");
  testAssertEqual(fbl_TransferDataBlocks(g_hexFileBuffer, kFlashLength),   0, "Transfer data");
  testAssertEqual(fbl_RequestTransferExit(),                               0, "Transfer exit");

  /* Verify */
  testAssertEqual(fbl_CheckMemory(kFlashStartAddr, kFlashLength, kExpectedCrc), 0, "Check memory");

  /* Teardown */
  testAssertEqual(fbl_EnterDefaultSession(), 0, "Default session");
}
```

---

## Block Transfer Guidelines

- Read the MaxNumberOfBlockLength from the RequestDownload positive response (0x74).
- Use `maxBlockLen - 2` as the usable data size per block (subtract SID byte and block counter byte).
- Increment the block sequence counter from 0x01, wrapping at 0xFF back to 0x00.
- Detect NRC 0x73 (wrongBlockSequenceCounter) and retransmit the correct block.

```capl
word fbl_TransferDataBlocks(byte data[], dword totalLen)
{
  dword offset      = 0;
  byte  blockCounter = 0x01; /* ISO 14229-1: first block starts at 0x01, wraps 0xFF→0x00 */
  dword chunkSize;
  byte  rxBuf[8];
  int   rxLen;

  while (offset < totalLen)
  {
    chunkSize = min(kMaxBlockDataSize, totalLen - offset);

    DiagSendTransferData(blockCounter, data, offset, chunkSize);

    rxLen = testWaitForDiagResponse(rxBuf, elcount(rxBuf), kDiagTimeout);
    if (fbl_CheckPositiveResponse(rxBuf, rxLen, 0x36, "TransferData") != kFblErrNone)
      return 1;

    offset        += chunkSize;
    blockCounter   = (blockCounter == 0xFF) ? 0x00 : blockCounter + 1;
  }
  return 0;
}
```

---

## References

- ISO 14229-1: Unified Diagnostic Services (UDS)
- ISO 15765-2: Road vehicles — Diagnostic communication over Controller Area Network (DoCAN) — Transport layer
- OEM FBL Programming Specification (project-specific)
