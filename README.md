# ProWaveDAQ-Python-Package-Unit

在終端機輸入標籤後，以 Modbus RTU 讀取 ProWaveDAQ 三軸振動感測器，並依時間分檔存成 CSV。

這是早期版本。新專案請改用 [prowavedaq-monitor](https://github.com/JW-Albert/prowavedaq-monitor)，
它加上了網頁圖表、SQL 上傳，以及依樣本數推算的時間戳。

## 驗證狀態

**尚未驗證。** 本 repo 沒有實機測試紀錄。`main.py` 開頭也註明「數據點數不準確」這個已知問題。

## 快速開始

需要 Linux、Python 3.10 以上，以及接在 USB 序列轉接器上的感測器。

```bash
git clone https://github.com/JW-Albert/ProWaveDAQ-Python-Package-Unit.git && cd ProWaveDAQ-Python-Package-Unit
python3 -m venv venv && source venv/bin/activate
pip install "pymodbus>=3.6.0" "pyserial>=3.5"
sudo usermod -aG dialout "$USER"        # 序列埠權限，執行後需重新登入
python main.py
```

請不要使用 `pip install -r requirements.txt` 或 `deploy.sh`：`requirements.txt` 要求
`pyserial>=3.5.1`，但 PyPI 上最新的版本是 3.5，因此安裝會失敗。

輸入標籤後開始採集。按 `Q` 結束這次採集並回到標籤輸入，在標籤處輸入 `exit` 則結束程式。

## 硬體與設定

感測器以 RS-485 轉 USB 連接，使用 Modbus RTU，3,000,000 baud、8N1。廠商的通訊說明見 repo 根目錄的 PDF。

| 檔案 | 欄位 | repo 內的值 | 說明 |
|---|---|---|---|
| `API/ProWaveDAQ.ini` | `serialPort` | `/dev/ttyUSB0` | 序列埠 |
| | `baudRate` | `3000000` | 鮑率 |
| | `sampleRate` | `7812` | 每軸取樣率（Hz） |
| | `slaveID` | `1` | 目前沒有作用，新版 pymodbus 一律使用 ID 1 |
| `API/Master.ini` | `second` | `5` | 每個 CSV 檔的長度（秒） |

請勿在數值後面加上註解，解析時會被當成數值的一部分。

## 輸出

```text
output/ProWaveDAQ/<YYYYMMDDHHMMSS>_<標籤>/<YYYYMMDDHHMMSS>_<標籤>_001.csv
```

欄位為 `Timestamp`、`Channel_1`、`Channel_2`、`Channel_3`，數值單位為 g（16 位元原始值 / 8192）。

## 架構

```mermaid
flowchart LR
    S["感測器 FIFO"] -->|Modbus RTU| R["讀取執行緒<br/>prowavedaq.py"]
    R --> Q["佇列<br/>1,000 個區塊"]
    Q --> M["主迴圈<br/>main.py"] --> F["CSV 檔<br/>csv_writer.py"]
```

讀取在獨立的執行緒進行，寫檔變慢時由佇列吸收。代價是佇列滿了會丟棄最舊的區塊，而且不會留下紀錄。

## 限制

- 同一個區塊（最多 41 個樣本）的每一列時間戳都相同，是寫入檔案的時間，不是取樣時間。
- 按下 `Q` 時，佇列中還沒寫入的資料會遺失。
- 連續 5 次讀取錯誤後停止讀取，但畫面仍停在採集狀態，需要自行按 `Q`。
- 鍵盤操作使用 `termios`，因此不支援 Windows。

## 授權

本 repo 目前沒有 LICENSE 檔。廠商 PDF 為第三方內容。
