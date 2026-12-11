<!-- BO-NAO:BEGIN -->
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
<!-- BO-NAO:END -->

# CÂY CHỈ MỤC BỘ NÃO (dữ liệu của Anh/Chị)

**Cập nhật lần cuối:** (chưa có)

## 1. Cây chỉ mục
| Ngăn / File | Mô tả | Từ khóa | Cập nhật | Trạng thái |
| :-- | :-- | :-- | :-- | :-- |
| [01 · ho_so_founder_va_thuong_hieu.md](01_CA_NHAN_VA_THUONG_HIEU/ho_so_founder_va_thuong_hieu.md) | Hồ sơ Founder, câu chuyện, thương hiệu | | | chưa có dữ liệu |
| [02 · danh_muc_san_pham_va_bang_gia.md](02_SAN_PHAM_VA_BANG_GIA/danh_muc_san_pham_va_bang_gia.md) | Sản phẩm, dịch vụ, bảng giá, chính sách | | | chưa có dữ liệu |
| [03 · chan_dung_khach_hang_va_faq.md](03_KHACH_HANG_MUC_TIEU/chan_dung_khach_hang_va_faq.md) | Chân dung khách, nỗi đau, FAQ | | | chưa có dữ liệu |
| [04 · quy_chuan_giong_van_va_tu_cam.md](04_GIONG_VAN_VA_NGON_TU/quy_chuan_giong_van_va_tu_cam.md) | Xưng hô, từ đặc trưng, từ cấm, bài mẫu | | | chưa có dữ liệu |
| [05 · quy_trinh_va_kich_ban_chuan.md](05_QUY_TRINH_VA_CONG_VIEC/quy_trinh_va_kich_ban_chuan.md) | Quy trình, kịch bản tư vấn, biểu mẫu | | | chưa có dữ liệu |
| [06 · KHO_MEDIA_VA_TAI_LIEU_GOC](06_KHO_MEDIA_VA_TAI_LIEU_GOC/) | Ảnh, video, tài liệu gốc đã đặt tên chuẩn | | | chưa có dữ liệu |
| [09 · SO_VIEC.md](09_CONG_VIEC_VA_LICH/SO_VIEC.md) | Sổ việc cần làm | việc, hạn | | sổ mẫu |
| [09 · LICH_HEN.md](09_CONG_VIEC_VA_LICH/LICH_HEN.md) | Lịch hẹn, cuộc họp, nhắc việc | lịch, hẹn | | sổ mẫu |
| [09 · NHAT_KY.md](09_CONG_VIEC_VA_LICH/NHAT_KY.md) | Nhật ký hằng ngày | nhật ký | | sổ mẫu |

## 2. Bảng từ khóa (tra nhanh)
| Từ khóa | Nằm ở file | Ghi chú |
| :-- | :-- | :-- |
| (AI sẽ thêm khi nạp dữ liệu) | | |

## 3. Sổ media (ảnh, video, tài liệu gốc)
| Tên file chuẩn | Loại | Nội dung | Liên quan tới | Nằm ở |
| :-- | :-- | :-- | :-- | :-- |
| (AI sẽ thêm khi nạp dữ liệu) | | | | |

Cột "Nằm ở": đường dẫn trong `06_.../` nếu tệp đã được chép vào bộ não; nếu là ảnh/video/tệp lớn để nguyên chỗ cũ thì ghi đường dẫn gốc trên máy.

## 4. Ngăn con (tạo thêm khi một ngăn nhiều mục hoặc có nhiều thương hiệu)
| Ngăn con | Nằm trong ngăn | Nội dung | Ngày tạo |
| :-- | :-- | :-- | :-- |
| (chưa có) | | | |

## 5. Mục còn thiếu cần nạp tiếp
- Các ngăn 01–06 đang trống. Bắt đầu bằng 20% cốt lõi: hồ sơ cá nhân/công ty, sản phẩm chủ lực, bảng giá, giọng văn.
