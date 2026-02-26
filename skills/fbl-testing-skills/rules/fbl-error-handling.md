---
title: NRC Response Handling and Timeout Recovery
impact: HIGH
impactDescription: Ignoring Negative Response Codes (NRCs) or timeouts during FBL testing causes false-positive test results and leaves the ECU in an undefined programming state.
tags: fbl-error, uds, iso14229, nrc, timeout, retry
---

## NRC Response Handling and Timeout Recovery

Every UDS request sent during FBL testing can result in a Negative Response (0x7F). Each NRC has a specific meaning and requires a different recovery strategy. Timeouts must also be handled explicitly — a missing response is not a pass. Always log the NRC value to aid in root-cause analysis.

Common FBL NRC codes:
| NRC | Name | Recovery |
|-----|------|----------|
| 0x10 | generalReject | Abort test, log ECU state |
| 0x22 | conditionsNotCorrect | Check pre-conditions (session, voltage) |
| 0x24 | requestSequenceError | Verify service call order |
| 0x25 | noResponseFromSubnetComponent | Check CAN/transport layer |
| 0x31 | requestOutOfRange | Validate address/length parameters |
| 0x33 | securityAccessDenied | Re-run security access |
| 0x35 | invalidKey | Check seed/key algorithm |
| 0x36 | exceededNumberOfAttempts | Wait for delay timer, then retry |
| 0x37 | requiredTimeDelayNotExpired | Wait `kSecurityDelayMs` before retry |
| 0x70 | uploadDownloadNotAccepted | Check memory region and erase status |
| 0x71 | transferDataSuspended | Re-start download sequence |
| 0x72 | generalProgrammingFailure | Log and abort — hardware issue |
| 0x73 | wrongBlockSequenceCounter | Correct block counter, retry block |

**Incorrect (ignores NRC and continues regardless):**

```capl
void fbl_SendAndIgnore(byte request[], int len)
{
  DiagSendRequest(request, len);
  testWaitForTimeout(200); /* ignores whether response was positive or negative */
}
```

**Correct (centralized response checker with NRC logging and recovery hints):**

```capl
word fbl_CheckPositiveResponse(byte rxBuf[], int rxLen, byte expectedSid, char stepName[])
{
  if (rxLen == 0)
  {
    testStepFail("%s: timeout — no response received", stepName);
    return kFblErrTimeout;
  }

  if (rxBuf[0] == 0x7F)
  {
    /* Negative response frame: [0x7F, requestedSID, NRC] */
    testStepFail("%s: NRC 0x%02X received for SID 0x%02X",
                 stepName, rxBuf[2], rxBuf[1]);
    return rxBuf[2]; /* return NRC as error code */
  }

  if (rxBuf[0] != (expectedSid | 0x40))
  {
    testStepFail("%s: unexpected response SID 0x%02X (expected 0x%02X)",
                 stepName, rxBuf[0], expectedSid | 0x40);
    return kFblErrUnexpectedResponse;
  }

  return kFblErrNone; /* positive response */
}

/* Usage in a flash step */
word fbl_RequestTransferExit()
{
  byte rxBuf[8];
  int  rxLen;
  word result;

  DiagSendRequest(0x37);
  rxLen  = testWaitForDiagResponse(rxBuf, elcount(rxBuf), kDiagTimeout);
  result = fbl_CheckPositiveResponse(rxBuf, rxLen, 0x37, "RequestTransferExit");

  if (result == kFblErrNone)
    testStep("RequestTransferExit: OK");

  return result;
}
```

Define NRC constants and error codes in a shared CAPL include file to ensure consistent handling across all test cases.

Reference: ISO 14229-1 Annex A (Negative Response Codes), Section 7.5 (timing parameters P2 and P2*)
