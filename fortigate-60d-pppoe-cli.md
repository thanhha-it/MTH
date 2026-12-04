# Cấu hình PPPoE trên FortiGate 60D bằng CLI

Áp dụng cho FortiGate 60D, FortiOS 5.x hoặc 6.x. Tên cổng có thể khác tùy phiên bản, nên bước 1 cần kiểm tra lại.

---

## Bước 0: Chuẩn bị

- Tài khoản PPPoE (username và password) do nhà mạng cấp (VNPT, FPT, Viettel, CMC...).
- Cáp từ modem/ONT (hoặc đường truyền quang) cắm vào cổng WAN, thường là **wan1**. Nếu modem quang có sẵn router PPPoE, cần chuyển modem sang chế độ Bridge trước.
- Kết nối máy tính vào cổng console hoặc SSH vào FortiGate (IP mặc định 192.168.1.99 trên port1 hoặc internal, tùy cấu hình).

## Bước 1: Kiểm tra tên cổng

```
get system interface physical
```

Ghi lại tên cổng WAN (ví dụ `wan1`) và cổng LAN (ví dụ `internal`).

## Bước 2: Cấu hình cổng WAN ở chế độ PPPoE

```
config system interface
    edit "wan1"
        set vdom "root"
        set mode pppoe
        set username "TEN_DANG_NHAP_CUA_BAN"
        set password "MAT_KHAU_CUA_BAN"
        set role wan
        set allowaccess ping
        set defaultgw enable
        set distance 1
        set dns-server-override enable
        set mtu-override enable
        set mtu 1492
        set idle-timeout 0
    next
end
```

Giải thích các tham số:

- `mode pppoe`: Bật chế độ PPPoE cho cổng.
- `username` và `password`: Thông tin do nhà mạng cấp, phân biệt chữ hoa, chữ thường.
- `defaultgw enable`: Tự tạo route mặc định qua cổng WAN, nên cần bật.
- `distance 1`: Độ ưu tiên của route mặc định. Số nhỏ hơn được ưu tiên khi có nhiều đường WAN.
- `dns-server-override enable`: Dùng DNS do nhà mạng cấp. Nếu muốn dùng DNS riêng, đặt `disable` và cấu hình ở bước 5.
- `mtu 1492`: MTU chuẩn cho PPPoE (1500 trừ 8 byte header). Giá trị đúng giúp tránh lỗi treo web trên một số trang.
- `idle-timeout 0`: Không tự ngắt kết nối khi rảnh.

## Bước 3: Cấu hình cổng LAN

Ví dụ với cổng LAN là `internal`:

```
config system interface
    edit "internal"
        set mode static
        set ip 192.168.1.99 255.255.255.0
        set allowaccess ping https ssh http
        set role lan
    next
end
```

## Bước 4: Cấu hình DHCP cho mạng LAN (tùy chọn)

Để FortiGate cấp IP tự động cho máy trong mạng:

```
config system dhcp server
    edit 1
        set interface "internal"
        set default-gateway 192.168.1.99
        set netmask 255.255.255.0
        set dns-service default
        config ip-range
            edit 1
                set start-ip 192.168.1.100
                set end-ip 192.168.1.200
            next
        end
    next
end
```

## Bước 5: Cấu hình DNS (tùy chọn)

Chỉ cần làm bước này nếu đã đặt `dns-server-override disable` ở bước 2:

```
config system dns
    set primary 8.8.8.8
    set secondary 8.8.4.4
end
```

## Bước 6: Tạo chính sách firewall cho phép ra Internet

Không có policy thì máy trong LAN không ra được Internet.

```
config firewall policy
    edit 1
        set name "LAN-to-WAN"
        set srcintf "internal"
        set dstintf "wan1"
        set srcaddr "all"
        set dstaddr "all"
        set action accept
        set schedule "always"
        set service "ALL"
        set nat enable
        set logtraffic utm
    next
end
```

`set nat enable` bật NAT (SNAT) để các máy nội bộ dùng chung IP PPPoE của cổng WAN.

## Bước 7: Kiểm tra kết nối

Kiểm tra trạng thái cổng WAN và IP được cấp:

```
get system interface wan1
```

Cần thấy `status: up` và `ip:` có địa chỉ IP công cộng.

Kiểm tra bảng định tuyến (phải có route `0.0.0.0/0` qua `wan1`):

```
get router info routing-table static
get router info routing-table all
```

Kiểm tra kết nối ra ngoài:

```
execute ping 8.8.8.8
execute ping www.google.com
execute traceroute 8.8.8.8
```

Nếu ping IP được nhưng không phân giải tên miền, lỗi nằm ở DNS, xem lại bước 5.

---

## Xử lý sự cố thường gặp

| Hiện tượng | Nguyên nhân thường gặp | Cách xử lý |
|---|---|---|
| `wan1` ở trạng thái down | Cáp lỏng, sai cổng, modem chưa bridge | Kiểm tra cáp, thử cổng khác, xem đèn trên modem/ONT |
| Không lấy được IP PPPoE | Sai username/password, nhà mạng khóa dịch vụ | Kiểm tra lại thông tin đăng nhập, liên hệ nhà mạng |
| Ping IP được, không vào được web | DNS sai hoặc chưa cấu hình | Kiểm tra bước 5 và `execute ping www.google.com` |
| Vào được vài trang, trang khác bị treo | MTU không khớp | Giữ `mtu 1492`, thử 1472 nếu vẫn lỗi |
| Máy trong LAN không ra Internet | Thiếu policy hoặc policy sai interface | Kiểm tra bước 6, đảm bảo `srcintf` và `dstintf` đúng |

Xem log kết nối: bật logging trên GUI hoặc dùng `execute log filter` để lọc theo cổng.

---

## Thông tin cần cung cấp để chỉnh lệnh chính xác

- Firmware: chạy `get system status`
- Tên cổng thực tế: chạy `get system interface physical`
