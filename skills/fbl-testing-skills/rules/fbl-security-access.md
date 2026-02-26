---
title: Security Access Seed/Key Exchange
impact: HIGH
impactDescription: Incorrect security access implementation causes permanent ECU lockout after the maximum failed attempt count is reached, blocking all subsequent FBL tests.
tags: fbl-security, uds, iso14229, security-access, seed-key
---

## Security Access Seed/Key Exchange

Security access (UDS service 0x27) must follow a strict request/response protocol. The tester requests a seed, computes the key using the correct algorithm, and sends it back. Failed attempts must be counted and the mandatory delay timer must be respected to avoid permanent ECU lockout.

**Incorrect (hardcoded key without reading the seed, no lockout protection):**

```capl
word fbl_SecurityAccess(byte level)
{
  /* Sends a hardcoded key — ignores the seed returned by ECU */
  DiagSendRequest(0x27, level + 1, 0xDE, 0xAD, 0xBE, 0xEF);
  testWaitForTimeout(500);
  return 0; /* always assumes success */
}
```

**Correct (read seed, compute key, handle NRC 0x37 delay timer):**

```capl
word fbl_SecurityAccess(byte level)
{
  byte  rxBuf[8];
  dword seed;
  dword key;
  word  nrc;

  /* Send seed request (odd sub-function = request seed) */
  DiagSendRequest(0x27, level);
  if (testWaitForDiagResponse(rxBuf, elcount(rxBuf), kDiagTimeout) != 1)
  {
    testStepFail("SecurityAccess: no response to seed request");
    return 1;
  }

  /* Check for NRC 0x37 (requiredTimeDelayNotExpired) */
  if (rxBuf[0] == 0x7F && rxBuf[2] == 0x37)
  {
    testStep("SecurityAccess: delay timer active — waiting %d ms", kSecurityDelayMs);
    testWaitForTimeout(kSecurityDelayMs);
    /* Retry seed request */
    DiagSendRequest(0x27, level);
    if (testWaitForDiagResponse(rxBuf, elcount(rxBuf), kDiagTimeout) != 1)
    {
      testStepFail("SecurityAccess: no response after delay");
      return 1;
    }
  }

  /* Positive response: service ID 0x67, seed bytes follow */
  if (rxBuf[0] != 0x67 || rxBuf[1] != level)
  {
    testStepFail("SecurityAccess: unexpected seed response 0x%02X", rxBuf[0]);
    return 1;
  }

  seed = ((dword)rxBuf[2] << 24) | ((dword)rxBuf[3] << 16)
       | ((dword)rxBuf[4] << 8)  |  (dword)rxBuf[5];

  /* Compute key using OEM-specific algorithm */
  key = fbl_ComputeKey(seed, level);

  /* Send key (even sub-function = send key) */
  DiagSendRequest(0x27, level + 1,
                  (byte)(key >> 24), (byte)(key >> 16),
                  (byte)(key >>  8), (byte)(key));

  if (testWaitForDiagResponse(rxBuf, elcount(rxBuf), kDiagTimeout) != 1)
  {
    testStepFail("SecurityAccess: no response to key");
    return 1;
  }

  if (rxBuf[0] != 0x67 || rxBuf[1] != (level + 1))
  {
    nrc = (rxBuf[0] == 0x7F) ? rxBuf[2] : 0xFF;
    testStepFail("SecurityAccess: key rejected, NRC=0x%02X", nrc);
    return 1;
  }

  return 0; /* success */
}
```

The key computation function `fbl_ComputeKey()` must be implemented according to the OEM seed/key algorithm specification and kept in a separate, version-controlled CAPL include file.

Reference: ISO 14229-1 Section 14 (SecurityAccess service 0x27), NRC 0x35 (invalidKey), NRC 0x36 (exceededNumberOfAttempts), NRC 0x37 (requiredTimeDelayNotExpired)
