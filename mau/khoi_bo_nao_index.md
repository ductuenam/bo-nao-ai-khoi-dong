# BẢN ĐỒ TỔNG CỦA BỘ NÃO (Bộ Não v3.0.0)

> AI đọc tệp này **đầu tiên** để biết bộ não có gì và mở đúng chỗ. Khối này do bộ cài quản lý; các bảng dữ liệu bên dưới khối là của Anh/Chị và AI tự cập nhật sau mỗi lần nạp.

## Các ngăn
| Ngăn | Nội dung | Ghi chú |
| :-- | :-- | :-- |
| `00_HOP_THU_NHAP/` | Nơi thả tệp thô, `CAU_HOI_CHO.md`, `TIEN_DO_NAP.md` | Chỉ chứa việc đang chờ |
| `01_CA_NHAN_VA_THUONG_HIEU/` | Hồ sơ chủ sở hữu, câu chuyện, thương hiệu | |
| `02_SAN_PHAM_VA_BANG_GIA/` | Sản phẩm, dịch vụ, bảng giá, chính sách | |
| `03_KHACH_HANG_MUC_TIEU/` | Chân dung khách, nỗi đau, câu hỏi thường gặp | |
| `04_GIONG_VAN_VA_NGON_TU/` | Xưng hô, từ đặc trưng, từ cấm, bài mẫu | |
| `05_QUY_TRINH_VA_CONG_VIEC/` | Quy trình, kịch bản tư vấn, biểu mẫu | |
| `06_KHO_MEDIA_VA_TAI_LIEU_GOC/` | Ảnh, video, tài liệu gốc đã đặt tên chuẩn | |
| `09_CONG_VIEC_VA_LICH/` | `SO_VIEC.md`, `LICH_HEN.md`, `NHAT_KY.md` | Việc, hẹn, nhật ký hằng ngày |
| `08_XUONG_VIDEO/` (nếu có) | Xưởng Video AI | Chỉ có khi đã cài xưởng; bộ não không ghi vào đây |
| `10_NHAN_SU_SO/` (nếu có) | Đội trợ lý số | Chỉ có khi đã cài nhân sự số; bộ não không ghi vào đây |

Ngăn nào không có thật trong thư mục thì bỏ qua. Nhiều thương hiệu: trong từng ngăn 01–05 có thể có ngăn con theo tên thương hiệu (xem bảng "Ngăn con" bên dưới khối).

## Hỏi gì thì mở đâu
| Anh/Chị hỏi | Mở |
| :-- | :-- |
| Thông tin về chủ sở hữu, sản phẩm, giá, khách, giọng văn, quy trình | `INDEX.md` (bảng từ khóa) rồi đúng ngăn 01–06 |
| Việc hôm nay, việc quá hạn | `09_CONG_VIEC_VA_LICH/SO_VIEC.md` và `LICH_HEN.md` |
| Đã làm gì hôm qua / tuần này | `09_CONG_VIEC_VA_LICH/NHAT_KY.md` |
| Có trợ lý nào, ai làm được việc gì | `10_NHAN_SU_SO/DOI_NHAN_SU.md` |
| Có kỹ năng nào | `10_NHAN_SU_SO/SO_KY_NANG.md` |
| Làm video | `08_XUONG_VIDEO/CHI_MUC_XUONG.md` |
| Đã nạp gì, còn dở gì | `NHAT_KY_PHAN_LOAI.md`, `00_HOP_THU_NHAP/TIEN_DO_NAP.md`, `00_HOP_THU_NHAP/CAU_HOI_CHO.md` |
