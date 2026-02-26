---
title: Memory Verification After Flash Download
impact: HIGH
impactDescription: Skipping post-flash memory verification leaves corrupted firmware undetected, which can cause ECU malfunction or a non-recoverable bootloader state.
tags: fbl-memory, uds, iso14229, crc, checksum, verification
---

## Memory Verification After Flash Download

After the flash download sequence completes, the FBL must verify the integrity of the written data. This is typically done via a RoutineControl (0x31) CheckMemory request that triggers an on-ECU CRC or checksum calculation over the programmed address range. The CAPL test must validate the positive response and log the verification result.

**Incorrect (no memory verification step after flash):**

```capl
testcase TC_FlashAndVerify()
{
  fbl_EnterProgrammingSession();
  fbl_SecurityAccess(0x01);
  fbl_EraseMemory(kAddr, kLen);
  fbl_RequestDownload(kAddr, kLen);
  fbl_TransferDataBlocks(g_data, kLen);
  fbl_RequestTransferExit();
  /* Missing: no CheckMemory call — corrupt data goes undetected */
  fbl_EnterDefaultSession();
  testPassed("Flash done");
}
```

**Correct (CheckMemory routine with CRC validation):**

```capl
word fbl_CheckMemory(dword startAddr, dword length, dword expectedCrc)
{
  byte rxBuf[16];
  dword actualCrc;

  /*
   * RoutineControl 0x31, startRoutine 0x01,
   * routine ID 0xFF01 (OEM-specific CheckMemory),
   * address and length as parameters
   */
  DiagSendRequest(0x31, 0x01, 0xFF, 0x01,
                  (byte)(startAddr >> 24), (byte)(startAddr >> 16),
                  (byte)(startAddr >>  8), (byte)(startAddr),
                  (byte)(length >> 24),    (byte)(length >> 16),
                  (byte)(length >>  8),    (byte)(length));

  if (testWaitForDiagResponse(rxBuf, elcount(rxBuf), kCheckMemoryTimeoutMs) != 1)
  {
    testStepFail("CheckMemory: no response (timeout %d ms)", kCheckMemoryTimeoutMs);
    return 1;
  }

  /* Positive response: 0x71 0x01 0xFF 0x01 followed by CRC bytes */
  if (rxBuf[0] != 0x71 || rxBuf[1] != 0x01 || rxBuf[2] != 0xFF || rxBuf[3] != 0x01)
  {
    testStepFail("CheckMemory: unexpected response 0x%02X NRC=0x%02X",
                 rxBuf[0], (rxBuf[0] == 0x7F) ? rxBuf[2] : 0x00);
    return 1;
  }

  /* Extract 4-byte CRC returned by ECU */
  actualCrc = ((dword)rxBuf[4] << 24) | ((dword)rxBuf[5] << 16)
            | ((dword)rxBuf[6] <<  8) |  (dword)rxBuf[7];

  if (actualCrc != expectedCrc)
  {
    testStepFail("CheckMemory: CRC mismatch — expected 0x%08X, got 0x%08X",
                 expectedCrc, actualCrc);
    return 1;
  }

  testStep("CheckMemory: CRC OK (0x%08X)", actualCrc);
  return 0;
}
```

The expected CRC value must be pre-calculated from the same HEX file used for the download and passed as a test parameter. Use a separate offline tool or CAPL utility function to compute it consistently.

Reference: ISO 14229-1 Section 18 (RoutineControl 0x31), OEM FBL specification CheckMemory routine ID and parameter encoding
