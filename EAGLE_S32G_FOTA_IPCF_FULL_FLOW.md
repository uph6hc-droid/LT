# Eagle S32G - Luồng FOTA, IPCF, UDS và DTC

Tài liệu tổng hợp luồng từ VDI/cloud đến ECU và luồng phản hồi ngược trở lại.

## 1. Sơ đồ tổng thể

```mermaid
flowchart LR
    VDI[VDI / OTA UI] -->|gRPC| DB[Kuksa Databroker]
    DB --> OTA[OTA Client]
    OTA -->|IPC| ROUTER[IPC Router]
    ROUTER --> FM[FOTA Manager - A53]
    FM -->|IPC| FMasterA[FOTA Master - A53]

    FMasterA -->|IPC/FOTA request| IPMP[IPCF Proxy - A53]
    IPMP <-->|S32G IPCF| IPUC[IPCF Proxy - M7]
    IPUC --> DCMAPP[DCM App - M7]
    DCMAPP --> DCM[DCM]
    DCM --> CANTP[CanTP]
    CANTP --> CAN[CAN]
    CAN --> ECU[ECU]

    ECU -->|UDS response| CAN
    CAN --> CANTP
    CANTP --> DCM
    DCM --> DCMAPP
    DCMAPP --> IPUC
    IPUC --> IPMP
    IPMP --> FMasterA
```

## 2. Các ứng dụng chính

| Ứng dụng | Core | Vai trò |
|---|---|---|
| VDI/OTA UI | RPi/A53 | Người dùng yêu cầu update |
| OTA Client | A53 | Nhận package và thông tin update từ cloud |
| Kuksa Databroker | A53 | Lưu signal/command trạng thái update |
| IPC Router | A53 | Định tuyến message giữa các app A53 |
| FOTA Manager | A53 | Quản lý download, status, rollback và update state |
| FOTA Master | A53 | Điều phối flash, đọc XML và tạo UDS request |
| IPCF Proxy | A53/M7 | Chuyển app message qua IPCF |
| DCM App | M7 | Nhận UDS request và chuyển đến DCM |
| DCM | M7 | Chuyển service UDS thành PDU |
| CanTP | M7 | Chia/gộp PDU thành CAN frame |
| CAN/FlexCAN | M7/ECU | Truyền frame trên bus |
| ECU | ECU | Thực thi UDS và gửi positive/negative response |
| Data-Aggregation | A53/M7 | Thu thập DTC và upload lên cloud |

## 3. Luồng bắt đầu FOTA

```text
VDI
→ OTA/VDI request
→ Kuksa Databroker
→ OTA Client
→ IPC Router
→ FOTA Manager
→ FOTA Master A53
```

FOTA Manager xác định package đã tải và gửi yêu cầu bắt đầu flash tới FOTA Master.

Khi request flash được nhận:

```text
FOTA Manager
→ source: APP_MP_FOTA_MANAGER
→ destination: APP_MP_FOTA_MASTER
```

FOTA Master chuyển state machine:

```text
IDLE
→ READ_FW
→ FLASH_FW
```

Trong `READ_FW`, FOTA Master đọc:

- flash data: nội dung firmware/HEX;
- flash method: thứ tự các UDS routine;
- flash session: ECU và flash method tương ứng;
- address và size của firmware.

Trong `FLASH_FW`, FOTA Master theo dõi:

- ECU đang xử lý;
- service hiện tại;
- kích thước firmware;
- lượng firmware đã truyền;
- max block length;
- waiting response.

## 4. FOTA Master tạo UDS request

Payload IPCF ứng dụng được đóng gói:

```text
[ECU ID][UDS SID][length high][length low][payload]
```

Ví dụ:

```text
[00][34][00][00]
```

- `00`: ECU ID;
- `34`: SID RequestDownload;
- `00 00`: payload length là 0.

Request được gửi tới:

```text
Destination: APP_UC_DCM_APP
```

Các SID điển hình:

| SID | Tên | Vai trò trong FOTA |
|---|---|---|
| `0x10` | DiagnosticSessionControl | Mở Programming/Extended Session |
| `0x11` | ECUReset | Reset ECU |
| `0x27` | SecurityAccess | Request seed và gửi key |
| `0x31` | RoutineControl | Erase, verify hoặc activate routine |
| `0x34` | RequestDownload | Yêu cầu ECU chuẩn bị nhận firmware |
| `0x36` | TransferData | Truyền từng block firmware |
| `0x37` | RequestTransferExit | Kết thúc truyền dữ liệu |
| `0x3E` | TesterPresent | Giữ diagnostic session |

## 5. IPCF A53 sang M7

```text
FOTA Master A53
→ CMsgTransceiver A53
→ IPCF Proxy A53
→ IPCF S32G
→ IPCF ring buffer M7
→ M7 MsgTransceiver
→ IPCF Proxy M7
→ DCM App M7
```

IPCF frame ứng dụng chứa:

- Source app ID;
- Destination app ID;
- Data length;
- Payload;
- START và END frame markers.

Trong M7, `IPCFProxy_onMessage()` kiểm tra destination:

- `APP_UC_DCM_APP`: gọi `dcm_app_onMessage()`;
- `APP_UC_DATA_AGGREGATION`: gọi `data_aggr_onMessage()`;
- App thuộc M7 khác: chuyển tới app tương ứng;
- App thuộc A53: forward về IPCF A53.

## 6. M7 DCM App nhận request

`dcm_app_onMessage()` kiểm tra:

```text
Source:      APP_MP_FOTA_MASTER
Destination: APP_UC_DCM_APP
```

Sau đó lấy:

- ECU ID;
- SID;
- payload size;
- payload data.

Request được lưu trong:

```c
s_stRequest[ECU_ID].ui8RequestFlag
s_stRequest[ECU_ID].ui8SID
s_stRequest[ECU_ID].ui16DataSize
s_stRequest[ECU_ID].p_data
```

Khi `dcm_app_main()` chạy:

```text
ui8RequestFlag == 1
→ Handle_Diag_Request()
→ dcm_sendrequest()
→ cantp_transmit()
→ can_transmit()
→ ECU
```

Nếu request chưa được gửi do DCM hoặc CanTP đang bận, `ui8RequestFlag` được giữ để thử lần chạy kế tiếp.

## 7. DCM và CanTP gửi xuống CAN

`dcm_sendrequest()` ánh xạ ECU ID sang TX PDU ID và gọi hàm tương ứng với SID:

- `dcm_sendrequest_10()`;
- `dcm_sendrequest_11()`;
- `dcm_sendrequest_14()`;
- `dcm_sendrequest_19()`;
- `dcm_sendrequest_22()`;
- `dcm_sendrequest_27()`;
- `dcm_sendrequest_31()`;
- `dcm_sendrequest_34()`;
- `dcm_sendrequest_36()`;
- `dcm_sendrequest_37()`;
- `dcm_sendrequest_3E()`.

CanTP đóng gói UDS PDU:

- Single Frame khi payload nhỏ;
- First Frame và Consecutive Frame khi payload lớn;
- Flow Control được xử lý khi ECU yêu cầu.

Khi request được tiếp nhận, DCM đặt ECU sang trạng thái `DCM_BUSY`.

`can_main()` poll:

- FlexCAN mailbox nhận;
- FlexCAN mailbox truyền;
- CAN_ZONE, CAN_DNOX và CAN_DUMMY.

## 8. ECU response

ECU response đi theo đường ngược:

```text
ECU
→ CAN
→ FlexCAN RX
→ can_main()
→ cantp_main()
→ dcm_rxindication()
→ DCM response parser
→ dcm_app_onDiagEvent()
```

Response IPCF được đóng gói:

```text
[ECU ID][UDS SID][positive/negative][length high][length low][data]
```

- `positive/negative = 0`: positive response;
- `positive/negative khác 0`: negative response;
- `0x78`: response pending, ECU chưa hoàn thành thao tác.

Ví dụ response `0x34` RequestDownload chứa:

- length format identifier;
- max number of block length.

FOTA Master lấy max block length để chia firmware:

```text
block size = maxNumberOfBlockLength - 2
```

`-2` là không gian dành cho SID `0x36` và block sequence counter trong PDU.

## 9. Response từ M7 về FOTA Master A53

```text
M7 DCM App
→ IPCFProxy_sendMessage()
→ M7 IPCF
→ A53 IPCF
→ CFotaMaster::onMessage()
→ CStateFlashFw::onMessage()
```

Địa chỉ response:

```text
Source:      APP_UC_DCM_APP
Destination: APP_MP_FOTA_MASTER
```

A53 lưu response:

- ECU ID;
- SID;
- positive/negative status;
- response length;
- response data.

Trong `CStateFlashFw::handle()`:

- Positive response: gửi service tiếp theo.
- Negative `0x78`: giữ và chờ ECU xử lý.
- Negative khác: hủy hoặc quay về Idle.
- SID `0x34`: lấy max block length.
- SID `0x36`: truyền block firmware kế tiếp.
- Khi hoàn thành: chuyển session/ECU hoặc Idle.

## 10. Một chuỗi flash điển hình

```text
FOTA Master A53
→ 0x10 DiagnosticSessionControl
→ ECU positive

→ 0x27 SecurityAccess
→ ECU seed/key
→ ECU positive

→ 0x31 RoutineControl Erase
→ ECU positive

→ 0x34 RequestDownload
→ ECU trả max block length
→ FOTA Master

→ 0x36 TransferData block 1
→ ECU positive

→ 0x36 TransferData block 2
→ ECU positive

→ 0x36 TransferData block n
→ ECU positive

→ 0x37 RequestTransferExit
→ ECU positive

→ 0x31 Check/Activate routine
→ ECU positive

→ 0x11 ECUReset
→ ECU
```

Firmware không được gửi nguyên trong một IPCF frame. Mỗi block `0x36` được gửi riêng và chỉ gửi block kế tiếp sau khi có response positive.

## 11. Data-Aggregation và DTC

DTC là Diagnostic Trouble Code: mã lỗi do ECU phát hiện và lưu.

Ví dụ:

```text
P0605
P0301
U0121
```

A53 Data-Aggregation nhận lệnh Read/Clear DTC từ cloud và gửi tới M7:

```text
Source:      APP_MP_DATA_AGGREGATION
Destination: APP_UC_DATA_AGGREGATION
```

Trên M7:

- ECU ID `5`: Read DTC;
- ECU ID `132`: Clear DTC, vì `132 = 5 + 127`.

### Read DTC

```text
A53 Data-Aggregation
→ IPCF: ECU ID 5
→ M7 Data-Aggregation
→ UDS SID 0x19
→ DCM
→ CanTP
→ CAN
→ ECU
```

ECU response đi ngược:

```text
ECU
→ CAN
→ CanTP
→ DCM
→ dtc_callback()
→ dtcData
→ check_and_sendDtc()
→ IPCF
→ A53 Data-Aggregation
→ Cloud
```

`dtc_callback()`:

- kiểm tra SID `0x19`;
- copy DTC response vào `dtcData.dtcCode`;
- lưu `dtcDatalen`;
- đặt `dtcData.isDataReady = 1`.

`check_and_sendDtc()`:

- kiểm tra `isDataReady`;
- gửi tới `APP_MP_DATA_AGGREGATION`;
- đặt `isDataReady = 0`.

### Clear DTC

```text
A53 Data-Aggregation
→ IPCF: ECU ID 132
→ M7 Data-Aggregation
→ UDS SID 0x14
→ CAN
→ ECU
```

Clear request sử dụng:

```text
GroupOfDTC = FF FF FF
```

để yêu cầu xóa toàn bộ DTC.

## 12. Sự khác nhau giữa FOTA Master A53 và M7

### FOTA Master A53

Trong `src/a53/fota-master`:

- nhận yêu cầu từ FOTA Manager;
- đọc XML và firmware;
- điều phối state flash;
- tạo UDS request;
- nhận UDS response;
- quyết định block firmware tiếp theo.

Đây là implementation điều phối FOTA chính trong kiến trúc.

### FOTA Master M7

Trong `src/uc/.../src/fota-master.c`:

- quản lý trạng thái reprogram từng ECU;
- kết nối Storage Proxy;
- đọc firmware/hex;
- thực hiện chuỗi reprogram mức thấp;
- gửi trạng thái kết quả về FOTA Manager A53.

Trong `main.c` hiện tại, `fota_master_init()` và `fota_master_run()` đang bị tắt. Luồng đang phát triển dùng FOTA Master A53 tạo request UDS và M7 DCM App chuyển sang CAN.

## 13. Luồng tối thiểu cho FOTA

```text
FOTA Manager A53
→ FOTA Master A53
→ IPCF Proxy A53
→ IPCF
→ IPCF Proxy M7
→ DCM App M7
→ DCM
→ CanTP
→ CAN
→ ECU
→ CAN
→ CanTP
→ DCM
→ DCM App M7
→ IPCF Proxy M7
→ IPCF
→ IPCF Proxy A53
→ FOTA Master A53
```

Đường bắt buộc:

- IPCF Proxy A53;
- IPCF Proxy M7;
- IPCF M7 ring buffer/transceiver;
- DCM App M7;
- DCM;
- CanTP;
- CAN/FlexCAN;
- ECU.

Data-Aggregation không bắt buộc để flash firmware. Nó bắt buộc khi cần DTC/read/clear/upload cloud.

## 14. Scheduler và thứ tự vòng lặp M7

Scheduler phải chạy trước IPCF Proxy:

```c
sched_init();
IPCFProxy_init();
```

Sau `IPCFProxy_init()`, transceiver tự đăng ký task `_msgXcvrTask()` chu kỳ `5 ms`.

Thứ tự chính nên là:

```text
sched_execute()       // chạy task và đọc IPCF
dcm_app_main()        // gửi DCM request đã nhận từ A53
can_main()            // poll FlexCAN receive/transmit
cantp_main()          // xử lý CanTP receive/transmit
check_and_sendDtc()   // forward DTC sẵn sàng sang A53
IPCFProxy_run()       // gửi heartbeat PING theo chu kỳ
```

Lưu ý:

- `l_ui32Time++` không tạo chu kỳ thời gian chính xác;
- `IPCFProxy_run()` là heartbeat, không là task nhận IPCF;
- `_msgXcvrTask()` là task nhận và parser frame;
- `dcm_app_main()` tạo DCM request; không thực hiện TX trực tiếp;
- `cantp_main()` tạo và xử lý CAN TP PDU;
- `can_main()` đọc/ghi FlexCAN mailbox;
- `check_and_sendDtc()` chỉ forward DTC khi `isDataReady == 1`.

## 15. Sơ đồ luồng FOTA từng bước

```mermaid
sequenceDiagram
    participant VDI as VDI/OTA
    participant FM as FOTA Manager A53
    participant MA as FOTA Master A53
    participant MP as IPCF Proxy A53
    participant UM as IPCF Proxy M7
    participant DA as DCM App M7
    participant DCM as DCM/CanTP
    participant ECU as ECU

    VDI->>FM: Request update
    FM->>MA: Start flash/XML path
    MA->>MA: Parse XML and firmware

    loop For each UDS request
        MA->>MP: APP_UC_DCM_APP payload
        MP->>UM: IPCF frame
        UM->>DA: dcm_app_onMessage
        DA->>DCM: dcm_sendrequest
        DCM->>ECU: UDS PDU/CAN
        ECU-->>DCM: Positive/Negative Response
        DCM-->>DA: response_st
        DA-->>UM: APP_MP_FOTA_MASTER response
        UM-->>MP: IPCF response
        MP-->>MA: FOTA Master response
        MA->>MA: Update state and send next service/block
    end
```

## 16. Sơ đồ luồng DTC

```mermaid
sequenceDiagram
    participant Cloud
    participant DA53 as Data-Aggregation A53
    participant MP as IPCF Proxy A53
    participant UM as IPCF Proxy M7
    participant DM7 as Data-Aggregation M7
    participant DCM as DCM/CanTP
    participant ECU

    Cloud->>DA53: READ_DTC / CLEAR_DTC
    DA53->>MP: ECU ID = 5 or 132
    MP->>UM: IPCF frame APP_UC_DATA_AGGREGATION
    UM->>DM7: data_aggr_onMessage

    alt Read DTC
        DM7->>DCM: UDS 0x19
    else Clear DTC
        DM7->>DCM: UDS 0x14
    end

    DCM->>ECU: CAN frame
    ECU-->>DCM: DTC/clear response
    DCM-->>DM7: DCM callback
    DM7-->>UM: IPCF DTC data
    UM-->>MP: IPCF response
    MP-->>DA53: DTC data
    DA53-->>Cloud: DTC response JSON
```
