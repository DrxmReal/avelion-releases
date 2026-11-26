# AVELION - bản phát hành (releases)

Repo này chỉ chứa **file phát hành**, không chứa source.

## v1.2.0 - một file duy nhất

Chỉ cần tải AVELION-Launcher.exe. Toàn bộ mod (avelion.dll, WuWaPatch.dll, Asm, Tpfile,
config) đã được nhúng trong exe - không tải payload từ mạng.

- velion.dll 2.280.448 B, **không VMProtect**.
- WuWaPatch.dll đúng lane legacy (đọc WuWaPatch.ini).
- Lag menu khi mở Insert đã fix: LicenseGate::GetStatus() memo 30 giây thay vì verify
  token 2 lần mỗi frame (bản VMP: ~200 ms/lần => 400 ms/frame).

## Kiểm tra bản tải về

`powershell
Get-FileHash .\AVELION-Launcher.exe -Algorithm SHA256
.\AVELION-Launcher.exe --payload-info
`

--payload-info in ra payload nhúng + sha256 + nơi giải nén, không mở GUI.

## Tự cập nhật

Launcher đọc manifest.json ở eleases/latest/download. Khi có bản mới, chỉ file exe
được thay; không còn bước tải payload riêng.