# Hướng dẫn FortiGate từ đầu cho người mới: CLI cơ bản, PPPoE, SSL-VPN & IPsec VPN

Tài liệu này hướng dẫn từng bước cấu hình từ đầu trên **FortiGate (CLI)** và giải thích ý nghĩa từng lệnh để người mới làm quen có thể tự đọc hiểu và triển khai.

---

## 0. Làm quen các lệnh CLI cơ bản trên FortiGate

Trước khi cấu hình, bạn chỉ cần nhớ 8 từ khóa cốt lõi sau trong giao diện dòng lệnh của FortiGate:

| Lệnh | Ý nghĩa | Ví dụ |
| :--- | :--- | :--- |
| `config` | Mở vào một mục cấu hình | `config system interface` |
| `edit` | Chọn một mục có sẵn hoặc tạo mới (nếu chưa có) | `edit "wan1"` hoặc `edit 0` (tự lấy số thứ tự kế tiếp) |
| `set` | Gán giá trị cho một thông số | `set port 10443` |
| `unset` | Xóa giá trị đang gán, đưa về mặc định | `unset source-interface` |
| `next` | Lưu mục đang `edit` và quay ra danh sách bên ngoài | `next` |
| `end` | Lưu toàn bộ phần `config` và thoát ra dấu nhắc `#` | `end` |
| `delete` | Xóa một mục khỏi bảng (phải nằm trong `config` tương ứng) | `delete "vpn_user"` |
| `show` / `get` | Xem cấu hình đang lưu (`show`) hoặc xem trạng thái hoạt động (`get`) | `show system interface` |

> [!TIP]
> - Trên CLI FortiGate, phím **Tab** dùng để tự động điền lệnh, dấu **`?`** dùng để xem các tùy chọn hợp lệ ở vị trí hiện tại.
> - Nếu giá trị có khoảng trắng hoặc ký tự đặc biệt (`@`, `#`, `$`, ...), bắt buộc đặt trong dấu ngoặc kép `"..."`.

---

## Phần 1: Cấu hình PPPoE (Quay số Internet trên cổng WAN)

### Điều kiện chuẩn bị
- Modem/Converter của nhà mạng (VNPT, Viettel, FPT...) phải được chuyển sang chế độ **Bridge** (cầu nối) trước.
- Có sẵn **Username** và **Password** đường truyền PPPoE do nhà mạng cấp.

### Bước 1.1: Cấu hình cổng `wan1` quay PPPoE

```text
config system interface
    edit "wan1"
        set vdom "root"
        set mode pppoe
        set username "<USER_PPPOE>"
        set password "<PASS_PPPOE>"
        set allowaccess ping
        set defaultgw enable
        set dns-server-override enable
    next
end
```

**Giải thích từng lệnh:**
- `config system interface` / `edit "wan1"`: Mở phần cấu hình card mạng và chọn cổng `wan1`.
- `set vdom "root"`: Gắn cổng vào Virtual Domain mặc định là `root` (máy không chia nhiều firewall ảo thì luôn là `root`).
- `set mode pppoe`: Chuyển cổng WAN sang chế độ quay số PPPoE (thay vì `static` hay `dhcp`).
- `set username` / `set password`: Điền tài khoản đường truyền nhà mạng cấp.
- `set allowaccess ping`: Chỉ cho phép `ping` từ ngoài vào IP WAN (không mở `https`/`ssh` ra ngoài WAN để tránh bị dò mật khẩu quản trị).
- `set defaultgw enable`: Tự động nhận tuyến đường mặc định (Default Gateway) từ nhà mạng để đi Internet.
- `set dns-server-override enable`: Tự động nhận DNS của nhà mạng cấp về.

*(Nếu muốn tự đặt DNS ngoài như Google/Cloudflare thay vì dùng DNS nhà mạng:)*
```text
config system dns
    set primary 8.8.8.8
    set secondary 1.1.1.1
end
```

### Bước 1.2: Tạo Firewall Policy cho mạng LAN đi ra Internet

Có IP WAN từ PPPoE thôi chưa đủ — mặc định FortiGate **chặn toàn bộ lưu lượng** từ LAN ra WAN cho tới khi bạn tạo Policy cho phép.

```text
config firewall policy
    edit 0
        set name "LAN_to_Internet"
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

**Giải thích từng lệnh:**
- `edit 0`: Bảo FortiGate tự chọn ID trống tiếp theo để tạo Policy mới.
- `set name "LAN_to_Internet"`: Đặt tên dễ nhớ cho rule.
- `set srcintf "internal"`: Chiều đi vào từ cổng mạng nội bộ (`internal` hoặc `lan`, kiểm tra bằng `show system interface | grep edit`).
- `set dstintf "wan1"`: Chiều đi ra cổng WAN (`wan1`).
- `set srcaddr "all"` / `set dstaddr "all"`: Cho phép mọi IP nguồn trong LAN đi tới mọi IP đích ngoài Internet.
- `set action accept`: Hành động là **Cho phép** (ngược lại là `deny`).
- `set schedule "always"`: Rule có hiệu lực 24/7.
- `set service "ALL"`: Cho phép tất cả giao thức/cổng (Web HTTP/HTTPS, DNS, Ping...).
- `set nat enable`: **Bắt buộc bật NAT** khi đi ra Internet để đổi IP nội bộ (`192.168.x.x`) thành IP Public của PPPoE.

### Bước 1.3: Kiểm tra PPPoE đã lên mạng chưa

```text
get system interface physical wan1
get router info routing-table all
execute ping 8.8.8.8
```
- Nếu thấy `wan1` nhận được IP Public và `execute ping 8.8.8.8` có phản hồi (`64 bytes from 8.8.8.8`) là PPPoE đã thành công.

---

## Phần 2: Cấu hình SSL-VPN (Nhân viên từ xa kết nối về công ty)

> [!NOTE]
> SSL-VPN Tunnel Mode được hỗ trợ trên FortiOS 6.4 – 7.4.x (và các bản cũ 5.x/6.0 như trên FG 60D). Từ FortiOS 7.6.0 trở đi trên các dòng 2GB RAM (60E/60F) và từ 7.6.3 trên mọi dòng, Fortinet bỏ SSL-VPN Tunnel Mode và chuyển sang dùng IPsec VPN (Phần 3A).

### Bước 2.1: Tạo tài khoản (User) và Nhóm (Group)

```text
config user local
    edit "vpn_user"
        set type password
        set passwd "<MAT_KHAU_VPN>"
    next
end

config user group
    edit "SSLVPN_Group"
        set member "vpn_user"
    next
end
```

**Giải thích:**
- `config user local`: Tạo tài khoản lưu trực tiếp trên FortiGate (kiểu xác thực bằng mật khẩu).
- `config user group`: Gom các user vào một nhóm (`SSLVPN_Group`). Sau này có thêm nhân viên chỉ cần tạo thêm user rồi đưa vào nhóm này, không phải sửa lại Portal hay Policy.

### Bước 2.2: Tạo đối tượng Địa chỉ mạng LAN và Dải IP cấp cho máy VPN

```text
config firewall address
    edit "LAN_Subnet"
        set subnet 192.168.1.0 255.255.255.0
    next
    edit "SSLVPN_Pool"
        set type iprange
        set start-ip 10.10.10.10
        set end-ip 10.10.10.50
    next
end
```

**Giải thích:**
- `LAN_Subnet`: Khai báo dải mạng nội bộ công ty (ví dụ `192.168.1.0/24`).
- `SSLVPN_Pool`: Dải IP ảo (`10.10.10.10` – `10.10.10.50`) cấp cho máy tính ở nhà khi bật FortiClient kết nối vào. Dải này **không được trùng** với dải LAN công ty.

### Bước 2.3: Tạo SSL-VPN Portal (Quy định chế độ chạy)

```text
config vpn ssl web portal
    edit "SSLVPN_Portal"
        set tunnel-mode enable
        set web-mode disable
        set ip-pools "SSLVPN_Pool"
        set split-tunneling enable
        set split-tunneling-routing-address "LAN_Subnet"
    next
end
```

**Giải thích:**
- `set tunnel-mode enable`: Bật chế độ tạo card mạng ảo để chạy phần mềm FortiClient VPN.
- `set web-mode disable`: Tắt giao diện web portal (ít dùng và kém bảo mật hơn).
- `set ip-pools "SSLVPN_Pool"`: Gắn dải IP đã tạo ở Bước 2.2 cho người dùng thuộc Portal này.
- `set split-tunneling enable`: Chỉ đẩy các gói tin đi vào `LAN_Subnet` qua VPN; còn lướt web/YouTube trên máy nhân viên vẫn đi thẳng bằng mạng ở nhà để tránh nghẽn mạng công ty. *(Nếu muốn toàn bộ Internet cũng đi qua FortiGate, đổi thành `disable`.)*

### Bước 2.4: Cấu hình SSL-VPN Settings (Cổng lắng nghe & Quy tắc xác thực)

```text
config vpn ssl settings
    set servercert "Fortinet_Factory"
    set tunnel-ip-pools "SSLVPN_Pool"
    set dns-server1 8.8.8.8
    set port 10443
    set source-interface "wan1"
    set source-address "all"
    set default-portal "SSLVPN_Portal"
    config authentication-rule
        edit 1
            set groups "SSLVPN_Group"
            set portal "SSLVPN_Portal"
        next
    end
end
```

**Giải thích:**
- `set servercert "Fortinet_Factory"`: Dùng chứng chỉ SSL mặc định của thiết bị.
- `set port 10443`: Cho SSL-VPN lắng nghe trên cổng `10443` (tránh dùng `443` để không đụng trang quản trị admin nếu có).
- `set source-interface "wan1"`: Mở kết nối VPN từ cổng `wan1`.
- `set source-address "all"`: Cho phép mọi IP trên Internet kết nối tới cổng `10443`.
- `set default-portal`: Portal mặc định bắt buộc phải khai báo.
- `config authentication-rule`: Gắn kết **Nhóm người dùng (`SSLVPN_Group`)** với **Portal (`SSLVPN_Portal`)** — đăng nhập đúng nhóm sẽ được vào đúng portal đó.

### Bước 2.5: Tạo Firewall Policy cho SSL-VPN vào mạng LAN

```text
config firewall policy
    edit 0
        set name "SSLVPN_to_LAN"
        set srcintf "ssl.root"
        set dstintf "internal"
        set srcaddr "SSLVPN_Pool"
        set dstaddr "LAN_Subnet"
        set groups "SSLVPN_Group"
        set action accept
        set schedule "always"
        set service "ALL"
        set nat disable
        set logtraffic all
    next
end
```

**Giải thích:**
- `set srcintf "ssl.root"`: `ssl.root` là cổng ảo đại diện cho lưu lượng SSL-VPN đi vào FortiGate.
- `set dstintf "internal"`: Đích đến là cổng LAN.
- `set groups "SSLVPN_Group"`: Kiểm tra đúng thành viên nhóm mới cho đi qua Policy.
- `set nat disable`: **Tắt NAT** để máy trong LAN nhìn thấy đúng IP VPN (`10.10.10.x`) thay vì bị đổi thành IP của router.

### Bước 2.6: Kiểm tra SSL-VPN
```text
show vpn ssl settings
diagnose vpn ssl list
```

---

## Phần 3: Cấu hình IPsec VPN

IPsec VPN có 2 mô hình chính:
- **3A. IPsec Dial-up (Remote Access):** Cho nhân viên ở ngoài dùng FortiClient kết nối về công ty (dự phòng hoặc thay thế SSL-VPN trên FortiOS 7.6+).
- **3B. IPsec Site-to-Site:** Nối thông mạng LAN giữa 2 văn phòng/chi nhánh có 2 con FortiGate (hoặc thiết bị tương thích).

---

### 3A. IPsec VPN Dial-up (Cho máy cá nhân dùng FortiClient)

IPsec luôn gồm **2 lớp**: **Phase 1** (xác thực & dựng đường hầm bảo mật) và **Phase 2** (quy định mã hóa dữ liệu đi bên trong đường hầm).

#### Bước 3A.1: Tạo dải IP cấp cho IPsec VPN
```text
config firewall address
    edit "IPSEC_Pool"
        set type iprange
        set start-ip 10.20.20.10
        set end-ip 10.20.20.50
    next
end
```

#### Bước 3A.2: Cấu hình Phase 1 (`phase1-interface`)
```text
config vpn ipsec phase1-interface
    edit "IPSEC_Remote"
        set type dynamic
        set interface "wan1"
        set mode aggressive
        set peertype any
        set mode-cfg enable
        set proposal aes256-sha256
        set dhgrp 14
        set xauthtype auto
        set authusrgrp "SSLVPN_Group"
        set ipv4-start-ip 10.20.20.10
        set ipv4-end-ip 10.20.20.50
        set ipv4-netmask 255.255.255.0
        set ipv4-split-include "LAN_Subnet"
        set psksecret "<MAT_KHAU_CHUNG_PSK>"
    next
end
```

**Giải thích từng lệnh:**
- `set type dynamic`: Chấp nhận kết nối từ máy khách có IP thay đổi (mạng nhà/4G).
- `set interface "wan1"`: Lắng nghe kết nối trên cổng `wan1`.
- `set mode aggressive`: Chế độ bắt tay nhanh (cần thiết cho IKEv1 Dial-up khi dùng Pre-Shared Key + XAuth).
- `set mode-cfg enable`: Bật cấp IP tự động cho client giống DHCP.
- `set proposal aes256-sha256` / `set dhgrp 14`: Thuật toán mã hóa (AES-256), băm (SHA-256) và nhóm khóa Diffie-Hellman (Group 14). Client phải chọn khớp thông số này.
- `set xauthtype auto` / `set authusrgrp`: Yêu cầu đăng nhập thêm bằng Username/Password của nhóm `SSLVPN_Group`.
- `set ipv4-start-ip` / `end-ip` / `netmask`: Dải IP cấp cho máy client.
- `set ipv4-split-include "LAN_Subnet"`: Bật split tunnel, chỉ định tuyến dải `LAN_Subnet` đi qua hầm IPsec.
- `set psksecret`: Khóa bí mật chung (Pre-Shared Key) nhập trên FortiClient.

#### Bước 3A.3: Cấu hình Phase 2 (`phase2-interface`)
```text
config vpn ipsec phase2-interface
    edit "IPSEC_Remote_P2"
        set phase1name "IPSEC_Remote"
        set proposal aes256-sha256
        set dhgrp 14
    next
end
```
- `set phase1name "IPSEC_Remote"`: Gắn Phase 2 này vào Phase 1 vừa tạo.

#### Bước 3A.4: Tạo Firewall Policy cho hầm IPsec vào LAN
```text
config firewall policy
    edit 0
        set name "IPSEC_to_LAN"
        set srcintf "IPSEC_Remote"
        set dstintf "internal"
        set srcaddr "IPSEC_Pool"
        set dstaddr "LAN_Subnet"
        set action accept
        set schedule "always"
        set service "ALL"
        set nat disable
    next
end
```
- `set srcintf "IPSEC_Remote"`: Khi tạo `phase1-interface`, FortiGate tự sinh ra một interface ảo cùng tên (`IPSEC_Remote`), dùng chính tên này làm `srcintf`.

---

### 3B. IPsec VPN Site-to-Site (Nối 2 chi nhánh)

Ví dụ:
- **Site A (đang đứng cấu hình):** WAN `113.161.1.1`, LAN `192.168.1.0/24` (`LAN_SiteA`)
- **Site B (chi nhánh đối tác):** WAN `113.161.2.2`, LAN `192.168.2.0/24` (`LAN_SiteB`)

#### Bước 3B.1: Tạo Address cho 2 mạng LAN
```text
config firewall address
    edit "LAN_SiteA"
        set subnet 192.168.1.0 255.255.255.0
    next
    edit "LAN_SiteB"
        set subnet 192.168.2.0 255.255.255.0
    next
end
```

#### Bước 3B.2: Cấu hình Phase 1 (Kết nối 2 IP WAN)
```text
config vpn ipsec phase1-interface
    edit "VPN_to_SiteB"
        set interface "wan1"
        set peertype any
        set proposal aes256-sha256
        set dhgrp 14
        set remote-gw 113.161.2.2
        set psksecret "<MAT_KHAU_CHUNG_PSK>"
    next
end
```
- `set remote-gw 113.161.2.2`: Khai báo IP WAN tĩnh của Site B (trên Site B cấu hình ngược lại là `113.161.1.1`).
- *(Mặc định `type` là `static` và `mode` là `main` — chuẩn cho Site-to-Site.)*

#### Bước 3B.3: Cấu hình Phase 2 (Khai báo 2 dải LAN được phép thông nhau)
```text
config vpn ipsec phase2-interface
    edit "VPN_to_SiteB_P2"
        set phase1name "VPN_to_SiteB"
        set proposal aes256-sha256
        set dhgrp 14
        set src-addr-type name
        set dst-addr-type name
        set src-name "LAN_SiteA"
        set dst-name "LAN_SiteB"
    next
end
```
- `set src-name` / `dst-name`: Quy định lưu lượng từ `LAN_SiteA` sang `LAN_SiteB` sẽ được mã hóa đi qua đường hầm. Trên Site B phải khai báo ngược lại (`src-name` là `LAN_SiteB`, `dst-name` là `LAN_SiteA`).

#### Bước 3B.4: Tạo Static Route (Chỉ đường đi sang LAN Site B)
```text
config router static
    edit 0
        set dst 192.168.2.0 255.255.255.0
        set device "VPN_to_SiteB"
    next
end
```
- **Giải thích:** Báo cho FortiGate biết nếu có gói tin muốn gửi tới `192.168.2.0/24` thì đẩy vào đường hầm `"VPN_to_SiteB"`, không đẩy ra cổng `wan1` đi Internet.

#### Bước 3B.5: Tạo Firewall Policy 2 chiều (LAN ↔ VPN)
```text
config firewall policy
    edit 0
        set name "SiteA_to_SiteB"
        set srcintf "internal"
        set dstintf "VPN_to_SiteB"
        set srcaddr "LAN_SiteA"
        set dstaddr "LAN_SiteB"
        set action accept
        set schedule "always"
        set service "ALL"
        set nat disable
    next
    edit 0
        set name "SiteB_to_SiteA"
        set srcintf "VPN_to_SiteB"
        set dstintf "internal"
        set srcaddr "LAN_SiteB"
        set dstaddr "LAN_SiteA"
        set action accept
        set schedule "always"
        set service "ALL"
        set nat disable
    next
end
```
- **Lưu ý:** Phải tạo **đủ 2 chiều** và đều **`set nat disable`** thì 2 bên mới ping và truy cập trực tiếp IP nội bộ của nhau được.

#### Bước 3B.6: Lệnh kiểm tra IPsec VPN
```text
get vpn ipsec tunnel summary
diagnose vpn ike gateway list
diagnose vpn tunnel list
```
- Nếu thấy trạng thái `status: up` và có bộ đếm `in/out packets` tăng lên khi ping qua lại là đường hầm đã thông.
