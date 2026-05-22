## 🛠️ 第一類：螢幕與記憶體控制、系統控制
這些功能用來控制主控台畫面的外觀（如清除畫面、換行）、讓程式暫停，或是檢查暫存器的即時狀態（除錯超好用）。

| 副程式名稱 | 功能英文說明 | 中文白話文解釋 | 實用小秘訣 / 備註 |
| :--- | :--- | :--- | :--- |
| **Clrscr** | Clears console, locates cursor at upper left | **清除整個螢幕**，並把游標移到左上角 (0,0) 的位置。 | 想要畫面乾淨時一開頭就呼叫它。 |
| **Crlf** | Writes end of line sequence to standard output | **換行**（游標跳到下一行開頭）。 | 相當於 C++ 的 `endl` 或 `\n`。 |
| **Delay** | Pauses program execution for *n* millisecond | **讓程式暫停**指定的時間。 | 參數傳入 `EAX`，單位是毫秒（1000 = 1 秒）。 |
| **DumpRegs** | Displays general-purpose registers and flags | 一秒**印出所有通用暫存器和 Flags**目前的值（16進位）。 | **寫作業除錯的最強神器**，看值有沒有算錯。 |
| **DumpMem** | Writes block of memory to standard output in hex | **印出某一段記憶體區塊**的二進位原始資料（16進位顯示）。 | 除錯時用來看陣列或字串在記憶體的長相。 |
| **GetDateTime** | Gets the current date and time from the system | **獲取系統目前的日期與時間**。 | 用來做時間記錄。 |
| **GetMaxXY** | Gets number of cols, rows in console window buffer | **取得視窗的最大邊界**（共有幾行、幾列）。 | 回傳在 `EAX` (列數) 和 `EDX` (行數)。 |
| **GetMseconds** | Returns milliseconds elapsed since midnight | **取得從午夜 12 點到現在過了幾毫秒**。 | 常拿來計算某段程式碼跑了多久（測效能）。 |
| **WaitMsg** | Displays message, waits for Enter key to be pressed | 顯示「Press any key to continue...」，**等待使用者按鍵才繼續**。 | 防止程式一跑完視窗就瞬間自動關閉。 |

---

## 🎨 第二類：顏色與彈出視窗控制

| 副程式名稱 | 功能英文說明 | 中文白話文解釋 | 實用小秘訣 / 備註 |
| :--- | :--- | :--- | :--- |
| **GetTextColor** | Returns active foreground and background text colors | **取得目前文字的前景色與背景色**。 | 回傳值會放在 `EAX`。 |
| **SetTextColor** | Sets foreground and background colors | **設定接下來要印的文字顏色和背景色**。 | 參數放 `EAX`（例如：可以用它印出紅底白字）。 |
| **Gotoxy** | Locates cursor at row and column on the console | **重新定位游標位置**（你想把字印在螢幕哪個座標）。 | **重要：DH 放橫軸 (row)，DL 放縱軸 (col)**。 |
| **MsgBox**<br>**MsgBoxAsk** | Display popup message boxes | **彈出 Windows 的提示視窗**或詢問視窗（有是/否按鈕）。 | 讓控制台程式也能彈出精美圖形小視窗。 |

---

## 🎲 第三類：隨機亂數功能

| 副程式名稱 | 功能英文說明 | 中文白話文解釋 | 實用小秘訣 / 備註 |
| :--- | :--- | :--- | :--- |
| **Randomize** | Seeds the random number generator | **設定亂數種子**。 | **寫亂數前必須呼叫一次**，否則每次開程式隨機數都一樣。 |
| **Random32** | Generates 32-bit pseudorandom integer | **隨機產生一個 32 位元的超大整數**（範圍從 0 到 `FFFFFFFFh`）。 | 產生的亂數會自動存在 `EAX`。 |
| **RandomRange** | Generates a pseudorandom integer within a specified range | **產生指定範圍內的隨機整數**。 | 參數 `EAX` 傳入上限。例如 `EAX=10`，會產生 `0~9` 的亂數。 |

---

## ⌨️ 第四類：讀取輸入 (Read 系列)
這些是用來**接收鍵盤打字**的功能。

| 副程式名稱 | 功能英文說明 | 中文白話文解釋 | 實用小秘訣 / 備註 |
| :--- | :--- | :--- | :--- |
| **ReadChar** | Reads a single character from standard input | **讀取鍵盤輸入的一個字元**。 | 不需要按 Enter，按下去那瞬間字元就進到 `AL` 了。 |
| **ReadDec** | Reads 32-bit unsigned decimal integer | **讀取一個「無號正整數」**。 | 使用者打完按 Enter，數值存入 `EAX`。 |
| **ReadHex** | Reads 32-bit hexadecimal integer | **讀取一個「16 進位整數」**（例如輸入 `1A`）。 | 自動轉成數字存入 `EAX`。 |
| **ReadInt** | Reads 32-bit signed decimal integer | **讀取一個「有正負號的整數」**（可以輸入負數）。 | 使用者打完按 Enter，數值存入 `EAX`。 |
| **ReadKey** | Reads character from keyboard input buffer | **檢查鍵盤有沒有被按下**（非阻塞式讀取）。 | 用來做遊戲時偵測玩家有沒有按方向鍵。 |
| **ReadString** | Reads string from standard input, terminated by [Enter] | **讀取一整串字串**，直到按下 Enter 為止。 | 實際輸入字數會回傳在 `EAX`。 |

---

## 🖨️ 第五類：螢幕輸出 (Write 系列)
這些是用來**把資料印在螢幕上**的功能。

| 副程式名稱 | 功能英文說明 | 中文白話文解釋 | 實用小秘訣 / 備註 |
| :--- | :--- | :--- | :--- |
| **WriteChar** | Writes a single character to standard output | **在螢幕上印出一個字元**。 | 要印的字元要先放進 `AL` 暫存器。 |
| **WriteDec** | Writes unsigned 32-bit integer in decimal format | **以十進位印出一個「無號正整數」**。 | 要印的數字先放進 `EAX`。 |
| **WriteInt** | Writes signed 32-bit integer in decimal format | **以十進位印出一個「有正負號的整數」**（正數會自動補 `+` 號）。 | 要印的數字先放進 `EAX`。 |
| **WriteHex** | Writes an unsigned 32-bit integer in hexadecimal format | **以 16 進位格式印出數字**。 | 要印的數字先放進 `EAX`。 |
| **WriteHexB** | Writes byte, word, or doubleword in hexadecimal format | **以指定大小（Byte/Word/Dword）的 16 進位格式印出**。 | 比 `WriteHex` 更靈活，可以只印 2 位數或 4 位數。 |
| **WriteBin** | Writes unsigned 32-bit integer in ASCII binary format | **以 2 進位格式（全 0 和 1）印出數字**。 | 想看某個數字的二進位長相時超好用（放 `EAX`）。 |
| **WriteBinB** | Writes binary integer in byte, word, or doubleword format | **以指定大小的 2 進位格式印出**。 | 可以限制只印出 8 個或 16 個二進位位元。 |
| **WriteString** | Writes null-terminated string to console window | **在螢幕上印出一整串字串**。 | **重要：要印的字串記憶體位址（OFFSET）要先放進 `EDX`**。 |

---

## 🔤 第六類：字串處理與轉換功能 (Str/Parse 系列)

| 副程式名稱 | 功能英文說明 | 中文白話文解釋 | 實用小秘訣 / 備註 |
| :--- | :--- | :--- | :--- |
| **Str_compare** | Compares two strings | **比較兩個字串的大小/是否相同**。 | 相當於 C 語言的 `strcmp`。 |
| **Str_copy** | Copies a source string to a destination string | **把 A 字串複製一份到 B 字串**。 | 相當於 C 語言的 `strcpy`。 |
| **StrLength** | Returns length of a string | **計算字串的長度（字數）**。 | 長度數完後會回傳在 `EAX`。 |
| **Str_trim** | Removes unwanted characters from a string | **剔除字串尾端多餘的特定字元**（如空白或換行）。 | 常用來清理乾淨輸入的字串。 |
| **Str_ucase** | Converts a string to uppercase letters | **把整串字串全部變成「大寫字母」**。 | 小寫寫進去，大寫變出來。 |
| **ParseDecimal32**| Converts unsigned integer string to binary | **把字串型態的數字變成真的無號數字**（例：`"123"` -> `123`）。 | 轉換後的純數字會放入 `EAX`。 |
| **ParseInteger32**| Converts signed integer string to binary | **把字串型態的數字變真的有號數字**（支援負數字串）。 | 轉換後的純數字會放入 `EAX`。 |

---

## 💾 第七類：檔案操作與錯誤處理 (File 系列)

| 副程式名稱 | 功能英文說明 | 中文白話文解釋 | 實用小秘訣 / 備註 |
| :--- | :--- | :--- | :--- |
| **OpenInputFile** | Opens existing file for input | **打開一個已經存在的檔案**準備讀取。 | 成功後會拿到檔案控制權（Handle）。 |
| **CreateOutputFile**| Creates new disk file for writing in output mode | **建立一個全新的檔案**準備寫入資料。 | 如果本來有同名檔案會被覆蓋。 |
| **ReadFromFile** | Reads input disk file into buffer | **從打開的檔案裡讀取資料**到緩衝區中。 | 用來讀取文字檔內容。 |
| **WriteToFile** | Writes buffer to output file | **把記憶體資料寫進檔案裡**存檔。 | 用來把結果寫出成檔案。 |
| **CloseFile** | Closes an open disk file | **關閉打開的檔案**。 | 檔案用完一定要 Close，不然資料會遺失或被鎖定。 |
| **WriteWindowsMsg**| Displays most recent error message generated by MS-Windows | **印出 Windows 系統最近一次發生的錯誤訊息**。 | 當檔案開失敗或爆掉時，呼叫它來看看到底哪裡出錯。 |
