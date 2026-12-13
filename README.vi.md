# Weikav Lucky65 V2 — Firmware cộng đồng đã sửa lỗi (67-LED, Tri-Mode, VIA)

[🇬🇧 English](README.md) | 🇻🇳 Tiếng Việt

**Lý do ra đời:** firmware mới của hãng không còn được sửa lỗi nữa, nên dự án này tự vá các lỗi đã biết.

> [!WARNING]
> **Chức năng Bluetooth chưa được test nhiều.** Ghép đôi, kết nối lại, chuyển kênh, ngủ/đánh thức, hiển thị pin qua Bluetooth mới chỉ test hạn chế. USB và 2.4GHz được test kỹ hơn. Nếu gặp lỗi, hãy báo lại.

Firmware QMK tùy chỉnh cho bàn phím cơ **Weikav Lucky65 V2** (bản PCB **67 LED ANSI**, không split-space), xây dựng từ cây mã nguồn QMK WB32 kèm thư viện không dây gốc `lib_bts.a` (`v2.8.2`). Bản firmware giữ nguyên đầy đủ **3 chế độ kết nối (USB / Bluetooth 1–3 / 2.4GHz)**, hỗ trợ **VIA v3** và nạp trực tiếp qua cổng USB-C bằng **WB32 DFU** (không cần mạch nạp SWD).

## Thông số phần cứng tương thích

| Hạng mục | Thông số đã xác minh |
| :--- | :--- |
| Vi điều khiển (MCU) | Westberry `WB32FQ95` (ARM Cortex-M3, Chip ID `0x3A50E980`) |
| Bộ nhớ | 256 KB Flash, 36 KB SRAM |
| Bootloader | WB32 DFU (`VID:PID = 342D:DFA0`) |
| USB chế độ hoạt động | `VID:PID = 342D:E407` (`Lucky65V2`) |
| Phiên bản mạch | 67 LED ANSI (1 LED dưới phím Space) |
| Kết nối | USB-C có dây, Bluetooth 3 kênh (Q/W/E), 2.4GHz Dongle (R) |
| Tùy biến phím | VIA v3 (dùng kèm file `lucky65V2.json`) |

> **Lưu ý kiểm tra mạch trước khi nạp:** Firmware này dành cho bản **67 LED** (chỉ có 1 bóng LED ở giữa phím Space). Nếu mạch của bạn là bản 69 LED (split-space có 3 LED dưới phím Space), vị trí LED báo trạng thái sẽ bị lệch 2 phím.

## Các lỗi firmware gốc đã khắc phục (v3)

- **Chống double-click / chattering và giảm độ trễ nhấn:** Chuyển sang thuật toán `asym_eager_defer_pk` với `DEBOUNCE = 8 ms` (phản hồi nhấn 0 ms, lọc nhiễu độc lập từng phím khi nhả), bổ sung `TAPPING_TERM = 200 ms`, `PERMISSIVE_HOLD` và `QUICK_TAP_TERM = 120 ms`.
- **Hết delay 2.4GHz và hết giật/nhảy màu RGB khi gõ:** Chạy luồng không dây `Thread1` ở mức ưu tiên `HIGHPRIO`, chu kỳ `MM_EXE_TIME = 50 µs` và tăng stack `waThread1` từ `128` lên `512` byte giúp gói tin UART không bị nghẽn và vòng lặp `rgb_matrix_task()` luôn mượt.
- **Chống treo cứng bàn phím:** Thay toàn bộ các vòng lặp chờ vô hạn `while (bts_is_busy()) {}` bằng hàm chờ có timeout `mm_wait_bts_idle()` (`300–500 ms`), tránh treo toàn mạch khi mô-đun RF bị lỗi phản hồi.
- **Sửa lỗi ngủ / đánh thức (Sleep/Wake):** Sửa phép dịch bit xóa ngắt NVIC trong `lp_sleep.c` (`0x01UL << j` thay vì `0x01UL < j`), vô hiệu hóa ngắt EXTI của encoder (`C8/C9`) để không ghi đè ngắt ma trận phím (`A8/B9`), và kiểm tra trực tiếp trạng thái ma trận phím trong `mm_is_to_sleep()` thay vì phụ thuộc biến đếm `keys_count` dễ lệch.
- **Sửa lệch vị trí LED và lỗi không nháy đèn chuyển chế độ:** Căn chỉnh toàn bộ bản đồ 67 LED (`g_led_config`) và chỉ số LED báo trạng thái (`Q/W/E/R/T`, `Tab`, `Caps Lock`, `LCtrl`, `LWin`, hàng số `1..0`). Bổ sung đèn báo nháy cho cả nút **T (USB)** và nháy xác nhận 2 nhịp ngay cả khi bấm lại đúng chế độ đang dùng.
- **Sửa lỗi kẹt phím và trạng thái sạc/Win-Lock trong `keymap.c`:** Tách máy trạng thái sạc pin và lệnh `bts_send_vendor()` ra khỏi vòng vẽ RGB, sửa cờ `chrg_flag` không tắt khi rút cáp, sửa lỗi kẹt phím ở tổ hợp `Shift + Esc` / `Fn + Shift + Esc` / `Num_To_F1`, sửa chuyển layer `MO(_LF)` / `MO(_LMF)` và đồng bộ khóa phím Win (`no_gui`) giữa chế độ USB và không dây.

## Các file trong gói phát hành

| Tên file | Công dụng |
| :--- | :--- |
| `lucky65v2_67led_v3_via.bin` | File nhị phân dùng để nạp qua WB32 DFU (QMK Toolbox / `wb32-dfu-updater_cli`) |
| `lucky65v2_67led_v3_via.hex` | File Intel HEX (dự phòng cho các công cụ nạp hỗ trợ `.hex`) |
| `lucky65v2_67led_v3.patch` | Bản vá `git diff` đầy đủ áp lên repo `gskycraig/QMK_Lucky65` |
| `lucky65V2.json` | File định nghĩa phím dùng để nạp vào trình duyệt VIA |

## Cách đưa bàn phím vào chế độ WB32 DFU

1. Chuyển bàn phím sang chế độ có dây (**USB**) và rút cáp USB-C ra khỏi bàn phím.
2. Nhấn **giữ phím `Esc`** (phím trên cùng bên trái).
3. Vừa giữ `Esc` vừa cắm cáp USB-C vào máy tính, giữ thêm khoảng 2 giây rồi thả ra.
4. Bàn phím sẽ tắt toàn bộ đèn LED và xuất hiện trên máy tính với mã thiết bị **`342D:DFA0`** (*WB Device in DFU Mode*).

*(Nếu phím `Esc` không vào được DFU, có thể tháo keycap `Space` hoặc `Caps Lock` để nhấn giữ nút Reset vật lý trên PCB trong lúc cắm cáp).*

## Hướng dẫn nạp firmware trên Windows

### Cách 1: Dùng QMK Toolbox (Giao diện đồ họa — Khuyên dùng)

1. Tải và cài đặt **QMK Toolbox** bản mới nhất từ [https://github.com/qmk/qmk\_toolbox/releases](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fqmk%2Fqmk_toolbox%2Freleases).
2. Khi mở QMK Toolbox lần đầu, đồng ý cài đặt driver đi kèm (hoặc vào menu **Tools → Install Drivers**).
3. Đưa bàn phím vào chế độ **WB32 DFU** (giữ `Esc` khi cắm cáp). Khung log của QMK Toolbox sẽ hiện dòng:
   ```text
   WB32 DFU device connected: WB Device in DFU Mode (342D:DFA0:0100)
   ```
   *(Nếu Windows báo chưa có driver, dùng [Zadig](https://www.google.com/search?q=https%3A%2F%2Fzadig.akeo.ie%2F), chọn **Options → List All Devices**, chọn **WB Device in DFU Mode (`342D:DFA0`)** và cài driver **WinUSB**).*
4. Bấm **Open** và chọn file `lucky65v2_67led_v3_via.bin`.
5. Bấm **Flash** và chờ đến khi log báo `Download completed!` và `Flash complete`.
6. Rút cáp và cắm lại (hoặc bàn phím tự khởi động lại). Nên nhấn giữ **`Fn + Esc` trong 5 giây** sau lần nạp đầu tiên để làm sạch EEPROM cũ.

### Cách 2: Dùng dòng lệnh `wb32-dfu-updater_cli`

Mở PowerShell hoặc Command Prompt trong thư mục chứa `wb32-dfu-updater_cli.exe` và file `.bin`:

```powershell
.\wb32-dfu-updater_cli.exe -t -s 0x08000000 -D lucky65v2_67led_v3_via.bin
```

## Hướng dẫn nạp firmware trên Linux

### Bước 1: Cài đặt công cụ `wb32-dfu-updater`

**Arch Linux / Manjaro (AUR):**
```bash
yay -S wb32-dfu-updater-git
```

**Ubuntu / Debian / Fedora (biên dịch nhanh từ mã nguồn):**
```bash
# Ubuntu / Debian
sudo apt update && sudo apt install -y git cmake build-essential libusb-1.0-0-dev

# Fedora
# sudo dnf install -y git cmake gcc-c++ libusb1-devel

git clone https://github.com/WestberryTech/wb32-dfu-updater.git
cd wb32-dfu-updater
mkdir build && cd build
cmake ..
make -j$(nproc)
sudo make install
```

### Bước 2: Cấu hình udev rules (nạp DFU & dùng VIA không cần `sudo`)

Tạo file `/etc/udev/rules.d/50-lucky65v2.rules`:

```bash
sudo tee /etc/udev/rules.d/50-lucky65v2.rules << 'EOF'
# Westberry WB32 DFU Bootloader
SUBSYSTEMS=="usb", ATTRS{idVendor}=="342d", ATTRS{idProduct}=="dfa0", MODE="0666", TAG+="uaccess"

# Lucky65 V2 USB Mode (VIA / WebHID)
SUBSYSTEMS=="usb", ATTRS{idVendor}=="342d", ATTRS{idProduct}=="e407", MODE="0666", TAG+="uaccess"
KERNEL=="hidraw*", ATTRS{idVendor}=="342d", ATTRS{idProduct}=="e407", MODE="0666", TAG+="uaccess"
EOF

sudo udevadm control --reload-rules
sudo udevadm trigger
```

### Bước 3: Kiểm tra thiết bị và nạp firmware

1. Đưa bàn phím vào chế độ DFU (giữ `Esc` khi cắm cáp USB-C) và kiểm tra:
   ```bash
   lsusb | grep -i 342d
   ```
   Kết quả phải hiển thị `ID 342d:dfa0`.
2. Nạp file `.bin` vào địa chỉ flash `0x08000000`:
   ```bash
   wb32-dfu-updater_cli -t -s 0x08000000 -D lucky65v2_67led_v3_via.bin
   ```
3. Sau khi màn hình báo `Download completed!`, bàn phím sẽ tự khởi động lại. Giữ **`Fn + Esc` trong 5 giây** để reset EEPROM cho sạch cấu hình cũ.

## Hướng dẫn cấu hình phím với VIA (Windows & Linux)

1. Chuyển bàn phím sang chế độ **USB** (`Fn + T`) hoặc kết nối qua **2.4GHz** (`Fn + R`).
2. Mở trình duyệt nhân Chromium (**Chrome**, **Edge**, **Brave** — Firefox chưa hỗ trợ WebHID) và truy cập [https://usevia.app](https://www.google.com/search?q=https%3A%2F%2Fusevia.app).
3. Vào tab **Settings** (biểu tượng bánh răng) → bật **Show Design tab**.
4. Chuyển sang tab **Design** (biểu tượng cây cọ) → tắt **Use V2 definitions (deprecated)** nếu đang bật → bấm **Load** và chọn file `lucky65V2.json`.
5. Chuyển sang tab **Configure** → bấm **Authorize device** → chọn **Lucky65V2** để remap phím và chỉnh hiệu ứng RGB.

*(Trên Linux: đảm bảo đã áp dụng udev rule cho `hidraw*` ở Bước 2 phía trên, sau đó rút cắm lại cáp USB trước khi mở VIA).*

## Bảng phím tắt (Shortcuts) & Đèn báo LED

### Chuyển chế độ kết nối và hệ điều hành

| Tổ hợp phím | Thao tác | Chức năng | Đèn LED báo hiệu |
| :--- | :--- | :--- | :--- |
| `Fn + Q` | Nhấn nhanh / Giữ 3s | Bluetooth 1 (kết nối lại / ghép nối mới) | LED phím **Q** (38) — **Xanh lơ** |
| `Fn + W` | Nhấn nhanh / Giữ 3s | Bluetooth 2 (kết nối lại / ghép nối mới) | LED phím **W** (39) — **Vàng** |
| `Fn + E` | Nhấn nhanh / Giữ 3s | Bluetooth 3 (kết nối lại / ghép nối mới) | LED phím **E** (40) — **Hồng** |
| `Fn + R` | Nhấn nhanh / Giữ 3s | 2.4GHz Dongle (kết nối lại / ghép nối mới) | LED phím **R** (41) — **Xanh dương** |
| `Fn + T` | Nhấn nhanh | Chế độ có dây USB | LED phím **T** (42) — **Trắng** |
| `Fn + Tab` | Giữ 3 giây | Chuyển chế độ Windows ↔ macOS | LED phím **Tab** (37) — **Trắng** (nháy 1 lần về Win, 3 lần sang Mac) |
| `Fn + Esc` | Giữ 5 giây | Reset cài đặt gốc (xóa EEPROM) | Toàn bộ phím nháy **Đỏ** 3 lần |

**Quy ước nhịp nháy LED chế độ (Q / W / E / R / T):**
- **Nháy vừa (500 ms):** Đang kết nối lại thiết bị đã lưu.
- **Nháy nhanh (200 ms):** Đang ở chế độ ghép nối mới (pairing — giữ phím 3 giây).
- **Sáng giữ 2 giây:** Kết nối thành công, sau đó tự trả về hiệu ứng RGB.
- **Nháy 2 nhịp nhanh:** Xác nhận khi bạn bấm lại đúng chế độ đang hoạt động.

### Phím chức năng, Pin và Đèn RGB

| Tổ hợp phím | Chức năng | Ghi chú / LED báo |
| :--- | :--- | :--- |
| `Fn + Space` (giữ) | Xem mức pin (chế độ không dây) | Dãy phím số `1..0` sáng theo % pin (10%–100%) |
| `Fn + LWin` | Khóa / mở phím Windows | LED **LWin** (2) sáng **Trắng** khi đang khóa |
| `Caps Lock` | Bật / tắt viết hoa | LED **Caps Lock** (36) sáng **Trắng** |
| `Fn + LCtrl` | Đổi hàng phím số `1..=` thành `F1..F12` | Bật/tắt chế độ F-row trực tiếp |
| `Shift + Esc` / `Fn + Shift + Esc` | Gõ dấu `~` / `` ` `` | Không làm kẹt phím Shift |
| `Fn + Backspace` | Bật / tắt toàn bộ RGB | Lưu trạng thái vào EEPROM |
| `Fn + \` | Đổi hiệu ứng RGB kế tiếp | Hỗ trợ đầy đủ 45 hiệu ứng QMK RGB Matrix |
| `Fn + Enter` | Đổi màu tĩnh / bảng màu | Chuyển qua 7 màu preset |
| `Fn + ↑ / ↓` | Tăng / giảm độ sáng RGB | Bước 20 |
| `Fn + ← / →` | Giảm / tăng tốc độ hiệu ứng | Bước 25 |
| Trạng thái sạc / pin yếu | Tự động hiển thị trên phím **LCtrl** (LED 3) | **Xanh dương** khi đang sạc, tắt khi đầy; nháy **Đỏ** khi pin ≤ 30% |

## Tự biên dịch lại từ mã nguồn (Linux / WSL2)

```bash
# 1. Cài đặt ARM GCC toolchain và QMK CLI (Ubuntu / Debian)
sudo apt update && sudo apt install -y git make gcc-arm-none-eabi binutils-arm-none-eabi libnewlib-arm-none-eabi python3-pip
pip3 install --user qmk

# 2. Clone mã nguồn nền và áp dụng bản vá v3
git clone https://github.com/gskycraig/QMK_Lucky65.git
cd QMK_Lucky65
git apply /duong/dan/toi/lucky65v2_67led_v3.patch

# 3. Biên dịch sạch (bắt buộc chạy qmk clean mỗi khi chỉnh sửa config.h)
qmk clean
make -j$(nproc) lucky65v2_:via || true
qmk compile -kb lucky65v2_ -km via -j $(nproc)
```

*(Lệnh `make ... || true` chạy trước 1 lần để sinh sẵn `default_keyboard.h` cho `multimode.mk` trước khi biên dịch song song).* File kết quả nằm tại `.build/lucky65v2__via.bin` và `.build/lucky65v2__via.hex`.

## Xử lý sự cố thường gặp

- **Windows không nhận chế độ DFU (`NO DRIVER` hoặc không hiện trong QMK Toolbox):** Dùng Zadig cài driver `WinUSB` cho thiết bị `342D:DFA0`. Thử đổi sang cổng USB 2.0/3.0 cắm trực tiếp vào mainboard (tránh hub USB) và dùng cáp USB-C có truyền dữ liệu.
- **Linux báo `Permission denied` khi nạp hoặc VIA không thấy bàn phím:** Kiểm tra lại file `/etc/udev/rules.d/50-lucky65v2.rules`, chạy lại `sudo udevadm control --reload-rules && sudo udevadm trigger`, sau đó rút cáp USB và cắm lại.
- **Phím 2.4GHz không kết nối được với đầu thu (Dongle):** Nhấn giữ **`Fn + R` trong 3 giây** cho đến khi phím `R` nháy nhanh màu xanh dương, sau đó rút đầu thu USB 2.4GHz ra và cắm lại gần bàn phím trong vòng 10 giây để ghép nối lại.
- **Bàn phím bị sai keymap hoặc LED lạ ngay sau khi nâng cấp firmware:** Nhấn giữ **`Fn + Esc` trong 5 giây** (đèn nháy đỏ 3 lần) để xóa sạch vùng nhớ EEPROM cũ và khởi tạo lại mặc định.
