---
name: phan-loai-bo-nao
description: Nạp và phân loại dữ liệu vào Bộ Não Thứ Hai của chủ sở hữu. Dùng khi Anh/Chị nói "phân loại cho tôi vào bộ não", "nạp bộ não", "nạp bộ não từ thư mục <đường dẫn>", "phân loại tiếp", "nạp tiếp", "tiếp tục", hoặc khi dán link website, đoạn văn, bảng giá, hoặc thả tệp vào 00_HOP_THU_NHAP. Khảo sát, lập bản đồ phân loại để duyệt một lần, rồi tự chạy theo lô.
metadata:
  nguon: bo-nao-ai-khoi-dong
  phien_ban: 3.0.0
---

# SKILL: Phân loại vào Bộ Não (v3, 4 mảnh)

## 1. KHI NÀO GỌI (Trigger)
- Anh/Chị nói: "phân loại cho tôi vào bộ não", "nạp bộ não", "xếp giúp tôi", "phân loại tiếp", "nạp tiếp", "tiếp tục".
- Anh/Chị nói **"Nạp bộ não từ thư mục <đường dẫn>"** (Windows `D:\Tai lieu`, Mac `/Users/ten/Tai lieu`) hoặc đưa đường dẫn một tệp.
- Anh/Chị dán link website, đoạn giới thiệu, bảng giá, bài viết, tin nhắn.
- Có tệp mới trong `00_HOP_THU_NHAP/` (trừ các tệp hướng dẫn/điều khiển: `HUONG_DAN_BO_TAI_LIEU_VAO_DAY.md`, `CAU_HOI_CHO.md`, `TIEN_DO_NAP.md`).
- "nạp tiếp" mà có `00_HOP_THU_NHAP/TIEN_DO_NAP.md` đang dở: đọc nó và làm tiếp đúng chỗ dừng, không khảo sát lại từ đầu.

## 2. ĐỌC TỪ ĐÂU (Input)
1. **Hộp thư** `00_HOP_THU_NHAP/`: mọi tệp thô (Word, PDF, Excel, ảnh, video, txt, md).
2. **Nội dung dán** trong khung chat.
3. **Link web**: tự truy cập đọc; không đọc được (bị chặn, cần đăng nhập) thì nói rõ và xin Anh/Chị dán nội dung.
4. **Đường dẫn thư mục/tệp bất kỳ trên máy.** Thư mục này là **NGUỒN CHỈ ĐỌC**: tuyệt đối không ghi, không đổi tên, không di chuyển, không xóa, không tạo tệp ở đó.
5. `INDEX.md` và `NHAT_KY_PHAN_LOAI.md` để biết bộ não đang có gì, tránh nạp trùng.

## 3. CÁC BƯỚC CHUẨN (SOP)

### Bước 1. Khảo sát (chỉ đọc, chưa ghi gì vào bộ não)
- Đếm tệp theo loại (văn bản, bảng tính, PDF, ảnh, video, khác), tổng dung lượng, các thư mục con chính.
- **Bỏ qua:** tệp tạm (`~$*`, `*.tmp`, `Thumbs.db`, `.DS_Store`), `.git`, `node_modules`, bộ cài (`*.exe`, `*.msi`, `*.dmg`, `*.iso`, `*.zip` lớn của phần mềm). Báo số tệp bỏ qua.
- **Tệp nghi nhạy cảm** (tên có mật khẩu/password, `.env`, `CCCD`, `CMND`, số tài khoản, thẻ, danh sách khách, sao kê): chỉ ghi TÊN vào danh sách "nhạy cảm, em không mở", KHÔNG mở, KHÔNG đọc nội dung.
- Nguồn là hộp thư/chat/link: kiểm kê tương tự, ngắn hơn.

### Bước 2. BẢN ĐỒ PHÂN LOẠI (làm đúng một lần, rồi xin OK một lần)
In bản đồ, **chưa ghi gì**:
```
TIẾN ĐỘ: 10% toàn bộ · Khảo sát xong · 0 câu hỏi chờ · Tiếp theo: Anh/Chị gõ OK

BẢN ĐỒ PHÂN LOẠI (từ: <nguồn>)
| Nhóm tệp (số tệp, dung lượng) | Đưa vào ngăn | Ngăn con em đề xuất tạo | Cách xử lý (đọc ghi nội dung / chép gốc / chỉ ghi đường dẫn) |
Tệp nhạy cảm em không mở: <tên>
Ước tính: N tệp, X lô (mỗi lô ≤ 20 tệp hoặc một chủ đề)
Câu hỏi trước khi chạy (tối đa 3): ...
Anh/Chị gõ "OK" để em chạy hết; hoặc "sửa ...", "bỏ nhóm ..."
```
- Ngăn đích: 01 cá nhân/thương hiệu · 02 sản phẩm/giá · 03 khách hàng/FAQ · 04 giọng văn · 05 quy trình · 06 media và tài liệu gốc. Việc cần làm, lịch hẹn thì đưa vào `09_CONG_VIEC_VA_LICH/` đúng khuôn cột của sổ.
- **Nhiều thương hiệu:** tạo ngăn con theo thương hiệu bên trong từng ngăn 01–05, ví dụ `02_SAN_PHAM_VA_BANG_GIA/<ten-thuong-hieu>/` (tên chữ thường, không dấu, nối gạch ngang). Phần cá nhân của chủ sở hữu dùng chung, để ở ngăn 01 gốc.
- Học viên gõ **OK một lần cho cả bản đồ**; sau đó không hỏi duyệt từng lô.

### Bước 3. Tự chạy theo lô
- Mỗi lô tối đa 20 tệp hoặc một chủ đề. Mỗi lô: đọc, bóc tách thành mẩu thông tin, ghi vào đúng ngăn/tệp (khuôn mục Bước 4), cập nhật INDEX, nhật ký.
- **Đầu mỗi báo cáo lô** là khối TIẾN ĐỘ (tối đa 4 dòng): % toàn bộ, % lô đang làm, số câu hỏi chờ, việc tiếp theo.
- **Chỉ DỪNG hỏi ngay** khi gặp: (1) giá hoặc chính sách MÂU THUẪN với bản đã có trong bộ não; (2) thông tin nhạy cảm; (3) chuyện đời tư/gia đình. Hỏi từng câu, kèm đề xuất của em.
- **Chỗ không chắc khác:** KHÔNG dừng. Ghi vào `00_HOP_THU_NHAP/CAU_HOI_CHO.md` (mỗi câu một dòng: số thứ tự, câu hỏi, nguồn, đề xuất của em), làm tiếp. Hết các lô thì hỏi gộp một lượt cuối, từng câu một, kèm đề xuất.
- Sau mỗi lô lưu trạng thái vào `00_HOP_THU_NHAP/TIEN_DO_NAP.md`: nguồn, đường dẫn bản đồ đã duyệt (chép bản đồ vào tệp), lô đã xong, lô còn lại, ngày giờ. Bị gián đoạn thì lần sau Anh/Chị gõ "nạp tiếp" là làm tiếp. Nạp xong hoàn toàn thì ghi "HOÀN TẤT" ở đầu tệp.

### Bước 4. Cách ghi
- **Tệp `.md` trong ngăn:** thêm mục ở cuối phần liên quan: `### [yyyy-mm-dd] Tiêu đề ngắn` · `Nguồn: tên tệp/đường dẫn/link` · các gạch đầu dòng. Giữ nguyên số liệu, giá, tên riêng. Cập nhật thẻ `cap_nhat`, `tu_khoa` đầu tệp (nếu tệp có thẻ).
- **Cập nhật thông tin cũ:** không xóa. Gạch bỏ `~~dòng cũ~~` kèm "(thay bằng bản ngày yyyy-mm-dd)", rồi ghi dòng mới.
- **Chép bản gốc:** văn bản, PDF, Excel nhỏ (≤ 50 MB): chép MỘT bản vào `06_KHO_MEDIA_VA_TAI_LIEU_GOC/tai-lieu-goc/` với tên chuẩn (dưới đây). **Ảnh, video và mọi tệp > 50 MB: để NGUYÊN chỗ cũ**, không chép; chỉ ghi đường dẫn gốc vào Sổ media của `INDEX.md` (cột "Nằm ở"). Tệp trong hộp thư 00 thì chuyển (không xóa) vào `06_.../anh/`, `video/`, `tai-lieu-goc/` như v2.
- **Tên chuẩn:** `yyyy-mm-dd_nhom_mo-ta-ngan.duoi`; chữ thường, không dấu, nối bằng gạch ngang; nhóm ∈ `ca-nhan`, `thuong-hieu`, `san-pham`, `bang-gia`, `khach-hang`, `giong-van`, `quy-trinh`, `khac`. Trùng tên thì thêm `-02`. Ảnh/video: tự mở xem nội dung và tự đặt tên + mô tả một dòng, không bắt Anh/Chị nghĩ tên.
- **Ngăn con tự đề xuất** khi một ngăn có hơn khoảng 15 mục hoặc có nhóm rõ ràng. Tạo xong ghi vào bảng "Ngăn con" của `INDEX.md`.
- **Cập nhật `INDEX.md` (phần ngoài khối BO-NAO):** dòng tệp (mô tả, từ khóa, ngày, trạng thái "Đã có dữ liệu"), Bảng từ khóa, Sổ media (có cột "Nằm ở"), Mục còn thiếu, dòng "Cập nhật lần cuối". Không sửa trong khối BO-NAO.
- **Nhật ký:** mỗi lần nạp thêm một dòng vào `NHAT_KY_PHAN_LOAI.md` (ngày, lượt/lô, nguồn, đã ghi vào đâu, còn chờ xác nhận).

### Bước 5. Báo xong
- Tóm tắt 3 dòng: đã nạp gì, ngăn nào còn trống, số câu hỏi gộp.
- Hỏi gộp các câu trong `CAU_HOI_CHO.md` (từng câu, kèm đề xuất), ghi câu trả lời vào đúng ngăn, đánh dấu câu đã xong.
- Gợi ý 3 việc thử ngay (viết một bài đúng giọng, soạn tin báo giá, tóm tắt "Anh/Chị là ai" trong 5 dòng).

## 4. ĐẦU RA VÀ LUẬT CẤM (Output)
**Đầu ra:** bản đồ rõ ràng (một lần), báo cáo lô có TIẾN ĐỘ %, tệp `.md` có từ khóa, `INDEX.md`, `NHAT_KY_PHAN_LOAI.md`, `TIEN_DO_NAP.md` luôn khớp thực tế.

**Cấm tuyệt đối:**
1. Ghi, đổi tên, di chuyển, xóa bất cứ thứ gì trong thư mục nguồn của Anh/Chị.
2. Ghi vào `08_XUONG_VIDEO/`, `10_NHAN_SU_SO/`, `.may-video/`; sửa khối `XUONG-VIDEO`, `NHAN-SU-SO` trong `CLAUDE.md`, `AGENTS.md`, `INDEX.md`.
3. Ghi bản đồ hoặc bắt đầu nạp trước khi Anh/Chị gõ OK.
4. Bịa số liệu, giá, tên riêng; suy diễn thành sự thật.
5. Xóa dữ liệu cũ hoặc tệp gốc (chỉ gạch bỏ kèm ngày).
6. Mở/chép nội dung tệp nhạy cảm; tự ghi thông tin nhạy cảm vào bộ não.
7. Dùng văn mẫu sáo rỗng khi viết ngăn giọng văn: chỉ chép câu chữ thật của chủ sở hữu.
8. Tạo ngăn `07_...` hoặc `08_...` (dành cho bộ cài khác).
