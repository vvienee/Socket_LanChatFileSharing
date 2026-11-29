# Hướng dẫn Chi tiết Chạy thử & Kiểm thử Toàn bộ Chức năng (LAN Chat & File Sharing)

Tài liệu này hướng dẫn chi tiết từng bước để bạn chạy chương trình trên **2 máy tính khác nhau qua mạng LAN / Wi-Fi** (Phần 1), chạy nhiều cửa sổ trên **cùng 1 máy tính** (Phần 2 & 3), kịch bản kiểm thử **100% các chức năng & trường hợp lỗi** (Phần 4), và **hướng dẫn chi tiết bắt gói tin bằng Wireshark** phục vụ minh chứng Chương 5 báo cáo (Phần 5).

---

## Phần 1. Hướng dẫn Chi tiết Chạy Chương trình trên 2 Máy Tính Khác Nhau (Mạng LAN / Wi-Fi)

Để 2 máy tính (ví dụ **Máy 1 – Quan** và **Máy 2 – Minh**) tự tìm thấy nhau qua UDP Broadcast và nhắn tin/truyền file qua TCP, hãy làm đúng theo 5 bước dưới đây:

### Bước 1: Kết nối 2 máy vào cùng một mạng Wi-Fi / LAN (Lưu ý tránh AP Isolation)
1. Cho cả **Máy 1** và **Máy 2** kết nối vào **cùng một mạng Wi-Fi** (hoặc cắm chung một Switch/Router LAN).
2. **Mẹo quan trọng nếu dùng Wi-Fi trường học / quán cà phê:**
   - Nhiều mạng Wi-Fi công cộng bật tính năng **AP Isolation (Client Isolation)** chặn không cho các máy trong cùng Wi-Fi gửi gói tin trực tiếp cho nhau.
   - **Cách khắc phục chắc chắn 100%:** Dùng **Mobile Hotspot** trên điện thoại (hoặc bật *Mobile Hotspot* ngay trên Máy 1 trong *Settings -> Network & internet -> Mobile hotspot*), rồi cho máy kia bắt Wi-Fi Hotspot đó.
3. **Đặt chế độ mạng là Private Network trên Windows (Khuyên dùng):**
   - Vào **Settings -> Network & internet -> Wi-Fi -> bấm vào tên Wi-Fi đang kết nối**.
   - Chọn **Network profile type** là **Private network** (Mạng riêng tư) trên cả 2 máy để Windows dễ dàng cho phép giao tiếp nội bộ.

---

### Bước 2: Kiểm tra địa chỉ IP và kiểm tra thông mạng (`ping`) giữa 2 máy
1. Trên **cả 2 máy**, mở **PowerShell** và gõ:
   ```powershell
   ipconfig
   ```
2. Tìm mục **`Wireless LAN adapter Wi-Fi`** (hoặc `Ethernet adapter` nếu cắm dây) và ghi lại 2 thông số:
   - **`IPv4 Address`**: Ví dụ Máy 1 là `192.168.1.10`, Máy 2 là `192.168.1.20`.
   - **`Subnet Mask`**: Thường là `255.255.255.0`.
   - *(Từ 2 số trên, bạn cũng suy ra được **Địa chỉ Subnet Broadcast** của mạng mình bằng cách thay số cuối bằng `255`, ví dụ: `192.168.1.255`. Nếu dùng Hotspot điện thoại có IP `192.168.137.x` thì địa chỉ broadcast là `192.168.137.255`).*
3. Kiểm tra xem 2 máy đã nhìn thấy nhau ở tầng mạng chưa bằng lệnh `ping`:
   - Trên **Máy 1**, gõ: `ping 192.168.1.20` (thay bằng IP của Máy 2).
   - Trên **Máy 2**, gõ: `ping 192.168.1.10` (thay bằng IP của Máy 1).
   *(Lưu ý: Nếu `ping` báo Request timed out thì thường do Windows Firewall đang chặn hoặc Wi-Fi bị AP Isolation — sang Bước 3 sẽ mở Firewall).*

---

### Bước 3: Mở quyền Windows Firewall trên CẢ 2 MÁY (Bắt buộc)
Mặc định, Windows Defender Firewall sẽ chặn các gói tin UDP Broadcast cổng `9999` và kết nối TCP cổng `5000–5010` từ máy khác gửi tới.

Trên **cả Máy 1 và Máy 2**, hãy mở **PowerShell bằng quyền Quản trị viên (Run as Administrator)** và chạy 2 lệnh sau (chỉ cần chạy 1 lần duy nhất):

```powershell
New-NetFirewallRule -DisplayName "LAN Chat UDP 9999" -Direction Inbound -Protocol UDP -LocalPort 9999 -Action Allow
New-NetFirewallRule -DisplayName "LAN Chat TCP Ports" -Direction Inbound -Protocol TCP -LocalPort 5000-5010 -Action Allow
```

*(Hoặc khi bạn chạy chương trình Python lần đầu tiên, nếu Windows bật bảng hỏi **"Windows Security Alert - Allow Python to communicate on networks"**, hãy tích chọn cả **Private** và **Public** rồi bấm **Allow access**).*

---

### Bước 4: Chuẩn bị mã nguồn và môi trường trên Máy 2
Nếu **Máy 2** chưa có sẵn dự án, hãy copy toàn bộ thư mục dự án (hoặc clone repo rồi copy các file đã sửa ở local) sang Máy 2, sau đó mở PowerShell trong thư mục dự án trên Máy 2 và chạy:

```powershell
# 1. Tạo môi trường ảo mới trên Máy 2 (không dùng lại thư mục .venv copy từ Máy 1 vì đường dẫn Python mỗi máy khác nhau)
python -m venv .venv

# 2. Kích hoạt môi trường ảo
.\.venv\Scripts\Activate.ps1

# 3. Cài đặt thư viện PySide6
pip install -r requirements.txt
```

---

### Bước 5: Khởi chạy Chương trình trên 2 Máy

Mở PowerShell tại thư mục dự án trên từng máy:

#### Trên Máy 1 (Người dùng `Quan`):
```powershell
.\.venv\Scripts\python.exe main.py --name Quan --port 5000
```

#### Trên Máy 2 (Người dùng `Minh`):
```powershell
.\.venv\Scripts\python.exe main.py --name Minh --port 5000
```
*(Vì chạy trên 2 máy có 2 địa chỉ IP khác nhau nên cả 2 máy đều có thể dùng chung cổng TCP mặc định `--port 5000`, hoặc đặt `--port 5001`, `--port 5002` tùy ý).*

> **Mẹo xử lý khi máy có cài VirtualBox / VMware / Docker / Radmin VPN:**
> Trên các máy có cài máy ảo (VirtualBox Host-Only Adapter, VMware `VMnet1`/`VMnet8`, WSL), khi gửi tới địa chỉ mặc định `255.255.255.255`, Windows đôi khi phát gói tin UDP Broadcast ra card mạng ảo thay vì card Wi-Fi thật, dẫn đến 2 máy không thấy nhau.
>
> **Cách khắc phục ngay lập tức:** Truyền thêm tham số `--broadcast <Subnet_Broadcast_IP>` của mạng Wi-Fi (đã xem ở Bước 2, ví dụ `192.168.1.255`) để ép Windows phát đúng qua card Wi-Fi:
> ```powershell
> # Trên Máy 1 (ví dụ mạng Wi-Fi là 192.168.1.x):
> .\.venv\Scripts\python.exe main.py --name Quan --port 5000 --broadcast 192.168.1.255
>
> # Trên Máy 2:
> .\.venv\Scripts\python.exe main.py --name Minh --port 5000 --broadcast 192.168.1.255
> ```

#### (Tùy chọn) Mở thêm người dùng thứ 3 (`Huy`) trên Máy 1 hoặc Máy 2 để test kịch bản 3 người & Unread
Nếu bạn chỉ có 2 laptop nhưng muốn demo kịch bản 3 người dùng (đang chat với Minh thì Huy nhắn tin tới báo `unread`), bạn chỉ cần mở thêm 1 cửa sổ PowerShell thứ hai trên **Máy 2** với cổng TCP khác (`--port 5003`):
```powershell
.\.venv\Scripts\python.exe main.py --name Huy --port 5003 --broadcast 192.168.1.255
```

---

## Phần 2. Chạy nhanh bộ Kiểm thử Tự động (Self-Tests của 3 Thành viên)

Trước khi mở giao diện tương tác, bạn có thể chạy 3 lệnh kiểm thử tự động của 3 phân hệ tại một cửa sổ PowerShell ở thư mục gốc `D:\Socket\Socket_LanChatFileSharing`:

```powershell
# 1. Test Phân hệ A (SharedState, UDP Discovery, đổi status, timeout xóa peer):
.\.venv\Scripts\python.exe -m tests.mock_a_discovery --selftest

# 2. Test Phân hệ B (Framing chống dính gói UTF-8, gửi 50 tin nhắn + file 1MB song song, tự xóa file lỗi):
.\.venv\Scripts\python.exe -m tests.mock_b_protocol

# 3. Test Phân hệ C (33 kịch bản GUI PySide6, 7 lệnh slash command, gõ chữ không bị vỡ khi 20 tin nhắn đến):
.\.venv\Scripts\python.exe -m tests.mock_c_ui --selftest
```

---

## Phần 3. Khởi chạy 3 Người dùng (`Quan`, `Minh`, `Huy`) trên Cùng 1 Máy

Khi muốn tự test một mình trên 1 máy, bạn có **2 cách** để bật cùng lúc 3 cửa sổ ứng dụng:

### Cách 1: Bấm 1 nút trong VS Code (Nhanh nhất)
1. Mở thư mục dự án trong **VS Code**.
2. Nhấn tổ hợp phím `Ctrl + Shift + D` (mở tab **Run and Debug**).
3. Ở góc trên bên trái, chọn cấu hình **`Launch 3 Peers on 1 PC (Quan, Minh, Huy)`** (đã khai báo trong `.vscode/launch.json`).
4. Nhấn phím **`F5`** — 3 cửa sổ giao diện PySide6 của **Quan** (port `5001`), **Minh** (port `5002`), **Huy** (port `5003`) sẽ tự động bật lên.

### Cách 2: Mở 3 cửa sổ từ 1 lệnh PowerShell
Bạn có thể dán lệnh dưới đây vào **1 cửa sổ PowerShell** để bật cùng lúc 3 cửa sổ GUI độc lập:

```powershell
Start-Process .\.venv\Scripts\python.exe "-u main.py --name Quyên --port 5001 --broadcast 127.255.255.255"
Start-Process .\.venv\Scripts\python.exe "-u main.py --name Diễm --port 5002 --broadcast 127.255.255.255"
Start-Process .\.venv\Scripts\python.exe "-u main.py --name Phát  --port 5003 --broadcast 127.255.255.255"
```

---

## Phần 4. Kịch bản Kiểm thử Toàn bộ Chức năng (Áp dụng cho cả 2 Máy hoặc 1 Máy)

### Trường hợp 1: Tự động khám phá người dùng qua UDP & Lệnh `/list`, `/help`
1. **Quan sát lúc vừa mở các cửa sổ (`Quan`, `Minh`, `Huy`):**
   - Trong vòng **3 giây**, cột bên trái (**ONLINE USERS**) của mỗi máy sẽ tự động hiện ra các người dùng còn lại kèm chấm tròn màu xanh lá (`online`), địa chỉ IP thật của máy đó trong mạng LAN (ví dụ `192.168.1.20:5000`) và trạng thái.
   - Khung chat chính in dòng thông báo:
     - `[*] Minh is now online`
     - `[*] Huy is now online`
2. **Tại cửa sổ của `Quan` (Máy 1)**, gõ vào ô nhập liệu ở dưới cùng:
   ```text
   /help
   ```
   -> Khung chat in ra danh sách đầy đủ 7 lệnh được hỗ trợ.
3. Gõ tiếp:
   ```text
   /list
   ```
   -> Khung chat hiển thị bảng danh sách người dùng đang online được đánh số thứ tự `1`, `2`... kèm IP, cổng TCP và trạng thái.

---

### Trường hợp 2: Đổi trạng thái `online` / `away` (Gõ lệnh & Dùng chuột)
1. **Cách 1 (Gõ lệnh): Tại cửa sổ của `Minh` (Máy 2)**, gõ:
   ```text
   /status away
   ```
   - **Kết quả trên máy `Minh`:** Hộp chọn trạng thái ở góc trên bên trái của Minh tự động chuyển sang **`● away`**, thông báo `[*] Your status is now 'away' (broadcast via UDP).` hiện lên.
   - **Kết quả trên máy `Quan` (Máy 1):** Ngay lập tức (không cần đợi 3 giây), chấm tròn cạnh tên **Minh** trên Sidebar chuyển sang **màu cam/vàng** và hiện chữ `... · away`.
2. **Cách 2 (Dùng chuột): Tại cửa sổ của `Minh` (Máy 2)**, bấm vào hộp chọn trạng thái góc trên bên trái, đổi từ `● away` về **`● online`**.
   - **Kết quả:** Trên cửa sổ `Quan` (Máy 1), chấm tròn của Minh lập tức chuyển lại thành **màu xanh lá**.

---

### Trường hợp 3: Mở kết nối TCP Chat 2 chiều (`/chat <số>`, `/chat <tên>`, Click chuột)
1. **Tại cửa sổ của `Quan` (Máy 1)**, mở cuộc trò chuyện với **Minh (Máy 2)** bằng 1 trong 3 cách:
   - Gõ `/chat Minh` (hoặc `/chat minh` không phân biệt hoa thường), **HOẶC**
   - Gõ `/chat 1` (số thứ tự của Minh trong `/list`), **HOẶC**
   - Dùng chuột **click trực tiếp vào dòng `Minh`** trên Sidebar bên trái.
2. **Kết quả trên cửa sổ `Quan`:**
   - Tiêu đề phía trên đổi thành **`Chatting with Minh`**, nút đỏ **`Leave (/leave)`** và nút **`Send File...`** sáng lên.
   - Dòng `Minh` trên Sidebar có gắn nhãn màu xanh dương **`chat`**.
3. **Nhắn tin qua lại 2 chiều (có tiếng Việt UTF-8):**
   - Tại cửa sổ **`Quan` (Máy 1)**, nhập rồi nhấn Enter:
     ```text
     Xin chào Minh, bạn nhận được tiếng Việt có dấu rõ chứ?
     ```
   - **Tại cửa sổ `Minh` (Máy 2)** (lúc này Minh chưa chọn chat với ai):
     - Khung chat của Minh hiện thông báo: `[*] New message from Quan (1 unread).`
     - Trên Sidebar của Minh, cạnh tên **Quan** xuất hiện **badge tròn màu đỏ ghi số `1`**.
   - **Tại cửa sổ `Minh` (Máy 2)**, click vào tên **Quan** trên Sidebar (hoặc gõ `/chat Quan`):
     - Badge đỏ số `1` biến mất (về 0).
     - Khung chat của Minh hiển thị vạch ngăn màu đỏ **`──── 1 unread ────`** ngay phía trên tin nhắn của Quan.
   - **Tại cửa sổ `Minh` (Máy 2)**, gõ trả lời:
     ```text
     Mình nhận được rồi Quân ơi!
     ```
     -> Tin nhắn hiện ngay lập tức trên cửa sổ của **Quan (Máy 1)** vì cả hai đang cùng trong phòng chat của nhau.
4. **Thử phím mũi tên Lên / Xuống (`↑` / `↓`):**
   - Tại ô nhập liệu của `Quan`, nhấn phím mũi tên **`↑`** trên bàn phím -> gọi lại các câu/lệnh vừa gõ trước đó giống hệt Terminal.

---

### Trường hợp 4: Người thứ 3 (`Huy`) nhắn tin xen vào & Bộ đếm Unread
*(Hiện tại **Quan** và **Minh** đang ở trong khung chat với nhau).*
1. **Chuyển sang cửa sổ của `Huy`:**
   - Gõ `/chat Quan` (hoặc click vào **Quan** trên Sidebar của Huy).
   - Gửi liên tiếp 2 tin nhắn cho Quan:
     ```text
     Quân ơi, cấu hình router xong rồi nhé!
     ```
     ```text
     Tí nữa kiểm tra giúp mình nha.
     ```
2. **Quan sát trên cửa sổ của `Quan` (đang chat với Minh):**
   - Nội dung tin nhắn của Huy **KHÔNG** bị trộn vào cuộc trò chuyện với Minh.
   - Thay vào đó, chỉ có 2 dòng thông báo hệ thống nhẹ nhàng:
     - `[*] New message from Huy (1 unread).`
     - `[*] New message from Huy (2 unread).`
   - Trên Sidebar của Quan, cạnh tên **Huy** hiện **badge màu đỏ số `2`**.
3. **Tại cửa sổ của `Quan`, chuyển sang chat với `Huy`:**
   - Click vào **Huy** trên Sidebar (hoặc gõ `/chat Huy`).
   - **Kết quả:** Khung chat chuyển sang Huy, badge đỏ số `2` biến mất, hiện vạch **`──── 2 unread ────`** cùng đúng 2 tin nhắn của Huy.
   - *(Lưu ý: Kết nối TCP giữa Quan và Minh vẫn được giữ ngầm; nếu lúc này Minh nhắn thêm tin cho Quan thì bên Quan sẽ tăng badge đỏ ở dòng của Minh).*

---

### Trường hợp 5: Kiểm tra "Đang gõ chữ dở thì tin nhắn mới ập tới" (Không vỡ chữ)
1. Đảm bảo **`Quan` (Máy 1)** và **`Minh` (Máy 2)** đang mở khung chat với nhau (`/chat Minh` bên Quan và `/chat Quan` bên Minh).
2. **Tại cửa sổ của `Quan` (Máy 1):**
   - Gõ vào ô nhập liệu một câu dài **NHƯNG ĐỪNG NHẤN ENTER**, ví dụ:
     ```text
     Mình đang gõ dở câu này để kiểm tra xem con trỏ có bị nhảy không
     ```
   - Dùng chuột hoặc phím mũi tên đưa con trỏ nhấp nháy vào giữa câu.
3. **Tại cửa sổ của `Minh` (Máy 2):**
   - Gửi liên tiếp 3–4 tin nhắn sang cho Quan.
4. **Quan sát ô nhập liệu của `Quan` (Máy 1):**
   - Toàn bộ tin nhắn mới của Minh hiện ngay ở khung lịch sử phía trên.
   - Dòng chữ đang gõ dở và vị trí con trỏ của Quan ở ô nhập liệu phía dưới **giữ nguyên 100%**, bạn có thể gõ tiếp rồi nhấn Enter bình thường.

---

### Trường hợp 6: Truyền File qua TCP (`/send`) + Vừa truyền file lớn vừa Chat song song
1. **Trên Máy 1 (`Quan`), tạo nhanh 1 file nhỏ và 1 file lớn (50 MB) bằng PowerShell để test:**
   ```powershell
   Set-Content -Path .\hello_test.txt -Value "Nội dung kiểm tra truyền file LAN Chat tiếng Việt!" -Encoding UTF8
   fsutil file createnew .\big_test_50mb.bin 52428800
   ```
2. **Gửi file bằng nút bấm GUI (`Send File...`):**
   - Tại cửa sổ **`Quan` (Máy 1)** (đang chat với Minh), bấm nút **`Send File...`** ở góc dưới bên phải -> chọn file `hello_test.txt`.
   - **Kết quả:**
     - Thanh tiến độ màu xanh lá (`QProgressBar`) trên cả Máy 1 và Máy 2 bật lên chạy tới `100% Done` rồi tự động ẩn sau 2 giây.
     - Bên cửa sổ **`Minh` (Máy 2)** báo: `[*] File "hello_test.txt" saved to ".../downloads/"`.
     - Mở thư mục `downloads/` trên **Máy 2**, bạn sẽ thấy file `hello_test.txt` nguyên vẹn.
   - *(Nếu bạn gửi lại cùng file `hello_test.txt` một lần nữa, Máy 2 sẽ tự động lưu thành `hello_test(1).txt` trong thư mục `downloads/` để không ghi đè file cũ!).*
3. **Vừa truyền file lớn 50 MB vừa chat song song (Kiểm chứng Thread 6 chạy độc lập):**
   - Tại cửa sổ **`Quan` (Máy 1)**, gõ lệnh:
     ```text
     /send "big_test_50mb.bin"
     ```
   - Khi truyền qua Wi-Fi giữa 2 máy thật, file 50 MB sẽ mất vài giây đến hơn chục giây để truyền. Ngay khi thanh `QProgressBar` đang chạy phần trăm (`10%... 35%... 60%...`), bạn hãy **gõ và gửi tin nhắn chat qua lại giữa Máy 1 và Máy 2**.
   - **Kết quả:** Tin nhắn chat vẫn đi và đến tức thì, thanh `%` vẫn chạy mượt mà mà không làm đơ giao diện.

---

### Trường hợp 7: Kiểm thử Toàn bộ Tình huống Bẫy lỗi (Error Handling)

Hãy thử lần lượt 7 tình huống lỗi dưới đây để thấy chương trình xử lý an toàn mà không bao giờ bị crash:

1. **Gõ lệnh không tồn tại hoặc thiếu tham số:**
   - Gõ `/abc` -> Báo `[!] Unknown command: /abc` kèm gợi ý các lệnh hợp lệ.
   - Gõ `/chat` (không có tên) -> Báo `[!] Usage: /chat <name|number>`.
   - Gõ `/status busy` -> Báo `[!] Usage: /status <online|away>`.
2. **Kết nối tới người dùng không tồn tại:**
   - Gõ `/chat NguoiLa` hoặc `/chat 99` -> Báo `[!] User '...' not found or offline. Type /list to see online users.`
3. **Gửi file không tồn tại:**
   - Gõ `/send file_khong_ton_tai.pdf` -> Báo `[!] File not found: file_khong_ton_tai.pdf`.
4. **Rời phòng chat (`/leave`) rồi cố gửi tin nhắn khi chưa chọn người chat:**
   - Tại cửa sổ **`Quan` (Máy 1)**, bấm nút đỏ **`Leave (/leave)`** (hoặc gõ `/leave`).
   - **Kết quả:**
     - Bên `Quan` báo `[*] Left the chat with Minh.`, khóa nút `Leave` và `Send File...`.
     - Bên `Minh` (Máy 2) nhận được khung `BYE|` nên lập tức báo `[*] Quan disconnected (Peer đã rời khỏi cuộc trò chuyện (/leave).).` và đóng phiên chat.
   - Lúc này tại cửa sổ `Quan`, thử gõ `Alo 123` -> Báo `[!] No active chat. Select a user with /chat <name|number> (or click a user) first.`
5. **Đứt kết nối đột ngột khi đang truyền file dở dang (Tự động xóa Partial File):**
   - Mở lại chat giữa `Quan` và `Minh` (`/chat Minh`).
   - Trên **`Quan` (Máy 1)**, gửi file 50 MB (`/send "big_test_50mb.bin"`), và ngay khi thanh tiến độ bên **`Minh` (Máy 2)** đang ở khoảng `20%–60%`, hãy **bấm nút `X` đóng sập cửa sổ của `Quan`**.
   - **Quan sát bên `Minh` (Máy 2):**
     - Hiện thông báo đỏ: `[!] Lỗi nhận file "big_test_50mb.bin" (đã xóa file lỗi): Kết nối TCP bị đóng bất ngờ...`
     - Thanh tiến độ chuyển sang `failed` rồi tự ẩn.
     - Kiểm tra thư mục `downloads/` trên Máy 2: File `big_test_50mb.bin` bị lỗi dở dang đã được **tự động xóa sạch** (`os.remove`), không để lại file rác bị hỏng!
6. **Timeout 10 giây khi một người tắt máy / mất mạng (UDP Timeout):**
   - Sau khi bạn tắt cửa sổ của **`Quan` (Máy 1)** ở bước trên, hãy nhìn đồng hồ và quan sát cửa sổ **`Minh` (Máy 2)**:
   - Đúng **10 giây** sau kể từ gói UDP cuối cùng của Quan, cửa sổ `Minh` sẽ tự động in thông báo:
     ```text
     [*] Quan went offline
     ```
     Và tên **Quan** tự động biến mất khỏi danh sách **ONLINE USERS** trên Sidebar của Máy 2!
7. **Khởi chạy trùng cổng TCP đang bận:**
   - Trong lúc `Minh` đang chạy ở cổng `5000`, nếu trên cùng máy đó bạn mở thêm terminal gõ:
     ```powershell
     .\.venv\Scripts\python.exe main.py --name NguoiKhac --port 5000
     ```
   - Ứng dụng sẽ bật hộp thoại cảnh báo lỗi cổng bận (`Could not start networking on TCP port 5000...`) và thoát an toàn thay vì treo tiến trình.

---

### Trường hợp 8: Đóng ứng dụng an toàn (`/quit` hoặc nút `X`)
- Tại cửa sổ **`Minh`**, gõ lệnh:
  ```text
  /quit
  ```
- Hoặc bấm nút **`X`** ở góc trên bên phải cửa sổ.
- Cả hai cách đều tự động gửi tín hiệu `BYE|` tới các peer đang kết nối, dừng luồng UDP/TCP và thoát sạch hoàn toàn.

*(Sau khi thử nghiệm xong các file mẫu bạn tự tạo ở Trường hợp 6 & 7, bạn có thể xóa chúng bằng lệnh `Remove-Item .\hello_test.txt, .\big_test_50mb.bin, .\huge_300mb.bin -ErrorAction SilentlyContinue`).*

---

## Phần 5. Hướng dẫn Chi tiết Bắt Gói tin bằng Wireshark (Minh chứng Chương 5 Báo cáo)

Phần này hướng dẫn bạn cách **bắt gói tin thực tế bằng Wireshark chỉ trong 1 phiên capture duy nhất (~60 giây)**, lưu thành tệp `.pcapng` gốc, rồi lọc và xuất đủ **4 ảnh minh chứng Wireshark** khớp 100% với **Chương 5** trong `report.md` (tên thành viên `Quyen` cổng `5001`, `Diem` cổng `5002`, `Phat` cổng `5003`, câu tiếng Việt mẫu `Xin chào Diễm` dài `16 bytes` UTF-8).

---

### 5.1. Chuẩn bị Wireshark, Npcap và Tệp mẫu

1. **Cài đặt Wireshark & Npcap trên Windows:**
   - Tải và cài đặt **Wireshark** (bản chính thức kèm **Npcap**).
   - **Quan trọng khi cài Npcap (nếu muốn chụp nhanh trên 1 máy tính):** Bắt buộc tích chọn **`Support loopback traffic ("Npcap Loopback Adapter" will be created)`** để Wireshark có giao diện bắt gói nội bộ (`127.0.0.1` / `127.255.255.255`).
   - Nếu chạy **2 máy qua Wi-Fi / Mobile Hotspot:** Đảm bảo đã mở Windows Firewall cho UDP `9999` và TCP `5000–5010` theo Phần 1 – Bước 3.
2. **Tạo thư mục lưu ảnh minh chứng và tệp mẫu gửi qua TCP:**
   Mở PowerShell tại thư mục gốc dự án và chạy:
   ```powershell
   # Tạo thư mục lưu ảnh khớp với đường dẫn trong report.md
   New-Item -ItemType Directory -Force -Path .\docs\images | Out-Null

   # Tạo tệp mẫu gọn nhẹ (4 KB) để dễ chụp trọn cả FILE|, dữ liệu, BYE| và FIN,ACK trong 1 khung ảnh
   fsutil file createnew .\slides_demo.bin 4096
   ```
   *(Nếu bạn muốn thấy nhiều TCP segment hơn trên Wireshark khi truyền file, có thể tạo kích thước `102400` bytes = 100 KB).*

---

### 5.2. Chọn đúng Card mạng (Capture Interface) & Capture Filter

Mở **Wireshark** *(nên chuột phải → Run as Administrator nếu không thấy danh sách card mạng)*:

- **Trường hợp A – Chạy 2 cửa sổ trên cùng 1 máy Windows (Khuyên dùng để chụp nhanh, 100% không bị chặn Firewall/AP Isolation):**
  - Chọn card **`Adapter for loopback traffic capture`**.
- **Trường hợp B – Chạy trên 2 laptop thật qua Wi-Fi / Mobile Hotspot (Hiện 2 IP LAN thật khác nhau ở cột Source/Destination):**
  - Chọn card **`Wi-Fi`** (hoặc **`Ethernet`** nếu cắm dây mạng) — là card đang có đường sóng lưu lượng nhấp nhô.
- **Lọc nhiễu ngay lúc bắt gói (Capture Filter – Khuyên dùng):**
  - Tại màn hình chính Wireshark, nhập vào ô *Enter a capture filter...* phía trên danh sách card mạng rồi bấm **Enter** (hoặc click đúp vào card đã chọn):
    ```text
    udp port 9999 or tcp portrange 5000-5005
    ```
  - Bộ lọc này giúp loại bỏ toàn bộ gói tin nền của trình duyệt/Windows, giữ danh sách gói tin cực sạch chỉ còn đúng lưu lượng của ứng dụng LAN Chat.

---

### 5.3. Quy trình 1 lần Capture lấy trọn 4 Ảnh Minh chứng (~60 giây)

Ngay sau khi Wireshark đã bắt đầu ghi gói tin (**nút vây cá xanh bị ẩn, nút vuông đỏ sáng lên**), bạn mở 2 cửa sổ ứng dụng đúng tên & cổng khớp với `report.md`:

- **Chạy trên 1 máy (PowerShell):**
  ```powershell
  Start-Process .\.venv\Scripts\python.exe "-u main.py --name Diem --port 5002 --broadcast 127.255.255.255"
  Start-Process .\.venv\Scripts\python.exe "-u main.py --name Quyen --port 5001 --broadcast 127.255.255.255"
  ```
- **Chạy trên 2 máy (Wi-Fi / Hotspot):**
  ```powershell
  # Trên Máy Diễm (cổng 5002):
  .\.venv\Scripts\python.exe main.py --name Diem --port 5002

  # Trên Máy Quyên (cổng 5001):
  .\.venv\Scripts\python.exe main.py --name Quyen --port 5001
  ```
  *(Lưu ý: Nếu máy có card mạng ảo VMware/VirtualBox/WSL khiến 2 máy không tự thấy nhau, thêm `--broadcast <Subnet_Broadcast_IP>` xem từ `ipconfig`, ví dụ mạng `/24` là `192.168.1.255`, mạng `/16` như `10.234.5.x / 255.255.0.0` là `10.234.255.255`).*

Thực hiện tuần tự đúng **7 thao tác** sau:

1. **Đợi khoảng 7 giây** để cả hai cửa sổ phát ít nhất 2 chu kỳ UDP Broadcast (`3s` + `3s`) và nhìn thấy nhau trên Sidebar (`Online Users`).
2. **Tại cửa sổ `Quyen`**, gõ lệnh đổi trạng thái sang `away`:
   ```text
   /status away
   ```
   Đợi 2 giây rồi đổi lại:
   ```text
   /status online
   ```
3. **Tại cửa sổ `Quyen`**, mở kết nối TCP tới `Diem` (gõ `/chat Diem` hoặc click trực tiếp vào **`Diem`** trên Sidebar).
   -> Bước này sinh ra đúng **3 gói TCP Three-Way Handshake** (`SYN` → `SYN, ACK` → `ACK`) và gói `PSH, ACK` đầu tiên mang khung định danh `HELLO|Quyen|5001|online|`.
4. **Tại cửa sổ `Quyen`**, gửi chính xác câu tiếng Việt có dấu sau (để khớp số byte `16` trong `report.md`):
   ```text
   Xin chào Diễm
   ```
5. **Tại cửa sổ `Quyen`**, gửi tệp mẫu đã tạo ở Bước 5.1:
   ```text
   /send slides_demo.bin
   ```
   Chờ thanh `QProgressBar` đạt `100% Done` và bên `Diem` lưu file vào `downloads/`.
6. **Tại cửa sổ `Quyen`**, đóng phiên chat lịch sự bằng lệnh:
   ```text
   /leave
   ```
   -> Bước này sinh ra gói `PSH, ACK` chứa `BYE|` ngay trước cặp cờ `[FIN, ACK]`.
7. **Quay lại Wireshark:** Bấm nút vuông màu đỏ **Stop capturing packets** → chọn **File → Save As...** để lưu file gốc dự phòng (ví dụ `wireshark_demo.pcapng`), phòng trường hợp cần mở lại chụp lại ảnh mà không phải chạy lại ứng dụng.

---

### 5.4. Cách Lọc (Display Filter), Soi Chi tiết & Lưu đúng 4 Ảnh cho `report.md`

Với mỗi ảnh dưới đây, hãy gõ **Display Filter** vào thanh lọc ở trên cùng của Wireshark rồi bấm **Enter**, mở rộng các mục cần thiết ở khung giữa (**Packet Details**) và chụp ảnh lưu vào đúng tên tệp trong `docs/images/`:

#### Ảnh 1 – Gói tin UDP Discovery Broadcast (`HELLO|...`)
- **Đường dẫn lưu:** `docs/images/wireshark_01_udp_broadcast.png`
- **Display Filter:**
  ```text
  udp.port == 9999
  ```
- **Thao tác trước khi chụp:**
  - Click vào một gói tin UDP do `Quyen` gửi (gói `HELLO|Quyen|5001|online` hoặc gói ngay lúc chuyển sang `HELLO|Quyen|5001|away`).
  - Ở khung giữa (**Packet Details**), bấm mũi tên mở rộng mục **`User Datagram Protocol`** và mục **`Data`**.
- **Checklist kiểm tra trên ảnh:**
  - Cột `Protocol` là `UDP`, cổng đích `Dst Port: 9999`, cột `Destination` là `127.255.255.255` (1 máy) hoặc `255.255.255.255` / `<subnet>.255` (2 máy).
  - Cột `Time` giữa hai gói liên tiếp của cùng máy cách nhau xấp xỉ **`3.0` giây**, riêng thời điểm gõ `/status away` có 1 gói phát ngay lập tức.
  - Khung dưới cùng (**Packet Bytes** – cột ASCII bên phải) đọc rõ chuỗi `HELLO|Quyen|5001|online` hoặc `HELLO|Quyen|5001|away`.

#### Ảnh 2 – Bắt tay 3 bước TCP (TCP Three-Way Handshake)
- **Đường dẫn lưu:** `docs/images/wireshark_02_tcp_handshake.png`
- **Display Filter:**
  ```text
  tcp.port == 5002
  ```
- **Thao tác trước khi chụp:**
  - Cuộn lên đầu danh sách lọc, click chọn dòng gói `[SYN]` đầu tiên; mở rộng mục **`Transmission Control Protocol`** ở khung giữa để thấy rõ `Source Port` (cổng tạm ephemeral) và `Destination Port: 5002`.
- **Checklist kiểm tra trên ảnh:**
  - Thấy đủ 3 dòng bắt tay liên tiếp:
    1. `Quyen -> Diem`: **`[SYN]`**, `Seq=0`
    2. `Diem -> Quyen`: **`[SYN, ACK]`**, `Seq=0 Ack=1`
    3. `Quyen -> Diem`: **`[ACK]`**, `Seq=1 Ack=1`
  - Ngay dòng thứ 4 (`[PSH, ACK]`) có chiều dài `Len=24` chính là khung định danh `HELLO|Quyen|5001|online|` giúp máy Diễm nhận diện đúng `peer_id` của Quyên.

#### Ảnh 3 – Khung Đóng gói Tin nhắn UTF-8 (`MSG|16|Xin chào Diễm`)
- **Đường dẫn lưu:** `docs/images/wireshark_03_tcp_msg_framing.png`
- **Display Filter:**
  ```text
  tcp.port == 5002 and tcp.len > 0
  ```
- **Thao tác trước khi chụp (cách hiển thị rõ nhất):**
  1. Tìm gói `[PSH, ACK]` chứa tin nhắn (thường ngay sau gói `HELLO|Quyen|5001|online|`, có `Len=23` vì `len("MSG|16|") = 7` + `16` bytes UTF-8 = `23`).
  2. Chuột phải vào gói đó → chọn **Follow → TCP Stream**.
  3. **Bắt buộc:** Ở góc dưới bên trái cửa sổ *Follow TCP Stream*, đổi mục **Show data as** từ `ASCII` sang **`UTF-8`** để tiếng Việt có dấu hiển thị chính xác.
- **Checklist kiểm tra trên ảnh:**
  - Thấy rõ luồng dữ liệu bắt đầu bằng `HELLO|Quyen|5001|online|` nối tiếp ngay bởi **`MSG|16|Xin chào Diễm`**.
  - Kiểm chứng toán học: `"Xin chào Diễm"` có **13 ký tự**, trong đó `à` chiếm **2 bytes** (`0xC3 0xA0`) và `ễ` chiếm **3 bytes** (`0xE1 0xBB 0x85`) ⇒ `11 × 1 + 2 + 3 = 16 bytes`.

#### Ảnh 4 – Truyền File (`FILE|...`) & Đóng Kết nối Lịch sự (`BYE|` + `FIN, ACK`)
- **Đường dẫn lưu:** `docs/images/wireshark_04_tcp_file_bye.png`
- **Display Filter:**
  ```text
  tcp.port == 5002 and (tcp.len > 0 or tcp.flags.fin == 1)
  ```
- **Thao tác trước khi chụp:**
  - Chọn gói `[PSH, ACK]` đầu tiên của lượt gửi tệp và mở rộng mục **`Data`** để thấy header `FILE|slides_demo.bin|4096|` ở khung dưới (ASCII).
  - Trong cùng danh sách gói ở khung trên, đảm bảo nhìn thấy chuỗi segment dữ liệu file, gói `PSH, ACK` dài `Len=4` mang chuỗi `BYE|` và cặp gói **`[FIN, ACK]`** ở cuối phiên khi gõ `/leave`.

#### (Tùy chọn) Ảnh Giao diện Ứng dụng cho Mục 4.4 của `report.md`
- **Đường dẫn lưu:** `docs/images/gui_main_window.png`
- **Cách chụp đẹp nhất:** Bấm **`F5`** trong VS Code chọn **`Launch 3 Peers on 1 PC (Quyen, Diem, Phat)`**; cho `Diem` đổi `/status away`, mở chat `Quyen` ↔ `Diem` nhắn vài câu tiếng Việt có dấu, cho `Phat` nhắn 2 tin tới `Quyen` để xuất hiện badge `unread`, gõ dở một câu chưa bấm Enter ở ô nhập liệu của `Quyen`, rồi chụp cửa sổ `Quyen`.

---

### 5.5. Khắc phục Các Lỗi Thường gặp khi Bắt Gói tin Wireshark

| Sự cố gặp phải | Nguyên nhân | Cách khắc phục |
| :--- | :--- | :--- |
| Không thấy card `Adapter for loopback traffic capture` | Khi cài Npcap chưa tích chọn hỗ trợ Loopback. | Tải bộ cài **Npcap** (npcap.com), chạy cài lại và tích chọn **`Support loopback traffic`**, sau đó mở lại Wireshark. |
| Đã lọc `udp.port == 9999` nhưng danh sách trống trơn | Chọn nhầm card mạng, hoặc Windows Firewall / AP Isolation chặn (khi test 2 máy), hoặc bị card mạng ảo (VMware/VirtualBox) hút mất gói `255.255.255.255`. | Kiểm tra đúng card (`Loopback` cho 1 máy, `Wi-Fi` cho 2 máy); mở Firewall theo Phần 1 – Bước 3; truyền tường minh `--broadcast <Subnet_Broadcast_IP>` hoặc đổi sang Mobile Hotspot. |
| Cửa sổ *Follow TCP Stream* hiện ký tự lạ `Xin ch.o Di..m` | Wireshark mặc định hiển thị ở chế độ `ASCII` thay vì `UTF-8`. | Ở góc dưới cửa sổ *Follow TCP Stream*, chuyển mục **Show data as** sang **`UTF-8`**. |
| Cột `Time` hiển thị thời gian quá dài hoặc khó tính chu kỳ 3s | Chưa đặt hiển thị thời gian tương đối. | Vào menu **View → Time Display Format → Seconds Since Beginning of Capture** (hoặc *Seconds Since Previous Displayed Packet*) để thấy rõ mốc `3.0s`. |
| Khung `FILE\|` và `BYE\|` cách nhau quá xa không chụp chung 1 ảnh được | File gửi quá lớn (hàng trăm/nghìn TCP segment). | Tạo tệp mẫu nhỏ `4096` bytes (`fsutil file createnew .\slides_demo.bin 4096`) cho riêng lượt chụp Ảnh 4. |

*(Sau khi chụp xong ảnh minh chứng, có thể xóa file mẫu tạm bằng `Remove-Item .\slides_demo.bin -ErrorAction SilentlyContinue` và kiểm tra hiển thị toàn bộ ảnh trong `report.md` bằng tổ hợp phím `Ctrl + Shift + V` trong VS Code).*
