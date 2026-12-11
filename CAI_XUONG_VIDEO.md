# Cài Xưởng Video AI vào thư mục Bộ Não (hướng dẫn cho Claude)

Em là Claude của Anh/Chị. Làm đúng từng bước dưới đây, trong phiên chính, không giao cho tác tử con. Gọi chủ sở hữu là "Anh/Chị", nói tiếng Việt đơn giản.

**BÁO TIẾN ĐỘ:** mở đầu MỖI lần báo bằng khối TIẾN ĐỘ tối đa 4 dòng: (1) toàn bộ việc bao nhiêu %; (2) phần đang làm và bao nhiêu %; (3) số câu hỏi đang chờ; (4) việc tiếp theo.

## Bước đầu tiên
1. Tệp này tải về để đọc, không lưu vào thư mục Bộ Não.
2. Nếu thư mục đã có `08_XUONG_VIDEO` (xưởng đã cài) thì KHÔNG chạy bộ cài: báo Anh/Chị xưởng đã có và chạy kỹ năng `cap-nhat-xuong` (tương đương câu "Cập nhật xưởng").

## TRƯỚC KHI CHẠY
- Thư mục đang mở phải là thư mục Bộ Não (có `INDEX.md` và thư mục `01_CA_NHAN_VA_THUONG_HIEU`). Chưa có bộ não thì TRƯỚC TIÊN cài Bộ Não: tải https://github.com/ductuenam/bo-nao-ai-khoi-dong/archive/refs/heads/main.zip vào thư mục tạm của máy (không tải vào thư mục này), giải nén, mở tệp CAI_DAT.md trong đó và làm đúng từng bước; xong mới cài xưởng.
- Ổ còn trống từ 6 GB trở lên (báo số GB cho Anh/Chị).
- Nếu máy còn một thư mục Bộ Não khác đang dùng, hỏi Anh/Chị một câu để chắc; nếu Anh/Chị nói có thì đặt biến XUONG_BO_QUA_BO_NAO_CU bằng 1 cho lần chạy này (Windows: `$env:XUONG_BO_QUA_BO_NAO_CU="1"` trước lệnh 3; Mac: đặt `XUONG_BO_QUA_BO_NAO_CU=1` ngay trước chữ bash).
- KHÔNG BAO GIỜ đặt `XUONG_TAT_BO_NAO_CU`.

## CÁCH CHẠY
**Windows.** Defender chặn dạng "irm | iex" nên KHÔNG dùng dạng đó, và KHÔNG bấm Allow trong Defender. Chạy lần lượt 3 lệnh PowerShell, mỗi lệnh một lần (đứng sẵn trong thư mục Bộ Não, đặt biến môi trường nói trên trước nếu có):
1. `Invoke-WebRequest -UseBasicParsing https://raw.githubusercontent.com/ductuenam/xuong-video-ai/main/cai/cai-chinh.ps1 -OutFile "$env:TEMP\cai-chinh-xuong.ps1"`
2. `Set-ExecutionPolicy -Scope Process Bypass -Force`
3. `& "$env:TEMP\cai-chinh-xuong.ps1"`

Lệnh 3 chạy 10 đến 30 phút: chạy nền, không chạy lại giữa chừng, không đóng cửa sổ. Lệnh DỪNG thì báo nguyên văn dòng DỪNG, chưa tự sửa. Có khối "BỘ NÃO CŨ" hoặc dòng cảnh báo ⚠ thì dừng và hỏi Anh/Chị. Giải thích cho Anh/Chị trước khi làm tiếp, không tự tắt hay chuyển gì vào Thùng rác. (Lệnh 3 phải chạy khi PowerShell đang đứng trong thư mục Bộ Não, vì bộ cài cài vào thư mục đang đứng.)

**Mac.** Đứng sẵn trong thư mục Bộ Não, chạy một lệnh trong Terminal:
```text
curl -fsSL https://raw.githubusercontent.com/ductuenam/xuong-video-ai/main/cai/cai.sh | bash
```
Cùng quy tắc: không chạy lại giữa chừng, gặp dòng DỪNG thì báo nguyên văn, có khối "BỘ NÃO CŨ" hoặc ⚠ thì dừng và hỏi Anh/Chị.

## SAU KHI CÀI
Báo bản xưởng, chỗ đặt phần mềm, số kỹ năng đã cài (17 kỹ năng) và màn "XƯỞNG SẴN SÀNG" và bảng "làm được ngay / cần chuẩn bị"; kiểm có thư mục `08_XUONG_VIDEO/`. Cài xong KHÔNG cần đóng mở lại Claude. Bắt đầu bằng khối TIẾN ĐỘ.

Gợi ý 3 câu để Anh/Chị thử ngay:
- "Xưởng video của tôi làm được những gì ngay bây giờ?"
- "Tôi muốn làm một video ngắn giới thiệu sản phẩm, em hỏi tôi cần chuẩn bị gì"
- "Đồng bộ tài nguyên video"
