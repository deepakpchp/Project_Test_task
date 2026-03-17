# AUTOSAR Ethernet Hardware Abstraction (ETHAN) — Public Functions Reference

> **Note:** In the official AUTOSAR Classic Platform (CP) standard, the Ethernet Hardware Abstraction
> is provided by a stack of BSW modules: **Eth** (Ethernet Driver), **EthIf** (Ethernet Interface),
> **EthTrcv** (Ethernet Transceiver Driver), and **EthSwt** (Ethernet Switch Driver).
> This document lists all public API functions with their C signatures as defined in the
> AUTOSAR SWS specifications (based on R22-11 / R23-11 releases).

---

## Table of Contents

1. [Eth — Ethernet Driver](#1-eth--ethernet-driver)
2. [EthIf — Ethernet Interface](#2-ethif--ethernet-interface)
3. [EthTrcv — Ethernet Transceiver Driver](#3-ethtrcv--ethernet-transceiver-driver)
4. [EthSwt — Ethernet Switch Driver](#4-ethswt--ethernet-switch-driver)
5. [Sources](#5-sources)

---

## 1. Eth — Ethernet Driver

The Ethernet Driver provides a hardware-independent interface to the upper layer (EthIf)
for initialization, configuration, and data transmission. A single Eth Driver module supports
only one type of controller hardware but several controllers of the same type.

### 1.1 Initialization & General

| # | Function | Signature |
|---|----------|-----------|
| 1 | `Eth_Init` | `void Eth_Init(const Eth_ConfigType* CfgPtr)` |
| 2 | `Eth_GetVersionInfo` | `void Eth_GetVersionInfo(Std_VersionInfoType* VersionInfoPtr)` |
| 3 | `Eth_MainFunction` | `void Eth_MainFunction(void)` |

### 1.2 Controller Mode

| # | Function | Signature |
|---|----------|-----------|
| 4 | `Eth_SetControllerMode` | `Std_ReturnType Eth_SetControllerMode(uint8 CtrlIdx, Eth_ModeType CtrlMode)` |
| 5 | `Eth_GetControllerMode` | `Std_ReturnType Eth_GetControllerMode(uint8 CtrlIdx, Eth_ModeType* CtrlModePtr)` |

### 1.3 Physical Address Management

| # | Function | Signature |
|---|----------|-----------|
| 6 | `Eth_GetPhysAddr` | `void Eth_GetPhysAddr(uint8 CtrlIdx, uint8* PhysAddrPtr)` |
| 7 | `Eth_SetPhysAddr` | `void Eth_SetPhysAddr(uint8 CtrlIdx, const uint8* PhysAddrPtr)` |
| 8 | `Eth_UpdatePhysAddrFilter` | `Std_ReturnType Eth_UpdatePhysAddrFilter(uint8 CtrlIdx, const uint8* PhysAddrPtr, Eth_FilterActionType Action)` |

### 1.4 MII Access

| # | Function | Signature |
|---|----------|-----------|
| 9 | `Eth_WriteMii` | `Std_ReturnType Eth_WriteMii(uint8 CtrlIdx, uint8 TrcvIdx, uint8 RegIdx, uint16 RegVal)` |
| 10 | `Eth_ReadMii` | `Std_ReturnType Eth_ReadMii(uint8 CtrlIdx, uint8 TrcvIdx, uint8 RegIdx, uint16* RegValPtr)` |

### 1.5 Buffer Management & Transmission

| # | Function | Signature |
|---|----------|-----------|
| 11 | `Eth_ProvideTxBuffer` | `BufReq_ReturnType Eth_ProvideTxBuffer(uint8 CtrlIdx, uint8 Priority, Eth_BufIdxType* BufIdxPtr, uint8** BufPtr, uint16* LenBytePtr)` |
| 12 | `Eth_Transmit` | `Std_ReturnType Eth_Transmit(uint8 CtrlIdx, Eth_BufIdxType BufIdx, Eth_FrameType FrameType, boolean TxConfirmation, uint16 LenByte, const uint8* PhysAddrPtr)` |
| 13 | `Eth_TxConfirmation` | `void Eth_TxConfirmation(uint8 CtrlIdx)` |

### 1.6 Reception

| # | Function | Signature |
|---|----------|-----------|
| 14 | `Eth_Receive` | `void Eth_Receive(uint8 CtrlIdx, uint8 FifoIdx, Eth_RxStatusType* RxStatusPtr)` |

### 1.7 Statistics & Counters

| # | Function | Signature |
|---|----------|-----------|
| 15 | `Eth_GetCounterValues` | `Std_ReturnType Eth_GetCounterValues(uint8 CtrlIdx, Eth_CounterType* CounterPtr)` |
| 16 | `Eth_GetRxStats` | `Std_ReturnType Eth_GetRxStats(uint8 CtrlIdx, Eth_RxStatsType* RxStats)` |
| 17 | `Eth_GetTxStats` | `Std_ReturnType Eth_GetTxStats(uint8 CtrlIdx, Eth_TxStatsType* TxStats)` |
| 18 | `Eth_GetTxErrorCounterValues` | `Std_ReturnType Eth_GetTxErrorCounterValues(uint8 CtrlIdx, Eth_TxErrorCounterValuesType* TxErrorCounterValues)` |

### 1.8 Time Stamping (PTP / gPTP)

| # | Function | Signature |
|---|----------|-----------|
| 19 | `Eth_GetCurrentTime` | `Std_ReturnType Eth_GetCurrentTime(uint8 CtrlIdx, Eth_TimeStampQualType* timeQualPtr, Eth_TimeStampType* timeStampPtr)` |
| 20 | `Eth_EnableEgressTimeStamp` | `void Eth_EnableEgressTimeStamp(uint8 CtrlIdx, Eth_BufIdxType BufIdx)` |
| 21 | `Eth_GetEgressTimeStamp` | `void Eth_GetEgressTimeStamp(uint8 CtrlIdx, Eth_BufIdxType BufIdx, Eth_TimeStampQualType* timeQualPtr, Eth_TimeStampType* timeStampPtr)` |
| 22 | `Eth_GetIngressTimeStamp` | `void Eth_GetIngressTimeStamp(uint8 CtrlIdx, Eth_DataType* DataPtr, Eth_TimeStampQualType* timeQualPtr, Eth_TimeStampType* timeStampPtr)` |

---

## 2. EthIf — Ethernet Interface

The Ethernet Interface belongs to the ECU Abstraction Layer (Communication Hardware Abstraction).
It provides upper layers (TCP/IP, EthSM, CDD) a hardware-independent, uniform interface to the
Ethernet communication system comprising multiple controllers and transceivers.

### 2.1 Initialization & General

| # | Function | Signature |
|---|----------|-----------|
| 1 | `EthIf_Init` | `void EthIf_Init(const EthIf_ConfigType* CfgPtr)` |
| 2 | `EthIf_GetVersionInfo` | `void EthIf_GetVersionInfo(Std_VersionInfoType* VersionInfoPtr)` |
| 3 | `EthIf_MainFunctionRx` | `void EthIf_MainFunctionRx(void)` |
| 4 | `EthIf_MainFunctionTx` | `void EthIf_MainFunctionTx(void)` |

### 2.2 Controller Mode

| # | Function | Signature |
|---|----------|-----------|
| 5 | `EthIf_SetControllerMode` | `Std_ReturnType EthIf_SetControllerMode(uint8 CtrlIdx, Eth_ModeType CtrlMode)` |
| 6 | `EthIf_GetControllerMode` | `Std_ReturnType EthIf_GetControllerMode(uint8 CtrlIdx, Eth_ModeType* CtrlModePtr)` |

### 2.3 Transceiver Mode

| # | Function | Signature |
|---|----------|-----------|
| 7 | `EthIf_SetTransceiverMode` | `Std_ReturnType EthIf_SetTransceiverMode(uint8 TrcvIdx, EthTrcv_ModeType TrcvMode)` |
| 8 | `EthIf_GetTransceiverMode` | `Std_ReturnType EthIf_GetTransceiverMode(uint8 TrcvIdx, EthTrcv_ModeType* TrcvModePtr)` |
| 9 | `EthIf_SetTransceiverWakeupMode` | `Std_ReturnType EthIf_SetTransceiverWakeupMode(uint8 TrcvIdx, EthTrcv_WakeupModeType TrcvWakeupMode)` |
| 10 | `EthIf_GetTransceiverWakeupMode` | `Std_ReturnType EthIf_GetTransceiverWakeupMode(uint8 TrcvIdx, EthTrcv_WakeupModeType* TrcvWakeupModePtr)` |
| 11 | `EthIf_CheckWakeup` | `Std_ReturnType EthIf_CheckWakeup(EcuM_WakeupSourceType WakeupSource)` |

### 2.4 Physical Address Management

| # | Function | Signature |
|---|----------|-----------|
| 12 | `EthIf_GetPhysAddr` | `void EthIf_GetPhysAddr(uint8 CtrlIdx, uint8* PhysAddrPtr)` |
| 13 | `EthIf_SetPhysAddr` | `void EthIf_SetPhysAddr(uint8 CtrlIdx, const uint8* PhysAddrPtr)` |
| 14 | `EthIf_UpdatePhysAddrFilter` | `Std_ReturnType EthIf_UpdatePhysAddrFilter(uint8 CtrlIdx, const uint8* PhysAddrPtr, Eth_FilterActionType Action)` |

### 2.5 Switch Port & MAC

| # | Function | Signature |
|---|----------|-----------|
| 15 | `EthIf_GetPortMacAddr` | `Std_ReturnType EthIf_GetPortMacAddr(const uint8* MacAddrPtr, uint8* SwitchIdxPtr, uint8* PortIdxPtr)` |
| 16 | `EthIf_GetArlTable` | `Std_ReturnType EthIf_GetArlTable(uint8 SwitchIdx, EthSwt_MacVlanType* ArlTable)` |
| 17 | `EthIf_GetBufferLevel` | `Std_ReturnType EthIf_GetBufferLevel(uint8 SwitchIdx, uint32* SwitchBufferLevelPtr)` |
| 18 | `EthIf_GetDropCount` | `Std_ReturnType EthIf_GetDropCount(uint8 SwitchIdx, uint32* DropCount)` |
| 19 | `EthIf_StoreConfiguration` | `Std_ReturnType EthIf_StoreConfiguration(uint8 SwitchIdx)` |
| 20 | `EthIf_ResetConfiguration` | `Std_ReturnType EthIf_ResetConfiguration(uint8 SwitchIdx)` |

### 2.6 Buffer Management & Transmission

| # | Function | Signature |
|---|----------|-----------|
| 21 | `EthIf_ProvideTxBuffer` | `BufReq_ReturnType EthIf_ProvideTxBuffer(uint8 CtrlIdx, Eth_FrameType FrameType, uint8 Priority, Eth_BufIdxType* BufIdxPtr, uint8** BufPtr, uint16* LenBytePtr)` |
| 22 | `EthIf_Transmit` | `Std_ReturnType EthIf_Transmit(uint8 CtrlIdx, Eth_BufIdxType BufIdx, Eth_FrameType FrameType, boolean TxConfirmation, uint16 LenByte, const uint8* PhysAddrPtr)` |

### 2.7 Time Stamping (PTP / gPTP)

| # | Function | Signature |
|---|----------|-----------|
| 23 | `EthIf_GetCurrentTime` | `Std_ReturnType EthIf_GetCurrentTime(uint8 CtrlIdx, Eth_TimeStampQualType* timeQualPtr, Eth_TimeStampType* timeStampPtr)` |
| 24 | `EthIf_EnableEgressTimeStamp` | `void EthIf_EnableEgressTimeStamp(uint8 CtrlIdx, Eth_BufIdxType BufIdx)` |
| 25 | `EthIf_GetEgressTimeStamp` | `void EthIf_GetEgressTimeStamp(uint8 CtrlIdx, Eth_BufIdxType BufIdx, Eth_TimeStampQualType* timeQualPtr, Eth_TimeStampType* timeStampPtr)` |
| 26 | `EthIf_GetIngressTimeStamp` | `void EthIf_GetIngressTimeStamp(uint8 CtrlIdx, Eth_DataType* DataPtr, Eth_TimeStampQualType* timeQualPtr, Eth_TimeStampType* timeStampPtr)` |
| 27 | `EthIf_SetCorrectionTime` | `void EthIf_SetCorrectionTime(uint8 CtrlIdx, const Eth_TimeIntDiffType* timeOffsetPtr, const Eth_RateRatioType* rateRatioPtr)` |
| 28 | `EthIf_SetGlobalTime` | `Std_ReturnType EthIf_SetGlobalTime(uint8 CtrlIdx, const Eth_TimeStampType* timeStampPtr)` |

---

## 3. EthTrcv — Ethernet Transceiver Driver

The Ethernet Transceiver Driver configures and controls the physical layer ports (PHYs).
Its upper layer is either EthIf or an Ethernet switch.

### 3.1 Initialization & General

| # | Function | Signature |
|---|----------|-----------|
| 1 | `EthTrcv_Init` | `void EthTrcv_Init(const EthTrcv_ConfigType* CfgPtr)` |
| 2 | `EthTrcv_TransceiverInit` | `Std_ReturnType EthTrcv_TransceiverInit(uint8 TrcvIdx)` |
| 3 | `EthTrcv_GetVersionInfo` | `void EthTrcv_GetVersionInfo(Std_VersionInfoType* VersionInfoPtr)` |
| 4 | `EthTrcv_MainFunction` | `void EthTrcv_MainFunction(void)` |

### 3.2 Transceiver Mode

| # | Function | Signature |
|---|----------|-----------|
| 5 | `EthTrcv_SetTransceiverMode` | `Std_ReturnType EthTrcv_SetTransceiverMode(uint8 TrcvIdx, EthTrcv_ModeType CtrlMode)` |
| 6 | `EthTrcv_GetTransceiverMode` | `Std_ReturnType EthTrcv_GetTransceiverMode(uint8 TrcvIdx, EthTrcv_ModeType* TrcvModePtr)` |

### 3.3 Link State & Auto-Negotiation

| # | Function | Signature |
|---|----------|-----------|
| 7 | `EthTrcv_StartAutoNegotiation` | `Std_ReturnType EthTrcv_StartAutoNegotiation(uint8 TrcvIdx)` |
| 8 | `EthTrcv_GetLinkState` | `Std_ReturnType EthTrcv_GetLinkState(uint8 TrcvIdx, EthTrcv_LinkStateType* LinkStatePtr)` |
| 9 | `EthTrcv_GetBaudRate` | `Std_ReturnType EthTrcv_GetBaudRate(uint8 TrcvIdx, EthTrcv_BaudRateType* BaudRatePtr)` |
| 10 | `EthTrcv_GetDuplexMode` | `Std_ReturnType EthTrcv_GetDuplexMode(uint8 TrcvIdx, EthTrcv_DuplexModeType* DuplexModePtr)` |

### 3.4 Wakeup

| # | Function | Signature |
|---|----------|-----------|
| 11 | `EthTrcv_SetTransceiverWakeupMode` | `Std_ReturnType EthTrcv_SetTransceiverWakeupMode(uint8 TrcvIdx, EthTrcv_WakeupModeType TrcvWakeupMode)` |
| 12 | `EthTrcv_GetTransceiverWakeupMode` | `Std_ReturnType EthTrcv_GetTransceiverWakeupMode(uint8 TrcvIdx, EthTrcv_WakeupModeType* TrcvWakeupModePtr)` |
| 13 | `EthTrcv_CheckWakeup` | `Std_ReturnType EthTrcv_CheckWakeup(uint8 TrcvIdx)` |

### 3.5 Cable Diagnostics

| # | Function | Signature |
|---|----------|-----------|
| 14 | `EthTrcv_RunCableDiagnostic` | `Std_ReturnType EthTrcv_RunCableDiagnostic(uint8 TrcvIdx)` |
| 15 | `EthTrcv_GetCableDiagnosticsResult` | `Std_ReturnType EthTrcv_GetCableDiagnosticsResult(uint8 TrcvIdx, EthTrcv_CableDiagResultType* ResultPtr)` |

### 3.6 PHY Test Mode

| # | Function | Signature |
|---|----------|-----------|
| 16 | `EthTrcv_SetPhyTestMode` | `Std_ReturnType EthTrcv_SetPhyTestMode(uint8 TrcvIdx, EthTrcv_PhyTestModeType Mode)` |
| 17 | `EthTrcv_GetPhySignalQuality` | `Std_ReturnType EthTrcv_GetPhySignalQuality(uint8 TrcvIdx, uint32* SignalQualityPtr)` |
| 18 | `EthTrcv_SetPhyLoopbackMode` | `Std_ReturnType EthTrcv_SetPhyLoopbackMode(uint8 TrcvIdx, EthTrcv_PhyLoopbackModeType Mode)` |
| 19 | `EthTrcv_SetPhyTxMode` | `Std_ReturnType EthTrcv_SetPhyTxMode(uint8 TrcvIdx, EthTrcv_PhyTxModeType Mode)` |

### 3.7 Callback Notifications

| # | Function | Signature |
|---|----------|-----------|
| 20 | `EthTrcv_ReadMiiIndication` | `void EthTrcv_ReadMiiIndication(uint8 CtrlIdx, uint8 TrcvIdx, uint8 RegIdx, uint16 RegVal)` |
| 21 | `EthTrcv_WriteMiiIndication` | `void EthTrcv_WriteMiiIndication(uint8 CtrlIdx, uint8 TrcvIdx, uint8 RegIdx)` |

---

## 4. EthSwt — Ethernet Switch Driver

The Ethernet Switch Driver handles the configuration and control of Ethernet switches.
The EthIf module accesses switches using one or more EthSwt Driver modules.

### 4.1 Initialization & General

| # | Function | Signature |
|---|----------|-----------|
| 1 | `EthSwt_Init` | `void EthSwt_Init(const EthSwt_ConfigType* CfgPtr)` |
| 2 | `EthSwt_SwitchInit` | `Std_ReturnType EthSwt_SwitchInit(uint8 SwitchIdx)` |
| 3 | `EthSwt_GetVersionInfo` | `void EthSwt_GetVersionInfo(Std_VersionInfoType* VersionInfoPtr)` |

### 4.2 Port Mode & Link Configuration

| # | Function | Signature |
|---|----------|-----------|
| 4 | `EthSwt_SetSwitchPortMode` | `Std_ReturnType EthSwt_SetSwitchPortMode(uint8 SwitchIdx, uint8 SwitchPortIdx, EthTrcv_ModeType PortMode)` |
| 5 | `EthSwt_GetSwitchPortMode` | `Std_ReturnType EthSwt_GetSwitchPortMode(uint8 SwitchIdx, uint8 SwitchPortIdx, EthTrcv_ModeType* SwitchModePtr)` |
| 6 | `EthSwt_StartSwitchPortAutoNegotiation` | `Std_ReturnType EthSwt_StartSwitchPortAutoNegotiation(uint8 SwitchIdx, uint8 SwitchPortIdx)` |
| 7 | `EthSwt_GetLinkState` | `Std_ReturnType EthSwt_GetLinkState(uint8 SwitchIdx, uint8 SwitchPortIdx, EthTrcv_LinkStateType* LinkStatePtr)` |
| 8 | `EthSwt_GetBaudRate` | `Std_ReturnType EthSwt_GetBaudRate(uint8 SwitchIdx, uint8 SwitchPortIdx, EthTrcv_BaudRateType* BaudRatePtr)` |
| 9 | `EthSwt_GetDuplexMode` | `Std_ReturnType EthSwt_GetDuplexMode(uint8 SwitchIdx, uint8 SwitchPortIdx, EthTrcv_DuplexModeType* DuplexModePtr)` |

### 4.3 MAC Address & ARL Table

| # | Function | Signature |
|---|----------|-----------|
| 10 | `EthSwt_GetPortMacAddr` | `Std_ReturnType EthSwt_GetPortMacAddr(uint8 SwitchIdx, const uint8* MacAddrPtr, uint8* PortIdxPtr)` |
| 11 | `EthSwt_GetArlTable` | `Std_ReturnType EthSwt_GetArlTable(uint8 SwitchIdx, EthSwt_MacVlanType* ArlTablePtr)` |

### 4.4 Statistics & Counters

| # | Function | Signature |
|---|----------|-----------|
| 12 | `EthSwt_GetCounterValues` | `Std_ReturnType EthSwt_GetCounterValues(uint8 SwitchIdx, uint8 SwitchPortIdx, Eth_CounterType* CounterPtr)` |
| 13 | `EthSwt_GetRxStats` | `Std_ReturnType EthSwt_GetRxStats(uint8 SwitchIdx, uint8 SwitchPortIdx, Eth_RxStatsType* RxStats)` |
| 14 | `EthSwt_GetTxStats` | `Std_ReturnType EthSwt_GetTxStats(uint8 SwitchIdx, uint8 SwitchPortIdx, Eth_TxStatsType* TxStats)` |
| 15 | `EthSwt_GetTxErrorCounterValues` | `Std_ReturnType EthSwt_GetTxErrorCounterValues(uint8 SwitchIdx, uint8 SwitchPortIdx, Eth_TxErrorCounterValuesType* TxErrorCounterValues)` |

### 4.5 Buffer Level & Drop Count

| # | Function | Signature |
|---|----------|-----------|
| 16 | `EthSwt_GetBufferLevel` | `Std_ReturnType EthSwt_GetBufferLevel(uint8 SwitchIdx, uint32* SwitchBufferLevelPtr)` |
| 17 | `EthSwt_GetDropCount` | `Std_ReturnType EthSwt_GetDropCount(uint8 SwitchIdx, uint8 SwitchPortIdx, uint32* DropCountPtr)` |

### 4.6 VLAN

| # | Function | Signature |
|---|----------|-----------|
| 18 | `EthSwt_EnableVlan` | `Std_ReturnType EthSwt_EnableVlan(uint8 SwitchIdx, uint8 SwitchPortIdx, uint16 VlanId, boolean Enable)` |

### 4.7 Configuration Persistence

| # | Function | Signature |
|---|----------|-----------|
| 19 | `EthSwt_StoreConfiguration` | `Std_ReturnType EthSwt_StoreConfiguration(uint8 SwitchIdx)` |
| 20 | `EthSwt_ResetConfiguration` | `Std_ReturnType EthSwt_ResetConfiguration(uint8 SwitchIdx)` |

### 4.8 MAC Learning

| # | Function | Signature |
|---|----------|-----------|
| 21 | `EthSwt_SetMacLearningMode` | `Std_ReturnType EthSwt_SetMacLearningMode(uint8 SwitchIdx, uint8 SwitchPortIdx, EthSwt_MacLearningType MacLearningMode)` |
| 22 | `EthSwt_GetMacLearningMode` | `Std_ReturnType EthSwt_GetMacLearningMode(uint8 SwitchIdx, uint8 SwitchPortIdx, EthSwt_MacLearningType* MacLearningModePtr)` |

### 4.9 Forwarding & Verification

| # | Function | Signature |
|---|----------|-----------|
| 23 | `EthSwt_SetForwardingMode` | `Std_ReturnType EthSwt_SetForwardingMode(uint8 SwitchIdx, uint8 SwitchPortIdx, boolean Enable)` |
| 24 | `EthSwt_VerifyConfig` | `Std_ReturnType EthSwt_VerifyConfig(uint8 SwitchIdx)` |

### 4.10 Port Mirroring

| # | Function | Signature |
|---|----------|-----------|
| 25 | `EthSwt_WritePortMirrorConfiguration` | `Std_ReturnType EthSwt_WritePortMirrorConfiguration(uint8 SwitchIdx, const EthSwt_PortMirrorCfgType* PortMirrorCfgPtr)` |
| 26 | `EthSwt_ReadPortMirrorConfiguration` | `Std_ReturnType EthSwt_ReadPortMirrorConfiguration(uint8 SwitchIdx, EthSwt_PortMirrorCfgType* PortMirrorCfgPtr)` |
| 27 | `EthSwt_GetPortMirrorState` | `Std_ReturnType EthSwt_GetPortMirrorState(uint8 SwitchIdx, uint8 PortMirrorIdx, EthSwt_PortMirrorStateType* PortMirrorStatePtr)` |
| 28 | `EthSwt_SetPortMirrorState` | `Std_ReturnType EthSwt_SetPortMirrorState(uint8 SwitchIdx, uint8 PortMirrorIdx, EthSwt_PortMirrorStateType PortMirrorState)` |

### 4.11 Port Test & Tx Mode

| # | Function | Signature |
|---|----------|-----------|
| 29 | `EthSwt_SetPortTestMode` | `Std_ReturnType EthSwt_SetPortTestMode(uint8 SwitchIdx, uint8 SwitchPortIdx, EthTrcv_PhyTestModeType Mode)` |
| 30 | `EthSwt_SetPortTxMode` | `Std_ReturnType EthSwt_SetPortTxMode(uint8 SwitchIdx, uint8 SwitchPortIdx, EthTrcv_PhyTxModeType Mode)` |

### 4.12 Diagnostics & Signal Quality

| # | Function | Signature |
|---|----------|-----------|
| 31 | `EthSwt_GetPortSignalQuality` | `Std_ReturnType EthSwt_GetPortSignalQuality(uint8 SwitchIdx, uint8 SwitchPortIdx, uint32* SignalQualityPtr)` |
| 32 | `EthSwt_GetPortIdentifier` | `Std_ReturnType EthSwt_GetPortIdentifier(uint8 SwitchIdx, uint8 SwitchPortIdx, uint32* PortIdentifierPtr)` |
| 33 | `EthSwt_GetSwitchIdentifier` | `Std_ReturnType EthSwt_GetSwitchIdentifier(uint8 SwitchIdx, uint32* SwitchIdentifierPtr)` |

### 4.13 Cable Diagnostics

| # | Function | Signature |
|---|----------|-----------|
| 34 | `EthSwt_RunPortCableDiagnostic` | `Std_ReturnType EthSwt_RunPortCableDiagnostic(uint8 SwitchIdx, uint8 SwitchPortIdx)` |
| 35 | `EthSwt_GetPortCableDiagnosticsResult` | `Std_ReturnType EthSwt_GetPortCableDiagnosticsResult(uint8 SwitchIdx, uint8 SwitchPortIdx, EthTrcv_CableDiagResultType* ResultPtr)` |

### 4.14 Time Stamping

| # | Function | Signature |
|---|----------|-----------|
| 36 | `EthSwt_PortEnableTimeStamp` | `Std_ReturnType EthSwt_PortEnableTimeStamp(uint8 SwitchIdx, uint8 SwitchPortIdx)` |

### 4.15 Frame Processing Callbacks

| # | Function | Signature |
|---|----------|-----------|
| 37 | `EthSwt_EthRxProcessFrame` | `Std_ReturnType EthSwt_EthRxProcessFrame(uint8 CtrlIdx, uint8* DataPtr, uint16* LenPtr)` |
| 38 | `EthSwt_EthRxFinishedIndication` | `void EthSwt_EthRxFinishedIndication(uint8 CtrlIdx)` |
| 39 | `EthSwt_EthTxPrepareFrame` | `Std_ReturnType EthSwt_EthTxPrepareFrame(uint8 CtrlIdx, Eth_BufIdxType BufIdx, uint8** DataPtr, uint16* LenPtr)` |
| 40 | `EthSwt_EthTxProcessFrame` | `Std_ReturnType EthSwt_EthTxProcessFrame(uint8 CtrlIdx, Eth_BufIdxType BufIdx, uint8** DataPtr, uint16* LenPtr)` |
| 41 | `EthSwt_EthTxFinishedIndication` | `void EthSwt_EthTxFinishedIndication(uint8 CtrlIdx, Eth_BufIdxType BufIdx)` |

### 4.16 Management Objects

| # | Function | Signature |
|---|----------|-----------|
| 42 | `EthSwt_GetRxMgmtObject` | `Std_ReturnType EthSwt_GetRxMgmtObject(uint8 SwitchIdx, uint8* DataPtr, uint16* LenPtr)` |
| 43 | `EthSwt_GetTxMgmtObject` | `Std_ReturnType EthSwt_GetTxMgmtObject(uint8 SwitchIdx, Eth_BufIdxType BufIdx, uint8** MgmtInfoPtr, uint16* LenPtr)` |

### 4.17 Configuration Data

| # | Function | Signature |
|---|----------|-----------|
| 44 | `EthSwt_GetCfgDataRaw` | `Std_ReturnType EthSwt_GetCfgDataRaw(uint8 SwitchIdx, uint8* DataPtr, uint16* LenPtr)` |
| 45 | `EthSwt_GetCfgDataInfo` | `Std_ReturnType EthSwt_GetCfgDataInfo(uint8 SwitchIdx, EthSwt_CfgDataInfoType* CfgDataInfoPtr)` |

### 4.18 FIFO Buffer

| # | Function | Signature |
|---|----------|-----------|
| 46 | `EthSwt_GetMaxFIFOBufferFillLevel` | `Std_ReturnType EthSwt_GetMaxFIFOBufferFillLevel(uint8 SwitchIdx, uint32* FillLevelPtr)` |

---

## 5. Sources

- [AUTOSAR SWS Ethernet Interface (R22-11)](https://www.autosar.org/fileadmin/standards/R22-11/CP/AUTOSAR_SWS_EthernetInterface.pdf)
- [AUTOSAR SWS Ethernet Interface (R24-11)](https://www.autosar.org/fileadmin/standards/R24-11/CP/AUTOSAR_CP_SWS_EthernetInterface.pdf)
- [AUTOSAR SWS Ethernet Driver (R22-11)](https://www.autosar.org/fileadmin/standards/R22-11/CP/AUTOSAR_SWS_EthernetDriver.pdf)
- [AUTOSAR SWS Ethernet Transceiver Driver (R23-11)](https://www.autosar.org/fileadmin/standards/R23-11/CP/AUTOSAR_CP_SWS_EthernetTransceiverDriver.pdf)
- [AUTOSAR SWS Ethernet Switch Driver (R23-11)](https://www.autosar.org/fileadmin/standards/R23-11/CP/AUTOSAR_CP_SWS_EthernetSwitchDriver.pdf)
- [Open-source EthIf.h — leduynguyen/My_AUTOSAR_Project (GitHub)](https://github.com/leduynguyen/My_AUTOSAR_Project/blob/master/MCAL/core/include/EthIf.h)
- [TI MCUSW Eth Driver API Reference](https://software-dl.ti.com/jacinto7/esd/processor-sdk-rtos-j7200/08_04_00_04/exports/docs/mcusw/mcal_drv/docs/drv_docs/group__MCAL__ETH__API.html)
- [TI MCAL EthTrcv API Reference](https://software-dl.ti.com/mcu-plus-sdk/esd/PLATFORM_SW_MCAL/AM62xx/09.02.00.00/group__MCAL__ETHTRCV__API.html)
