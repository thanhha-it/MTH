# Cài đặt gói ngôn ngữ (Language Pack) trên Windows 10/11 với PowerShell

> Nguồn: https://blogcntt.com/cai-dat-goi-ngon-ngu-language-pack-tren-windows-10-11-voi-powershell/

## Giới thiệu

Trên Windows 11 22H2 và Windows 10 21H2 trở lên, có thể dùng PowerShell để cài đặt và quản lý gói ngôn ngữ (Language Pack) thông qua module **LanguagePackManagement** đã tích hợp sẵn. Trên các phiên bản cũ hơn, chỉ có thể thêm/xóa gói ngôn ngữ qua Control Panel hoặc Settings (`ms-settings:regionlanguage`).

> **Lưu ý:** Module `LanguagePackManagement` chỉ có trên các phiên bản Windows dành cho desktop, **không có** trên Windows Server 2019/2022.

## Các lệnh chính trong module

Xem toàn bộ lệnh của module:

```powershell
Get-Command -Module LanguagePackManagement
```

Danh sách lệnh:

| Lệnh | Chức năng |
|---|---|
| `Get-SystemPreferredUILanguage` (alias: `Get-PreferredLanguage`, `Get-SystemLanguage`) | Lấy ngôn ngữ hiển thị mặc định hiện tại |
| `Set-SystemPreferredUILanguage` (alias: `Set-PreferredLanguage`) | Đặt Preferred Language |
| `Get-InstalledLanguage` (alias: `Get-Language`, `Set-SystemLanguage`) | Liệt kê các gói ngôn ngữ / tính năng đã cài |
| `Install-Language` | Cài đặt gói ngôn ngữ mới |
| `Uninstall-Language` | Xóa gói ngôn ngữ |

## Xem gói ngôn ngữ đã cài

```powershell
Get-InstalledLanguage
```

Kết quả hiển thị các ngôn ngữ đã cài (dạng `LpCab` = Language Pack). Riêng tiếng Việt thường chỉ có sẵn dưới dạng ngôn ngữ đầu vào (input), không phải Language Pack đầy đủ.

## Cài đặt gói ngôn ngữ mới

Ví dụ cài tiếng Hàn (`ko-KR`):

```powershell
Install-Language -Language ko-KR
```

Windows sẽ tự tải và cài gói ngôn ngữ cùng các thành phần liên quan từ máy chủ Microsoft.

### Tùy chọn bổ sung cho `Install-Language`

- `-CopyToSettings` — đặt làm ngôn ngữ mặc định, áp dụng cho Welcome Screen và tài khoản người dùng mới.
- `-ExcludeFeatures` — loại trừ các tính năng theo yêu cầu (FOD) như OCR, Text-to-Speech, Handwriting khi cài.

## Bảng mã ngôn ngữ (Language Tag) phổ biến

| Tag | Mô tả |
|---|---|
| ar-SA | Arabic (Saudi Arabia) |
| bn-BD | Bangla (Bangladesh) |
| bn-IN | Bangla (India) |
| cs-CZ | Czech (Czech Republic) |
| da-DK | Danish (Denmark) |
| de-AT | Austrian German |
| de-CH | Swiss German |
| de-DE | Standard German |
| el-GR | Modern Greek |
| en-AU | Australian English |
| en-CA | Canadian English |
| en-GB | British English |
| en-IE | Irish English |
| en-IN | Indian English |
| en-NZ | New Zealand English |
| en-US | US English |
| en-ZA | English (South Africa) |
| es-AR | Argentine Spanish |
| es-CL | Chilean Spanish |
| es-CO | Colombian Spanish |
| es-ES | Castilian Spanish |
| es-MX | Mexican Spanish |
| es-US | American Spanish |
| fi-FI | Finnish (Finland) |
| fr-BE | Belgian French |
| fr-CA | Canadian French |
| fr-CH | Swiss French |
| fr-FR | Standard French (France) |
| he-IL | Hebrew (Israel) |
| hi-IN | Hindi (India) |
| hu-HU | Hungarian (Hungary) |
| id-ID | Indonesian (Indonesia) |
| it-CH | Swiss Italian |
| it-IT | Standard Italian (Italy) |
| ja-JP | Japanese (Japan) |
| ko-KR | Korean (Republic of Korea) |
| nl-BE | Belgian Dutch |
| nl-NL | Standard Dutch (Netherlands) |
| no-NO | Norwegian (Norway) |
| pl-PL | Polish (Poland) |
| pt-BR | Brazilian Portuguese |
| pt-PT | European Portuguese (Portugal) |
| ro-RO | Romanian (Romania) |
| ru-RU | Russian (Russian Federation) |
| sk-SK | Slovak (Slovakia) |
| sv-SE | Swedish (Sweden) |
| ta-IN | Indian Tamil |
| ta-LK | Sri Lankan Tamil |
| th-TH | Thai (Thailand) |
| tr-TR | Turkish (Turkey) |
| vi-VN | Vietnamese |
| zh-CN | China (giản thể) |
| zh-HK | Hong Kong (phồn thể) |
| zh-TW | Taiwan (phồn thể) |

> Ghi chú: bài gốc ghi nhầm mã tiếng Nhật là `jp-JP` và tiếng Nga là `fr-fr`; mã chuẩn lần lượt là **`ja-JP`** và **`ru-RU`** (đã sửa trong bảng trên).

## Xem Preferred Language hiện tại

```powershell
Get-SystemPreferredUILanguage
```

## Đặt Preferred Language

Ví dụ đặt tiếng Nhật làm ngôn ngữ mặc định:

```powershell
Set-SystemPreferredUILanguage -Language ja-JP
```

Sau khi chạy lệnh, cần **khởi động lại máy** để Windows áp dụng ngôn ngữ mới.

## Xóa gói ngôn ngữ

```powershell
Uninstall-Language -Language ko-KR
```

---
*Tổng hợp từ Blog CNTT, ngày đăng gốc: 02/10/2023.*
