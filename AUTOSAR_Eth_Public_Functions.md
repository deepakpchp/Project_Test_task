# AUTOSAR Ethernet Driver (Eth) — Public API Functions

This document lists all public functions defined in the **AUTOSAR Classic Platform (CP) Specification of Ethernet Driver** (`Eth` module), sourced from official AUTOSAR public domain specifications.

**Reference Specifications:**
- [AUTOSAR SWS EthernetDriver R22-11](https://www.autosar.org/fileadmin/standards/R22-11/CP/AUTOSAR_SWS_EthernetDriver.pdf)
- [AUTOSAR SWS EthernetDriver R4.4.0](https://www.autosar.org/fileadmin/standards/R18-10_R4.4.0_R1.5.0/CP/AUTOSAR_SWS_EthernetDriver.pdf)
- [AUTOSAR SWS EthernetDriver R4.3.1](https://www.autosar.org/fileadmin/standards/R4.3.1/CP/AUTOSAR_SWS_EthernetDriver.pdf)
- [AUTOSAR SWS EthernetInterface R22-11](https://www.autosar.org/fileadmin/standards/R22-11/CP/AUTOSAR_SWS_EthernetInterface.pdf)

---

## Overview

The `Eth` module belongs to the **Microcontroller Abstraction Layer (MCAL)** — Communication Drivers. It provides a hardware-independent interface to the Ethernet Interface module (`EthIf`), supporting multiple Ethernet controllers of the same hardware type.

The module header file is `Eth.h`. None of the Ethernet Driver module header files shall define global variables.

---

## Public Functions

### 1. `Eth_Init`

```c
void Eth_Init(
    const Eth_ConfigType* CfgPtr
);
```

| Item | Detail |
|------|--------|
| Service ID | `0x01` |
| Sync/Async | Synchronous |
| Reentrancy | Non Reentrant |
| Return | `void` |

Initializes the Ethernet Driver and all configured controllers. Must be called before any other Eth function. Transitions the driver from `UNINIT` to `INIT` state.

---

### 2. `Eth_SetControllerMode`

```c
Std_ReturnType Eth_SetControllerMode(
    uint8          CtrlIdx,
    Eth_ModeType   CtrlMode
);
```

| Item | Detail |
|------|--------|
| Service ID | `0x03` |
| Sync/Async | Asynchronous |
| Reentrancy | Non Reentrant |
| Return | `Std_ReturnType` (`E_OK` / `E_NOT_OK`) |

Sets the operating mode of the specified Ethernet controller (`ETH_MODE_DOWN` or `ETH_MODE_ACTIVE`).

---

### 3. `Eth_GetControllerMode`

```c
Std_ReturnType Eth_GetControllerMode(
    uint8           CtrlIdx,
    Eth_ModeType*   CtrlModePtr
);
```

| Item | Detail |
|------|--------|
| Service ID | `0x04` |
| Sync/Async | Synchronous |
| Reentrancy | Non Reentrant |
| Return | `Std_ReturnType` (`E_OK` / `E_NOT_OK`) |

Retrieves the current operating mode of the specified Ethernet controller.

---

### 4. `Eth_GetPhysAddr`

```c
void Eth_GetPhysAddr(
    uint8    CtrlIdx,
    uint8*   PhysAddrPtr
);
```

| Item | Detail |
|------|--------|
| Service ID | `0x08` |
| Sync/Async | Synchronous |
| Reentrancy | Non Reentrant |
| Return | `void` |

Obtains the physical (MAC) source address of the specified Ethernet controller. Writes 6 bytes into the buffer pointed to by `PhysAddrPtr`.

---

### 5. `Eth_SetPhysAddr`

```c
void Eth_SetPhysAddr(
    uint8          CtrlIdx,
    const uint8*   PhysAddrPtr
);
```

| Item | Detail |
|------|--------|
| Service ID | `0x13` |
| Sync/Async | Synchronous |
| Reentrancy | Non Reentrant for the same `CtrlIdx` |
| Return | `void` |

Sets the physical source address of the specified Ethernet controller.

---

### 6. `Eth_UpdatePhysAddrFilter`

```c
Std_ReturnType Eth_UpdatePhysAddrFilter(
    uint8                  CtrlIdx,
    const uint8*           PhysAddrPtr,
    Eth_FilterActionType   Action
);
```

| Item | Detail |
|------|--------|
| Service ID | `0x12` |
| Sync/Async | Synchronous |
| Reentrancy | Non Reentrant |
| Return | `Std_ReturnType` (`E_OK` / `E_NOT_OK`) |

Updates the physical address filter of the Ethernet controller. Used to add or remove multicast MAC addresses from the hardware filter. `Action` is either `ETH_ADD_TO_FILTER` or `ETH_REMOVE_FROM_FILTER`.

---

### 7. `Eth_WriteMii`

```c
Std_ReturnType Eth_WriteMii(
    uint8    CtrlIdx,
    uint8    TrcvIdx,
    uint8    RegIdx,
    uint16   RegVal
);
```

| Item | Detail |
|------|--------|
| Service ID | `0x06` |
| Sync/Async | Synchronous |
| Reentrancy | Non Reentrant |
| Return | `Std_ReturnType` (`E_OK` / `E_NOT_OK`) |

Writes a value to a MII register of the specified Ethernet transceiver attached to the controller. Reports production error `ETH_E_ACCESS` if hardware access fails.

---

### 8. `Eth_ReadMii`

```c
Std_ReturnType Eth_ReadMii(
    uint8     CtrlIdx,
    uint8     TrcvIdx,
    uint8     RegIdx,
    uint16*   RegValPtr
);
```

| Item | Detail |
|------|--------|
| Service ID | `0x07` |
| Sync/Async | Synchronous |
| Reentrancy | Non Reentrant |
| Return | `Std_ReturnType` (`E_OK` / `E_NOT_OK`) |

Reads a MII register of the specified Ethernet transceiver attached to the controller.

---

### 9. `Eth_GetCounterValues`

```c
Std_ReturnType Eth_GetCounterValues(
    uint8              CtrlIdx,
    Eth_CounterType*   CounterPtr
);
```

| Item | Detail |
|------|--------|
| Service ID | `0x14` |
| Sync/Async | Synchronous |
| Reentrancy | Non Reentrant |
| Return | `Std_ReturnType` (`E_OK` / `E_NOT_OK`) |

Reads the statistical counter values of the specified Ethernet controller (e.g., dropped frames, CRC errors, alignment errors). Resets counters on read (hardware-dependent).

---

### 10. `Eth_GetRxStats`

```c
Std_ReturnType Eth_GetRxStats(
    uint8              CtrlIdx,
    Eth_RxStatsType*   RxStats
);
```

| Item | Detail |
|------|--------|
| Service ID | `0x15` |
| Sync/Async | Synchronous |
| Reentrancy | Non Reentrant |
| Return | `Std_ReturnType` (`E_OK` / `E_NOT_OK`) |

Returns the receive statistics counters (as per IETF RFC 1757 / RMON MIB) of the specified Ethernet controller.

---

### 11. `Eth_GetTxStats`

```c
Std_ReturnType Eth_GetTxStats(
    uint8              CtrlIdx,
    Eth_TxStatsType*   TxStats
);
```

| Item | Detail |
|------|--------|
| Service ID | `0x1C` |
| Sync/Async | Synchronous |
| Reentrancy | Non Reentrant |
| Return | `Std_ReturnType` (`E_OK` / `E_NOT_OK`) |

Returns the transmission statistics counters of the specified Ethernet controller.

---

### 12. `Eth_GetTxErrorCounterValues`

```c
Std_ReturnType Eth_GetTxErrorCounterValues(
    uint8                       CtrlIdx,
    Eth_TxErrorCounterValuesType* TxErrorCounterValuesPtr
);
```

| Item | Detail |
|------|--------|
| Service ID | `0x1D` |
| Sync/Async | Synchronous |
| Reentrancy | Non Reentrant |
| Return | `Std_ReturnType` (`E_OK` / `E_NOT_OK`) |

Returns transmission error counter values (late collisions, excessive collisions, carrier sense errors, etc.) of the specified Ethernet controller.

---

### 13. `Eth_ProvideTxBuffer`

```c
BufReq_ReturnType Eth_ProvideTxBuffer(
    uint8               CtrlIdx,
    uint8               Priority,
    Eth_BufIdxType*     BufIdxPtr,
    uint8**             BufPtr,
    uint16*             LenBytePtr
);
```

| Item | Detail |
|------|--------|
| Service ID | `0x09` |
| Sync/Async | Synchronous |
| Reentrancy | Non Reentrant |
| Return | `BufReq_ReturnType` (`BUFREQ_OK` / `BUFREQ_E_NOT_OK` / `BUFREQ_E_BUSY` / `BUFREQ_E_OVFL`) |

Reserves a transmit buffer for writing outgoing Ethernet frame data. Returns the buffer index via `BufIdxPtr`, a pointer to the buffer payload area via `BufPtr`, and the available buffer length via `LenBytePtr`.

---

### 14. `Eth_Transmit`

```c
Std_ReturnType Eth_Transmit(
    uint8               CtrlIdx,
    Eth_BufIdxType      BufIdx,
    Eth_FrameType       FrameType,
    boolean             TxConfirmation,
    uint16              LenByte,
    const uint8*        PhysAddrPtr
);
```

| Item | Detail |
|------|--------|
| Service ID | `0x0A` |
| Sync/Async | Synchronous |
| Reentrancy | Non Reentrant |
| Return | `Std_ReturnType` (`E_OK` / `E_NOT_OK`) |

Triggers transmission of the Ethernet frame contained in the previously provisioned buffer. When `TxConfirmation` is `TRUE`, `EthIf_TxConfirmation()` is called after successful transmission.

---

### 15. `Eth_Receive`

```c
void Eth_Receive(
    uint8                CtrlIdx,
    uint8                FifoIdx,
    Eth_RxStatusType*    RxStatusPtr
);
```

| Item | Detail |
|------|--------|
| Service ID | `0x0B` |
| Sync/Async | Synchronous |
| Reentrancy | Non Reentrant |
| Return | `void` |

Triggers frame reception processing. If a frame has been received, it passes the frame data to the upper layer via the `EthIf_RxIndication()` callback. `RxStatusPtr` returns one of: `ETH_NOT_RECEIVED`, `ETH_RECEIVED`, `ETH_RECEIVED_MORE_DATA_AVAILABLE`.

---

### 16. `Eth_TxConfirmation`

```c
void Eth_TxConfirmation(
    uint8   CtrlIdx
);
```

| Item | Detail |
|------|--------|
| Service ID | `0x0C` |
| Sync/Async | Synchronous |
| Reentrancy | Non Reentrant |
| Return | `void` |

Confirms all pending transmissions and triggers `EthIf_TxConfirmation()` for each successfully transmitted frame.

---

### 17. `Eth_GetCurrentTime`

```c
Std_ReturnType Eth_GetCurrentTime(
    uint8                   CtrlIdx,
    Eth_TimeStampQualType*  timeQualPtr,
    Eth_TimeStampType*      timeStampPtr
);
```

| Item | Detail |
|------|--------|
| Service ID | `0x16` |
| Sync/Async | Synchronous |
| Reentrancy | Non Reentrant |
| Return | `Std_ReturnType` (`E_OK` / `E_NOT_OK`) |

Returns the current hardware time stamp value from the Ethernet controller's time registers. Used for IEEE 802.1AS / gPTP time synchronization via `EthTSyn`.

---

### 18. `Eth_EnableEgressTimeStamp`

```c
void Eth_EnableEgressTimeStamp(
    uint8           CtrlIdx,
    Eth_BufIdxType  BufIdx
);
```

| Item | Detail |
|------|--------|
| Service ID | `0x17` |
| Sync/Async | Synchronous |
| Reentrancy | Non Reentrant |
| Return | `void` |

Activates egress (transmit) time stamping on the specified message buffer. Must be called before `Eth_Transmit()`. Some hardware stores the marker once; others require it before every transmission.

---

### 19. `Eth_GetEgressTimeStamp`

```c
void Eth_GetEgressTimeStamp(
    uint8                   CtrlIdx,
    Eth_BufIdxType          BufIdx,
    Eth_TimeStampQualType*  timeQualPtr,
    Eth_TimeStampType*      timeStampPtr
);
```

| Item | Detail |
|------|--------|
| Service ID | `0x18` |
| Sync/Async | Synchronous |
| Reentrancy | Non Reentrant |
| Return | `void` |

Reads back the egress (transmit) hardware time stamp for the specified buffer. Must be called within the `TxConfirmation()` callback.

---

### 20. `Eth_GetIngressTimeStamp`

```c
void Eth_GetIngressTimeStamp(
    uint8                   CtrlIdx,
    Eth_DataType*           DataPtr,
    Eth_TimeStampQualType*  timeQualPtr,
    Eth_TimeStampType*      timeStampPtr
);
```

| Item | Detail |
|------|--------|
| Service ID | `0x19` |
| Sync/Async | Synchronous |
| Reentrancy | Non Reentrant |
| Return | `void` |

Reads back the ingress (receive) hardware time stamp for the specified receive buffer. Must be called within the `RxIndication()` callback.

---

### 21. `Eth_GetVersionInfo`

```c
void Eth_GetVersionInfo(
    Std_VersionInfoType*   VersionInfoPtr
);
```

| Item | Detail |
|------|--------|
| Service ID | `0x0D` |
| Sync/Async | Synchronous |
| Reentrancy | Reentrant |
| Return | `void` |

Returns the version information of the Ethernet Driver module, including module ID, vendor ID, and software version numbers (major, minor, patch). Only available if `ETH_VERSION_INFO_API` is enabled in configuration.

---

### 22. `Eth_MainFunction`

```c
void Eth_MainFunction(
    void
);
```

| Item | Detail |
|------|--------|
| Service ID | `0x1C` (scheduled function) |
| Sync/Async | Synchronous |
| Reentrancy | Non Reentrant |
| Return | `void` |

Cyclic main processing function called by the BSW Scheduler. Handles periodic Ethernet controller tasks such as link state polling and reception processing in polling mode.

---

## Key Data Types

| Type | Description |
|------|-------------|
| `Eth_ConfigType` | Configuration structure for the Ethernet Driver |
| `Eth_ModeType` | Controller mode: `ETH_MODE_DOWN` or `ETH_MODE_ACTIVE` |
| `Eth_BufIdxType` | Index type for transmit buffers |
| `Eth_FrameType` | Ethernet frame type (EtherType, `uint16`) |
| `Eth_FilterActionType` | `ETH_ADD_TO_FILTER` or `ETH_REMOVE_FROM_FILTER` |
| `Eth_RxStatusType` | `ETH_NOT_RECEIVED`, `ETH_RECEIVED`, `ETH_RECEIVED_MORE_DATA_AVAILABLE` |
| `Eth_CounterType` | Structure of Ethernet controller drop/error counters |
| `Eth_RxStatsType` | Structure of RMON receive statistics |
| `Eth_TxStatsType` | Structure of transmit statistics |
| `Eth_TxErrorCounterValuesType` | Structure of transmit error counters |
| `Eth_TimeStampType` | Hardware timestamp (seconds + nanoseconds) |
| `Eth_TimeStampQualType` | Timestamp quality: `ETH_VALID`, `ETH_INVALID`, `ETH_UNCERTAIN` |
| `Eth_DataType` | Raw data byte type (`uint8`) |
| `Std_ReturnType` | Standard return: `E_OK` (0) or `E_NOT_OK` (1) |
| `BufReq_ReturnType` | Buffer request result: `BUFREQ_OK`, `BUFREQ_E_NOT_OK`, `BUFREQ_E_BUSY`, `BUFREQ_E_OVFL` |
| `Std_VersionInfoType` | Version info structure (vendor ID, module ID, sw version) |

---

## Function Summary Table

| # | Function | Return Type | Service ID |
|---|----------|-------------|------------|
| 1 | `Eth_Init` | `void` | `0x01` |
| 2 | `Eth_SetControllerMode` | `Std_ReturnType` | `0x03` |
| 3 | `Eth_GetControllerMode` | `Std_ReturnType` | `0x04` |
| 4 | `Eth_GetPhysAddr` | `void` | `0x08` |
| 5 | `Eth_SetPhysAddr` | `void` | `0x13` |
| 6 | `Eth_UpdatePhysAddrFilter` | `Std_ReturnType` | `0x12` |
| 7 | `Eth_WriteMii` | `Std_ReturnType` | `0x06` |
| 8 | `Eth_ReadMii` | `Std_ReturnType` | `0x07` |
| 9 | `Eth_GetCounterValues` | `Std_ReturnType` | `0x14` |
| 10 | `Eth_GetRxStats` | `Std_ReturnType` | `0x15` |
| 11 | `Eth_GetTxStats` | `Std_ReturnType` | `0x1C` |
| 12 | `Eth_GetTxErrorCounterValues` | `Std_ReturnType` | `0x1D` |
| 13 | `Eth_ProvideTxBuffer` | `BufReq_ReturnType` | `0x09` |
| 14 | `Eth_Transmit` | `Std_ReturnType` | `0x0A` |
| 15 | `Eth_Receive` | `void` | `0x0B` |
| 16 | `Eth_TxConfirmation` | `void` | `0x0C` |
| 17 | `Eth_GetCurrentTime` | `Std_ReturnType` | `0x16` |
| 18 | `Eth_EnableEgressTimeStamp` | `void` | `0x17` |
| 19 | `Eth_GetEgressTimeStamp` | `void` | `0x18` |
| 20 | `Eth_GetIngressTimeStamp` | `void` | `0x19` |
| 21 | `Eth_GetVersionInfo` | `void` | `0x0D` |
| 22 | `Eth_MainFunction` | `void` | — |
