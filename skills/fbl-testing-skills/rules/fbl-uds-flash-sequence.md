---
title: UDS Flash Download Sequence
impact: HIGH
impactDescription: Sending UDS services out of order or with wrong parameters causes the ECU to reject the programming session and may leave the bootloader in an undefined state.
tags: fbl-uds, uds, iso14229, flash, programming
---

## UDS Flash Download Sequence

The UDS flash programming sequence must follow the exact order defined in ISO 14229 and the OEM FBL specification. Skipping steps, sending wrong sub-functions, or ignoring positive/negative responses leaves the ECU in an undefined state and can corrupt the flash memory.

Required sequence:
1. DiagnosticSessionControl (0x10 0x02) — enter programming session
2. SecurityAccess (0x27) — unlock ECU for programming
3. RoutineControl (0x31) — erase memory segment
4. RequestDownload (0x34) — negotiate block size and address
5. TransferData (0x36) — transfer data blocks sequentially
6. RequestTransferExit (0x37) — finalize data transfer
7. RoutineControl (0x31) — check memory (CRC/checksum)
8. DiagnosticSessionControl (0x10 0x01) — return to default session

**Incorrect (missing erase step and no response validation):**

```capl
testcase TC_Flash_Download()
{
  /* Jumps directly to RequestDownload without erasing — ECU will reject */
  DiagSendRequest(0x34, 0x00, 0x44, 0x00, 0x08, 0x00, 0x00, 0x80, 0x00);
  testWaitForTimeout(500);

  /* No validation of positive response before sending data */
  DiagSendRequest(0x36, 0x01, g_dataBlock, kBlockSize);
}
```

**Correct (full sequence with response validation at each step):**

```capl
testcase TC_Flash_Download()
{
  long result;

  /* Step 1: Enter programming session */
  result = fbl_EnterProgrammingSession();
  testAssertEqual(result, 0, "EnterProgrammingSession failed");

  /* Step 2: Unlock ECU with security access */
  result = fbl_SecurityAccess(kFblSecurityLevel);
  testAssertEqual(result, 0, "SecurityAccess failed");

  /* Step 3: Erase target memory segment */
  result = fbl_EraseMemory(kFlashStartAddr, kFlashLength);
  testAssertEqual(result, 0, "EraseMemory failed");

  /* Step 4: Request download — negotiate block size */
  result = fbl_RequestDownload(kFlashStartAddr, kFlashLength);
  testAssertEqual(result, 0, "RequestDownload failed");

  /* Step 5: Transfer data in blocks */
  result = fbl_TransferDataBlocks(g_hexFileBuffer, kFlashLength);
  testAssertEqual(result, 0, "TransferData failed");

  /* Step 6: Finalize transfer */
  result = fbl_RequestTransferExit();
  testAssertEqual(result, 0, "RequestTransferExit failed");

  /* Step 7: Verify flashed memory */
  result = fbl_CheckMemory(kFlashStartAddr, kFlashLength, kExpectedCrc);
  testAssertEqual(result, 0, "CheckMemory failed");

  /* Step 8: Return to default session */
  fbl_EnterDefaultSession();
}
```

Each helper function must check the UDS response code (positive response = service ID + 0x40) and return an error code on NRC.

Reference: ISO 14229-1 Section 10 (DiagnosticSessionControl), Section 14 (SecurityAccess), Section 18 (RoutineControl), Section 19 (RequestDownload/TransferData/RequestTransferExit)
