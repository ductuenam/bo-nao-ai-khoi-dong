---
name: phan-loai-bo-nao
description: Nạp và phân loại dữ liệu vào Bộ Não Thứ Hai của chủ sở hữu. Dùng khi Anh/Chị nói "phân loại cho tôi vào bộ não", "nạp bộ não", "phân loại tiếp", "tiếp tục", hoặc khi dán link website, đoạn văn, bảng giá, hoặc thả file vào 00_HOP_THU_NHAP. Làm từng lượt, luôn đề xuất và chờ duyệt trước khi ghi.
---

# SKILL: Phân loại vào Bộ Não (4 mảnh)

## 1. KHI NÀO GỌI (Trigger)
- Anh/Chị nói: "phân loại cho tôi vào bộ não", "nạp bộ não", "xếp giúp tôi", "phân loại tiếp", "tiếp tục".
- Anh/Chị dán link website, đoạn giới thiệu, bảng giá, bài viết, tin nhắn.
- Có file mới trong `00_HOP_THU_NHAP/` (trừ `HUONG_DAN_BO_TAI_LIEU_VAO_DAY.md`).

## 2. ĐỌC TỪ ĐÂU (Input)
1. `00_HOP_THU_NHAP/`: mọi file thô (Word, PDF, Excel, ảnh, video, txt, md).
2. Nội dung Anh/Chị gõ hoặc dán trong khung chat.
3. Link website: tự truy cập đọc. Nếu không đọc được (bị chặn, cần đăng nhập), nói rõ và xin Anh/Chị dán nội dung vào chat.
4. `INDEX.md` và `NHAT_KY_PHAN_LOAI.md` để biết bộ não đang có gì và tránh nạp trùng.

## 3. CÁC BƯỚC CHUẨN (SOP)

### Bước 1. Kiểm kê và chia lượt
- Liệt kê nguồn đang chờ: file trong hộp thư, nội dung trong chat, link.
- Nếu nhiều nguồn, **chia thành các lượt nhỏ** (mỗi lượt tối đa khoảng 5 nguồn hoặc một nhóm cùng chủ đề). Báo: "Có N nguồn, em xử lý làm X lượt. Lượt 1 gồm...".
- Nếu hộp thư trống và chat chưa có gì: hướng dẫn 3 cách nạp (thả file / dán link / gõ thông tin) rồi dừng.

### Bước 2. Bóc tách lượt hiện tại
- Đọc nguồn của lượt này, tách thành từng **mẩu thông tin** có ý nghĩa.
- Gán mỗi mẩu vào đúng ngăn:

| Loại thông tin | Ngăn | File đích |
| :-- | :-- | :-- |
| Hồ sơ Founder, kinh nghiệm, thế mạnh, câu chuyện, sứ mệnh, thương hiệu | `01_CA_NHAN_VA_THUONG_HIEU` | `ho_so_founder_va_thuong_hieu.md` |
| Sản phẩm, dịch vụ, gói, bảng giá, ưu đãi, chính sách, bảo hành | `02_SAN_PHAM_VA_BANG_GIA` | `danh_muc_san_pham_va_bang_gia.md` |
| Khách hàng mục tiêu, nỗi đau, phản đối, câu hỏi hay gặp | `03_KHACH_HANG_MUC_TIEU` | `chan_dung_khach_hang_va_faq.md` |
| Cách xưng hô, từ ngữ đặc trưng, từ cấm, bài viết mẫu | `04_GIONG_VAN_VA_NGON_TU` | `quy_chuan_giong_van_va_tu_cam.md` |
| Quy trình làm việc, kịch bản tư vấn, biểu mẫu | `05_QUY_TRINH_VA_CONG_VIEC` | `quy_trinh_va_kich_ban_chuan.md` |
| Ảnh, video, PDF, Excel gốc | `06_KHO_MEDIA_VA_TAI_LIEU_GOC` | `anh/`, `video/`, `tai-lieu-goc/` |

- Một mẩu thuộc nhiều ngăn thì ghi vào ngăn chính và ghi chú tham chiếu chéo.
- Ảnh và video: **AI BẮT BUỘC tự mở xem nội dung ảnh/video** (hoặc đọc khung hình/thông tin file nếu môi trường không phát được video) và **LUÔN TỰ ĐỀ XUẤT SẴN tên file mới hoàn chỉnh** theo chuẩn `yyyy-mm-dd_nhom_mo-ta-ngan.duoi` kèm 1 dòng mô tả ngắn về nội dung AI nhìn thấy. **KHÔNG bắt Anh/Chị phải tự nghĩ tên** — Anh/Chị chỉ việc nhìn bảng đề xuất rồi gõ "OK" cho nhanh; nếu tên nào chưa ưng ý Anh/Chị sẽ báo chỉnh lại sau.
- Mẩu mơ hồ hoặc thiếu: đưa vào mục **"Cần Anh/Chị xác nhận"**, không đoán.
- Thông tin nhạy cảm (mật khẩu, số tài khoản, CCCD, số thẻ): **không đề xuất ghi**, nhắc nên giữ ở nơi an toàn.

### Bước 3. Lập BẢNG ĐỀ XUẤT và DỪNG LẠI XIN DUYỆT (bước bắt buộc)
In đúng khuôn này, **chưa ghi bất cứ thứ gì**:

```
LƯỢT 1/N · Em đã đọc: [liệt kê nguồn]

| # | Thông tin (tóm tắt) | Đưa vào ngăn / file | Từ khóa |
| 1 | ...                 | 02 / danh_muc_san_pham_va_bang_gia.md | giá, gói cơ bản |

ĐỔI TÊN FILE ẢNH / VIDEO / TÀI LIỆU (em đã xem nội dung và đề xuất sẵn):
| # | File gốc | Tên mới em đề xuất | Nội dung em nhìn thấy | Cất vào |
| A1 | IMG_9382.jpg | 2026-11-21_san-pham_banner-khoa-hoc.jpg | Ảnh banner khóa học | 06/anh/ |
| V1 | zalo_01.mp4 | 2026-11-21_thuong-hieu_video-gioi-thieu.mp4 | Video giới thiệu sản phẩm | 06/video/ |

CẦN ANH/CHỊ XÁC NHẬN: [câu hỏi nếu có]

Anh/Chị đồng ý chứ?
• Gõ "OK" để em ghi toàn bộ
• Gõ "OK trừ số 2, 5" hoặc "sửa số 3: ..." để chỉnh
• Gõ "bỏ" để em bỏ qua lượt này
```
- **Không bao giờ** ghi, đổi tên hay di chuyển file trước khi Anh/Chị trả lời đồng ý.

### Bước 4. Ghi sau khi được duyệt
- **Ghi vào file `.md`**: thêm mục mới ở cuối phần liên quan, theo khuôn:
  `### [yyyy-mm-dd] Tiêu đề ngắn` · `Nguồn: tên file hoặc link` · các gạch đầu dòng nội dung. Giữ nguyên số liệu, giá, tên riêng.
- **Cập nhật thông tin cũ**: không xóa. Gạch bỏ dòng cũ `~~...~~` kèm "(thay bằng bản ngày yyyy-mm-dd)", rồi ghi dòng mới.
- **Tên file media chuẩn**: `yyyy-mm-dd_nhom_mo-ta-ngan.duoi`. Chữ thường, không dấu, nối bằng gạch ngang, nhóm là một trong `ca-nhan`, `thuong-hieu`, `san-pham`, `bang-gia`, `khach-hang`, `giong-van`, `quy-trinh`, `khac`. Trùng tên thì thêm `-02`.
- **File gốc** sau khi xử lý: chuyển (không xóa) vào `06_KHO_MEDIA_VA_TAI_LIEU_GOC/anh/`, `video/` hoặc `tai-lieu-goc/` theo loại. Nội dung chat hoặc link đã bóc: lưu bản gốc thành `yyyy-mm-dd_nguon-chat_mo-ta.md` trong `tai-lieu-goc/` để truy vết.
- **Thẻ ở đầu mỗi file `.md`**: cập nhật `cap_nhat` và bổ sung `tu_khoa`.
- **Cập nhật `INDEX.md`**: dòng của file (mô tả, từ khóa, ngày, trạng thái "Đã có dữ liệu"), thêm từ khóa mới vào Bảng từ khóa, thêm ảnh/video mới vào Sổ media.
- **Ghi `NHAT_KY_PHAN_LOAI.md`**: ngày, lượt, nguồn đã xử lý, ghi vào đâu, mục chờ xác nhận.

### Bước 5. Báo xong và hỏi bước tiếp
- Báo ngắn: "Xong lượt X/N. Đã lưu M mẩu thông tin vào [các ngăn]. Đã đổi tên K file."
- Còn lượt sau: "Còn Y nguồn. Em làm tiếp lượt X+1 nhé?" (Anh/Chị gõ "tiếp tục").
- Hết nguồn: tóm tắt 3 dòng bộ não hiện có, nêu **mục còn thiếu** (ngăn nào còn trống), rồi gợi ý **3 việc thử ngay** để thấy sức mạnh (ví dụ: "Viết 1 bài đăng Facebook đúng giọng của Anh/Chị", "Soạn tin nhắn báo giá cho khách", "Tóm tắt Anh/Chị là ai trong 5 dòng để dùng làm giới thiệu").
- Nhắc: hôm sau chỉ cần nhắn **"phân loại cho tôi vào bộ não"**, em sẽ đọc và xếp tiếp.

## 4. ĐẦU RA VÀ LUẬT CẤM (Output)
**Đầu ra:** bảng đề xuất rõ ràng mỗi lượt; file `.md` có thẻ từ khóa; media đặt tên chuẩn; `INDEX.md` và `NHAT_KY_PHAN_LOAI.md` luôn khớp thực tế.

**Cấm tuyệt đối:**
1. Ghi, đổi tên, di chuyển khi chưa được duyệt.
2. Làm một lúc tất cả nguồn, bỏ qua việc chia lượt.
3. Bịa số liệu, giá, tên riêng hoặc suy diễn thành sự thật.
4. Xóa dữ liệu cũ hoặc file gốc.
5. Tự ghi thông tin nhạy cảm.
6. Dùng văn mẫu sáo rỗng khi viết nội dung vào ngăn giọng văn: chỉ chép câu chữ thật của chủ sở hữu.
