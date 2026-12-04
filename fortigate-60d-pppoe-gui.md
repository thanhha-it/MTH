# Cấu hình PPPoE trên FortiGate 60D bằng GUI

Áp dụng cho FortiGate 60D, FortiOS 5.x hoặc 6.x. Giao diện có thể khác đôi chút tùy phiên bản, tên menu có thể khác nhưng vị trí chung tương tự.

---

## Bước 0: Chuẩn bị

- Tài khoản PPPoE (username và password) do nhà mạng cấp (VNPT, FPT, Viettel, CMC...).
- Cáp từ modem/ONT cắm vào cổng WAN, thường là **wan1**. Nếu modem quang có sẵn router PPPoE, chuyển modem sang chế độ Bridge trước.
- Máy tính cùng mạng với FortiGate (cắm vào cổng LAN hoặc internal), truy cập GUI qua trình duyệt: `https://192.168.1.99` (IP mặc định, tùy cấu hình thực tế). Đăng nhập bằng tài khoản admin.

## Bước 1: Kiểm tra cổng

Vào **Network > Interfaces**.

Ghi lại tên cổng WAN (ví dụ `wan1`) và cổng LAN (ví dụ `internal`).

## Bước 2: Cấu hình cổng WAN ở chế độ PPPoE

1. Vào **Network > Interfaces**.
2. Nhấp đúp vào **wan1** (hoặc chọn rồi nhấn **Edit**).
3. Tại mục **Addressing mode**, chọn **PPPoE**.
4. Điền:
   - **Username**: tên đăng nhập do nhà mạng cấp.
   - **Password**: mật khẩu do nhà mạng cấp.
   - **Authentication**: để mặc định (Auto).
5. Mở phần **Advanced** (hoặc **Show more**):
   - **Retrieve default gateway from server**: bật (Enable).
   - **Distance**: đặt `1`.
   - **Retrieve DNS from server**: bật nếu muốn dùng DNS nhà mạng. Nếu tắt, cấu hình DNS ở bước 5.
   - **Override MTU**: bật, giá trị **1492**.
   - **Idle timeout**: đặt `0` (không tự ngắt).
6. Tại mục **Administrative Access**, chỉ bật **PING**. Không nên bật HTTPS, SSH trên WAN vì dễ bị tấn công.
7. Nhấn **OK**.

## Bước 3: Cấu hình cổng LAN

1. Vào **Network > Interfaces**.
2. Chọn cổng LAN (ví dụ **internal**) rồi nhấn **Edit**.
3. Tại **Addressing mode**, chọn **Manual**.
4. **IP/Netmask**: `192.168.1.99/255.255.255.0`.
5. **Administrative Access**: bật **PING**, **HTTPS**, **SSH**, **HTTP** nếu cần quản trị từ LAN.
6. Nhấn **OK**.

## Bước 4: Cấu hình DHCP cho mạng LAN (tùy chọn)

1. Vào **Network > DHCP Servers**, nhấn **Create New**.
2. Chọn **Interface**: `internal`.
3. **Mode**: Server.
4. **Address range**: thêm dải `192.168.1.100` đến `192.168.1.200`.
5. **Netmask**: `255.255.255.0`.
6. **Default gateway**: chọn **Same as Interface IP** (`192.168.1.99`).
7. **DNS server**: chọn **Same as System DNS** (hoặc nhập tay nếu cần).
8. Nhấn **OK**.

## Bước 5: Cấu hình DNS (tùy chọn)

Chỉ làm bước này nếu đã tắt **Retrieve DNS from server** ở bước 2.

1. Vào **System > Settings** (hoặc **Network > DNS** tùy phiên bản).
2. Mục **DNS servers**: chọn **Specify**.
3. **Primary DNS**: `8.8.8.8`.
4. **Secondary DNS**: `8.8.4.4`.
5. Nhấn **Apply**.

## Bước 6: Tạo chính sách firewall cho phép ra Internet

Không có policy thì máy trong LAN không ra được Internet.

1. Vào **Policy & Objects > IPv4 Policy**.
2. Nhấn **Create New**.
3. Điền:
   - **Name**: `LAN-to-WAN`
   - **Incoming Interface**: `internal`
   - **Outgoing Interface**: `wan1`
   - **Source**: `all`
   - **Destination**: `all`
   - **Schedule**: `always`
   - **Service**: `ALL`
   - **Action**: **ACCEPT**
   - **NAT**: bật (Enable)
   - **Log Allowed Traffic**: bật, chọn **Security Events** hoặc **All Sessions** tùy nhu cầu.
4. Nhấn **OK**.

NAT được bật để các máy nội bộ dùng chung IP PPPoE của cổng WAN.

## Bước 7: Kiểm tra kết nối

**Kiểm tra trạng thái WAN:**

1. Vào **Network > Interfaces**.
2. Cột **Status** của wan1 phải là màu xanh (up).
3. Cột **IP/Netmask** phải có địa chỉ IP công cộng do nhà mạng cấp.

**Kiểm tra route mặc định:**

1. Vào **Network > Static Routes**.
2. Phải có route `0.0.0.0/0` đi qua `wan1`. Với cấu hình PPPoE và bật **Retrieve default gateway**, route này được tạo tự động.

**Kiểm tra kết nối ra ngoài:**

1. Vào **Dashboard** và xem widget **Uptime** hoặc **Traffic**, hoặc vào **Network > Diagnostics** (tùy phiên bản).
2. Dùng chức năng **Ping** và **Traceroute** trong **Network > Diagnostics Tools** để thử `8.8.8.8` và `www.google.com`.
3. Nếu ping IP được nhưng không phân giải tên miền, kiểm tra lại bước 5.

---

## Xử lý sự cố thường gặp

| Hiện tượng | Nguyên nhân thường gặp | Cách xử lý |
|---|---|---|
| wan1 ở trạng thái down | Cáp lỏng, sai cổng, modem chưa bridge | Kiểm tra cáp, thử cổng khác, xem đèn trên modem/ONT |
| Không lấy được IP PPPoE | Sai username/password, nhà mạng khóa dịch vụ | Kiểm tra lại thông tin, liên hệ nhà mạng |
| Ping IP được, không vào được web | DNS sai hoặc chưa cấu hình | Kiểm tra bước 5 và ping `www.google.com` |
| Vào được vài trang, trang khác bị treo | MTU không khớp | Giữ MTU 1492, thử 1472 nếu vẫn lỗi |
| Máy trong LAN không ra Internet | Thiếu policy hoặc policy sai interface | Kiểm tra bước 6, đảm bảo Incoming/Outgoing đúng |

Xem log: vào **Log & Report > Forward Traffic** để kiểm tra lưu lượng qua policy.
