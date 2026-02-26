---
title: Programming Session Management
impact: HIGH
impactDescription: Failing to properly enter the programming session, maintain it with TesterPresent, or return to the default session after flashing can leave the ECU unresponsive or locked in an unintended state.
tags: fbl-session, uds, iso14229, programming-session, tester-present
---

## Programming Session Management

The ECU must be in the programming session (0x10 0x02) for all FBL services to be available. The tester must send TesterPresent (0x3E) at regular intervals to prevent the ECU from timing out back to the default session during long flash operations. After flashing, the ECU must be returned to the default session (0x10 0x01) or reset (0x11).

**Incorrect (no TesterPresent during flash, no session exit):**

```capl
testcase TC_Flash()
{
  DiagSendRequest(0x10, 0x02); /* enter programming session */
  testWaitForTimeout(100);

  /* Long flash operation — ECU times out and exits programming session */
  fbl_TransferDataBlocks(g_data, kFlashLength); /* may take 30+ seconds */

  /* No return to default session, no ECU reset */
}
```

**Correct (TesterPresent timer active during flash, clean session exit):**

```capl
variables
{
  msTimer g_testerPresentTimer;
  int     g_testerPresentActive = 0;
}

on timer g_testerPresentTimer
{
  if (g_testerPresentActive)
  {
    /* suppressPosRspMsgIndicationBit = 0x80 avoids flooding the log */
    DiagSendRequest(0x3E, 0x80);
    setTimer(g_testerPresentTimer, kTesterPresentIntervalMs);
  }
}

void fbl_StartTesterPresent()
{
  g_testerPresentActive = 1;
  setTimer(g_testerPresentTimer, kTesterPresentIntervalMs);
}

void fbl_StopTesterPresent()
{
  g_testerPresentActive = 0;
  cancelTimer(g_testerPresentTimer);
}

word fbl_EnterProgrammingSession()
{
  byte rxBuf[8];
  int  rxLen;

  DiagSendRequest(0x10, 0x02);
  rxLen = testWaitForDiagResponse(rxBuf, elcount(rxBuf), kDiagTimeout);

  if (fbl_CheckPositiveResponse(rxBuf, rxLen, 0x10, "EnterProgrammingSession") != 0)
    return 1;

  fbl_StartTesterPresent(); /* keep session alive during flashing */
  return 0;
}

word fbl_EnterDefaultSession()
{
  byte rxBuf[8];
  int  rxLen;

  fbl_StopTesterPresent();

  DiagSendRequest(0x10, 0x01);
  rxLen = testWaitForDiagResponse(rxBuf, elcount(rxBuf), kDiagTimeout);

  return fbl_CheckPositiveResponse(rxBuf, rxLen, 0x10, "EnterDefaultSession");
}

testcase TC_Flash()
{
  testAssertEqual(fbl_EnterProgrammingSession(), 0, "Enter programming session");
  testAssertEqual(fbl_SecurityAccess(kFblSecurityLevel), 0, "Security access");
  testAssertEqual(fbl_EraseMemory(kFlashStartAddr, kFlashLength), 0, "Erase memory");
  testAssertEqual(fbl_RequestDownload(kFlashStartAddr, kFlashLength), 0, "Request download");
  testAssertEqual(fbl_TransferDataBlocks(g_data, kFlashLength), 0, "Transfer data");
  testAssertEqual(fbl_RequestTransferExit(), 0, "Transfer exit");
  testAssertEqual(fbl_CheckMemory(kFlashStartAddr, kFlashLength, kExpectedCrc), 0, "Check memory");
  testAssertEqual(fbl_EnterDefaultSession(), 0, "Return to default session");
}
```

Set `kTesterPresentIntervalMs` to less than half of the S3Server timeout value (typically < 2500 ms for a 5000 ms S3Server). Confirm the value with the OEM FBL specification.

Reference: ISO 14229-1 Section 10 (DiagnosticSessionControl 0x10), Section 21 (TesterPresent 0x3E), timing parameter S3Server
