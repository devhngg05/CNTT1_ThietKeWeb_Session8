# Bài nộp hoàn chỉnh — Session 08: Thực hành tổng hợp Giao diện ứng dụng Ecommerce (Admin)

- **Link file Figma bản sao (công khai — `Anyone · can view`, trang `IT103 BT S08`):**
  **https://www.figma.com/design/2EYeGJTYiL98VObPp1qJH7/IT103_Session04_PhanHung?node-id=31-8885**
- **Tên file Figma:** `IT103_Session04_PhanHung` (bản sao từ file mẫu `IT103-BTVN---File-mau-S04-S08`, trang **`IT103 BT S08`**, đã bật quyền chia sẻ `Anyone · can view`)
- **Thư mục ảnh chụp thật trực tiếp từ Figma:** [`anh-chup-that/`](./anh-chup-that/)

---

## Tổng quan trang `IT103 BT S08` (`BT01`–`BT05`)

![Tổng quan trang IT103 BT S08](./anh-chup-that/Overview_IT103_BT_S08_Figma.png)

---

## Bài 01 — Sửa màn hình quản trị đơn đặt phòng khách sạn (`BT01`)

- **Đã thực hiện trực tiếp trên Figma (`IT103 BT S08 → BT01`):**
  1. Trong `Screen/Bookings → Column/Right`, đặt `Main/Content` thành `W = Fill container` (`1200px` tại `1440px`).
  2. Trong `Table/Bookings → Row BK-8823`, đổi `Badge BK-8823` (`Status: Pending → Cancelled`, huy hiệu đỏ "Đã hủy, hoàn cọc").
  3. Điền số liệu vào `Text/Amount BK-8821` (phụ thu `360.000đ`, tổng `1.560.000đ`) và `Text/Amount BK-8823` (hoàn cọc `500.000đ`).
  4. **Điểm cộng (+10):** Thử đổi `Screen/Bookings` sang `W = 1280` → `Main/Content` tự co còn **`1040px`** (`1280 − 240`), Sidebar giữ nguyên cố định **`240px`** không bị co lại; sau đó trả lại `1440px`.

![BT01 Màn hình quản trị đơn đặt phòng](./anh-chup-that/BT01_Bookings_Admin_Figma.png)

**Trả lời 3 câu hỏi:**
1. **BK-8821 nhận phòng 10:00, có 1 trẻ 4 tuổi (giá 1 đêm `1.200.000đ`):**
   - Nhận trước 12:00 → phụ thu 30%: `1.200.000đ × 30% = 360.000đ`.
   - Trẻ 4 tuổi (< 6 tuổi đi cùng người lớn) → **không cộng tiền** (miễn phí `0đ`).
   - Tổng tiền: `1.200.000đ + 360.000đ = 1.560.000đ`.
2. **BK-8823 báo hủy trước 120 giờ (tiền cọc `500.000đ`):**
   Được hoàn **`500.000đ`** (100% tiền cọc) vì báo hủy trước `120 giờ ≥ 72 giờ` so với giờ nhận phòng.
3. **Nếu khách BK-8823 báo hủy trước 48 giờ:**
   Được hoàn **`0đ`** (không hoàn cọc) vì `48 giờ < 72 giờ`.

---

## Bài 02 — Sửa Dashboard khách sạn và nối luồng hủy phòng có xác nhận (`BT02`)

- **Đã thực hiện trực tiếp trên Figma (`IT103 BT S08 → BT02`):**
  1. Đặt chiều cao cột `Bar T7` thành `H = 216` (`36 đơn × 6px`).
  2. Trong `Sidebar Dashboard`, đổi `Menu Tổng quan` → `State: Active`, `Menu Đơn đặt phòng` → `State: Default`.
  3. Điền số vào Dashboard (`163 đơn`, `T7 (36 đơn)`) và `Modal/CancelBooking → Text/Refund` (`500.000đ`).
  4. Nối Prototype: `Menu Đơn đặt phòng` → `Navigate to` `Screen/Orders`; `Button/Cancel` → `Open overlay` `Modal/CancelBooking` (Centered, bỏ tích `Close when clicking outside`, tích Background); **Điểm cộng (+10):** nối `Menu Tổng quan 2` trong `Sidebar Orders` quay lại `Screen/Dashboard` (`Navigate to`).

![BT02 Dashboard khách sạn sau khi sửa](./anh-chup-that/BT02_Dashboard_Design_Figma.png)
![BT02 Prototype điều hướng hai chiều và hủy phòng](./anh-chup-that/BT02_Dashboard_Prototype_Figma.png)

**Trả lời 3 câu hỏi:**
1. **Số đơn 7 ngày (`T2: 12, T3: 18, T4: 15, T5: 24, T6: 30, T7: 36, CN: 28`):**
   - Tổng 7 ngày: `12 + 18 + 15 + 24 + 30 + 36 + 28 = 163 đơn`.
   - Ngày đông nhất: **Thứ Bảy (T7)** với **36 đơn**.
   - Chiều cao cột T7: `36 × 6px = 216px`.
2. **Tiền hoàn cọc theo quy tắc 72 giờ:**
   - `BK-8930` (hủy trước `96 giờ ≥ 72 giờ`, cọc `500.000đ`): hoàn **`500.000đ`** (100% cọc).
   - `BK-8934` (hủy trước `48 giờ < 72 giờ`, cọc `160.000đ`): hoàn **`0đ`** (không hoàn cọc).
3. **Vì sao nút Hủy phòng phải mở hộp xác nhận thay vì hủy ngay?**
   Hủy phòng là thao tác có tính phá hủy và liên quan trực tiếp đến tiền cọc/hoàn tiền; hộp xác nhận giúp nhân viên kiểm tra lại mã đơn và số tiền hoàn chính xác, tránh bấm nhầm gây mất đơn của khách.

---

## Bài 03 — Sửa bảng điều phối buồng phòng và nối hai hộp xác nhận (`BT03`)

- **Đã thực hiện trực tiếp trên Figma (`IT103 BT S08 → BT03`):**
  1. Đổi trạng thái và khóa nút bàn giao: `Phòng 501` (`Dirty` + `Disabled`), `Phòng 210` (`Maintenance` + `Disabled`), **Điểm cộng (+10):** `Phòng 302` (`Dirty` + `Disabled`).
  2. Nối Prototype: `Handover 402` → `Open overlay` `Modal/Handover402` và `Button/ReviewCancel` → `Open overlay` `Modal/Cancel9002` (đều Centered, bỏ tích `Close when clicking outside`, tích Background).
  3. Điền số tiền vào `Modal/Handover402` (`Text/H2`, `Text/H3`) và `Modal/Cancel9002` (`Text/C2`).

![BT03 Bảng điều phối buồng phòng](./anh-chup-that/BT03_RoomBoard_Design_Figma.png)
![BT03 Prototype hai hộp xác nhận](./anh-chup-that/BT03_RoomBoard_Prototype_Figma.png)

**Trả lời 3 câu hỏi:**
1. **Phòng 402 (khách đến `09:00` < `12:00`, giá `1.500.000đ`, cọc `500.000đ`):**
   - Phụ thu nhận phòng sớm (30%): `1.500.000đ × 30% = 450.000đ`.
   - Tổng tiền phòng: `1.500.000đ + 450.000đ = 1.950.000đ`.
   - Còn phải thu: `1.950.000đ − 500.000đ = 1.450.000đ`.
2. **Tiền hoàn cọc khi hủy:**
   - `BK-9002` (hủy trước `40 giờ < 72 giờ`, cọc `300.000đ`): hoàn **`0đ`** (giữ cọc `300.000đ`).
   - `BK-9001` (hủy trước `80 giờ ≥ 72 giờ`, cọc `500.000đ`): hoàn **`500.000đ`** (100% cọc).
3. **Vì sao phòng 501 cần khóa nút Bàn giao thay vì chỉ đổi chữ trạng thái?**
   Nếu chỉ đổi chữ trạng thái mà nút Bàn giao vẫn sáng bấm được, lễ tân dễ thao tác nhầm giao phòng chưa dọn cho khách; khóa nút sang `Disabled` ngăn chặn lỗi nghiệp vụ ngay từ tầng giao diện.

---

## Bài 04 — Bảng tồn kho vật tư: chọn đúng mức cảnh báo và kiểm tra khi màn hình hẹp (`BT04`)

- **Đã thực hiện trực tiếp trên Figma (`IT103 BT S08 → BT04`):**
  1. Sửa `Row/Inv Dép`: `Level Dép → Low` ("Cần bổ sung", `60/100 = 60%`), `Bar Dép W = 60px`.
  2. Kiểm thử màn hình `1024px`, chụp ảnh và đo `Table/Inventory`, sau đó trả `Screen/Inventory` về `1440px`.
  3. Sửa `Row/Inv Nước suối` (`18/120 = 15% < 20%` → `Level Nước suối = Urgent`, `Export Nước suối = Disabled`, `Bar Nước suối W = 15px`).
  4. **Điểm cộng (+10) `Row/Inv Bàn chải`:** sau khi xuất `100` bàn chải (`120 − 100 = 20 / 150 = 13,33% < 20%`) → đổi `Level Bàn chải = Urgent`, `Export Bàn chải = Disabled`, `Bar Bàn chải W = 13,33px`.

![BT04 Bảng tồn kho tại 1440px sau khi sửa](./anh-chup-that/BT04_Inventory_1440px_Figma.png)
![BT04 Kiểm thử bảng tồn kho tại 1024px](./anh-chup-that/BT04_Inventory_1024px_Figma.png)

**Trả lời 4 câu hỏi:**
1. **Tỉ lệ và mức cảnh báo của 4 vật tư (trước khi làm điểm cộng xuất 100 bàn chải):**
   - **Khăn tắm:** `240 / 200 = 120%` → mức **`Enough` (Đủ cấp phát)**; thanh tỉ lệ dài tối đa **`100px`** (quy ước tối đa 100px).
   - **Dép:** `60 / 100 = 60%` → mức **`Low` (Cần bổ sung)** (`Bar Dép = 60px`).
   - **Bàn chải:** `120 / 150 = 80%` → mức **`Low` (Cần bổ sung)** *(sau điểm cộng xuất 100 chiếc còn `20 / 150 = 13,33%` → **`Urgent` / Khẩn cấp**, nút `Disabled`, thanh `13,33px`)*.
   - **Nước suối:** `18 / 120 = 15%` → mức **`Urgent` (Khẩn cấp)**, khóa nút `Export Nước suối = Disabled`, `Bar Nước suối = 15px`.
2. **Kho xuất 40 đôi Dép (đang tồn 60, định mức 100):**
   - Xuất 40 đôi → còn `60 − 40 = 20` đôi (`20/100 = 20%`) → vẫn thuộc mức **`Low` (Cần bổ sung)** (từ 20% đến dưới 100%).
   - Nếu cần xuất 70 đôi → **không đủ tồn kho** (chỉ còn 60 đôi, thiếu 10 đôi) nên hệ thống phải chặn xuất hoặc báo không đủ hàng.
3. **Bề rộng `Table/Inventory` tại `1440px` và `1024px` (đo trực tiếp trên Figma):**
   - Tại `Screen/Inventory = 1440px`: `Table/Inventory W = 1152px`.
   - Tại `Screen/Inventory = 1024px`: `Table/Inventory W = 736px`.
   - **Chỗ vỡ ở `1024px`:** Cột **`Thao tác`** và các nút **`Xuất kho`** bị **tràn ngang ra ngoài mép phải** của `Table/Inventory` và `Screen/Inventory` (cùng dòng `Text/InvRule` bị xuống 2 dòng).
   - **Cách sửa:** Đặt các cột bảng dùng `Fill container` để co tỷ lệ theo chiều ngang (hoặc bọc bảng trong khung cuộn ngang `Horizontal scrolling` / thu gọn Sidebar thành dạng icon khi màn hình nhỏ).
4. **Chỉ có huy hiệu vs huy hiệu kèm thanh tỉ lệ:**
   **Huy hiệu kèm thanh tỉ lệ** giúp thủ kho nhận ra vật tư "sắp hết" nhanh hơn vì thanh trực quan cho thấy ngay mức độ gần ngưỡng khẩn cấp (ví dụ 22% khác hẳn 85% dù cả hai cùng mang huy hiệu vàng "Cần bổ sung").

---

## Bài 05 — Màn hình đối soát tài chính cuối ngày có hai lớp xác nhận (`BT05`)

- **Đã thực hiện trực tiếp trên Figma (`IT103 BT S08 → BT05`):**
  1. Tích `Checked` cho cả 3 đơn `Check BK-0905`, `Check BK-0907`, `Check BK-0912`.
  2. Mở khóa `Button Settle` (`State: Disabled → Default`).
  3. Nối Prototype: `Button Settle` → `Open overlay` `Modal/Settle` (Centered, bỏ tích `Close when clicking outside`, tích Background).
  4. Nhân bản `Card/Sum` trong `Row/Summary` thành 3 thẻ (`Thu thêm: 1.740.000đ`, `Hoàn khách: 500.000đ`, `Giữ cọc: 700.000đ`), điền 3 ô `Text/Money ...` trong bảng và `Text/SettleSum` trong hộp xác nhận.
  5. **Điểm cộng (+10):** Đổi màu chữ số tiền ở 3 thẻ tổng: màu **xanh lá** (`#059669`) cho tiền vào (`Thu thêm`, `Giữ cọc`) và màu **đỏ** (`#DC2626`) cho tiền ra (`Hoàn khách`) để kế toán phân biệt ngay chiều dòng tiền chỉ bằng cái nhìn lướt qua.

![BT05 Màn hình đối soát tài chính sau bước 5](./anh-chup-that/BT05_Settlement_Design_Figma.png)
![BT05 Prototype nút Chốt đối soát](./anh-chup-that/BT05_Settlement_Prototype_Figma.png)

**Trả lời 3 câu hỏi:**
1. **BK-0905 (nhận `08:00` < `12:00`, giá `1.800.000đ`/đêm, 1 đêm, cọc `600.000đ`):**
   - Phụ thu nhận phòng sớm (30%): `1.800.000đ × 30% = 540.000đ`.
   - Tổng tiền: `1.800.000đ + 540.000đ = 2.340.000đ`.
   - Số còn phải thu (Thu thêm): `2.340.000đ − 600.000đ = 1.740.000đ`.
2. **BK-0907 và BK-0912:**
   - `BK-0907` (hủy trước `96 giờ ≥ 72 giờ`, cọc `500.000đ`): **Hoàn khách `500.000đ`**.
   - `BK-0912` (hủy trước `30 giờ < 72 giờ`, cọc `700.000đ`): **Giữ cọc `700.000đ`**.
3. **Vai trò của hai lớp xác nhận:**
   - **Lớp 1 (tích kiểm từng đơn):** buộc nhân viên đối chiếu từng giao dịch để không bỏ sót đơn hoặc tính sai số tiền trước khi mở khóa nút chốt.
   - **Lớp 2 (hộp xác nhận `Modal/Settle`):** chặn lỗi bấm nhầm chốt sổ cuối ngày và cho cơ hội kiểm tra lại tổng hợp thu/chi lần cuối trước khi khóa dữ liệu tài chính.
