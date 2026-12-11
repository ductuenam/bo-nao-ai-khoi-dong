# CAI_DAT.md — Quy trình cài và cập nhật Bộ Não AI Khởi Động v3.0.0

> Dành cho Claude (hoặc AI khác) đang làm việc cho học viên. Đọc toàn bộ tệp này rồi làm ĐÚNG từng bước. Không cần git, Python, quyền quản trị.
> Một câu lệnh duy nhất cho mọi trường hợp: chưa có bộ não thì tạo mới; có rồi thì bổ sung/nâng cấp tại chỗ; chạy lại bao nhiêu lần cũng an toàn.

## 0. Ngôn ngữ và cách báo cáo (với học viên)
- Tiếng Việt đời thường, xưng **"em"**, gọi **"Anh/Chị"**. Không thuật ngữ kỹ thuật (không nói "block", "hash", "frontmatter"; nói "phần luật của bộ não", "tệp").
- Mọi báo cáo mở đầu bằng khối **TIẾN ĐỘ** tối đa 4 dòng:
  ```
  TIẾN ĐỘ: <x>% toàn bộ · Đang làm: <việc> (<y>%) · Câu hỏi chờ: <n> · Tiếp theo: <việc>
  ```
  Mốc gợi ý: 10% nhận diện · 25% sao lưu · 60% tạo/bổ sung ngăn và tệp · 80% cập nhật phần luật + kỹ năng · 95% ghi phiên bản · 100% bảng kiểm.
- Thuật ngữ trong tệp này: **A** = thư mục nguồn (nơi có tệp `CAI_DAT.md` này, đã giải nén; chỉ đọc), **B** = thư mục bộ não của học viên (thư mục Claude đang mở). Mọi thay đổi chỉ ở B.

## 1. Việc đầu tiên: nhận diện
Làm lần lượt, dừng ở điều kiện đầu tiên đúng:

1. **Trạm ZAIOS:** B có tệp `ZAIOS.md` → DỪNG, không ghi gì, nói: "Máy này là Trạm ZAIOS, đã có bộ não và nhân sự số riêng, không cài gói này."
2. **Thư mục đồng bộ đám mây:** đường dẫn B có `OneDrive`, `Google Drive`, `GoogleDrive`, `iCloud`, `Dropbox` → cảnh báo: "Thư mục này đang được đồng bộ lên mạng, dữ liệu bộ não sẽ bị đẩy lên đó. Anh/Chị có muốn em tiếp tục không?" Chờ trả lời.
3. Nếu A là thư mục tạm vừa giải nén: đó là thư mục tạm của máy, KHÔNG phải B. Nếu B trùng A hoặc nằm trong A → DỪNG và hỏi Anh/Chị mở lại đúng thư mục bộ não.
4. Phân loại B vào **một trong 5 trạng thái** (bỏ qua tệp ẩn hệ thống như `.DS_Store`, `Thumbs.db`):

| Trạng thái | Dấu hiệu | Việc sẽ làm |
| :-- | :-- | :-- |
| **T0 · Trống** | không có tệp/thư mục nào | Cài mới đầy đủ |
| **T1 · Có tệp lạ, chưa có bộ não** | có tệp, nhưng KHÔNG có `00_HOP_THU_NHAP/`, KHÔNG có `.bo-nao.json` | Giữ nguyên tệp lạ, tạo bộ não bên cạnh |
| **T2 · Bộ não v2** | có `00_HOP_THU_NHAP/`, `01_CA_NHAN_VA_THUONG_HIEU/`, `INDEX.md`, KHÔNG có `.bo-nao.json`, chưa có xưởng | Nâng cấp tại chỗ |
| **T3 · Bộ não v2 + Xưởng Video** | như T2, và có một thư mục con chứa `xuong.json` + `tai-nguyen/` (thường `08_XUONG_VIDEO/`) hoặc có khối `XUONG-VIDEO` trong `CLAUDE.md`/`INDEX.md` | Nâng cấp tại chỗ, không đụng xưởng |
| **T4 · Đã v3** | có `.bo-nao.json` có `"ten": "bo-nao-ai-khoi-dong"` | So phiên bản, xem mục 2 |

   T1 cũng bao gồm thư mục chỉ có Xưởng Video (có `08_XUONG_VIDEO/` nhưng chưa có `00_...`). Nếu có xưởng ở T1 thì coi như T3 về mặt "không đụng xưởng".
5. Nói cho học viên biết trạng thái em nhận ra (1–2 câu) rồi làm luôn, không chờ duyệt (chỉ việc em sắp làm là tạo thêm, không xóa gì).

## 2. Kiểm "ĐÃ LÀ BẢN MỚI NHẤT" (chạy lại câu lệnh = cập nhật)
Ở T4 (hoặc bất kỳ lúc nào có `.bo-nao.json`): nếu `phien_ban` = `3.0.0` **và** tất cả điều sau đúng thì chỉ báo `✔ ĐÃ LÀ BẢN MỚI NHẤT (3.0.0)` kèm bảng kiểm ngắn, **KHÔNG ghi bất cứ thứ gì** (không sao lưu, không ghi lại `.bo-nao.json`):
- đủ các tệp trong danh sách "tạo nếu chưa có" (mục 4);
- `.claude/skills/phan-loai-bo-nao/SKILL.md` và `.agents/skills/phan-loai-bo-nao/SKILL.md` giống hệt bản ở A (so từng byte, ví dụ `Get-FileHash` / `shasum -a 256`);
- khối BO-NAO trong `CLAUDE.md`, `AGENTS.md`, `INDEX.md` có nội dung giống `mau/khoi_bo_nao_claude.md`, `mau/khoi_bo_nao_agents.md`, `mau/khoi_bo_nao_index.md` (bỏ qua khác biệt khoảng trắng/xuống dòng).

Thiếu một điều nào, hoặc `phien_ban` cũ hơn: làm mục 3–9 (chỉ sửa đúng phần thiếu/cũ), rồi báo "đã cập nhật lên 3.0.0".

## 3. Sao lưu (trước khi sửa hay ghi đè bất kỳ tệp đã có)
Chỉ khi sắp sửa/ghi đè ít nhất một tệp đã có, tạo `B/.sao-luu/<yyyymmdd-hhmm>-bo-nao/` và chép vào đó bản hiện tại của từng tệp sắp bị sửa, **giữ nguyên đường dẫn tương đối**. Các tệp có thể bị sửa: `CLAUDE.md`, `AGENTS.md`, `INDEX.md`, `README.md` (nếu là bản v2), `.claude/skills/phan-loai-bo-nao/SKILL.md`, `.agents/skills/phan-loai-bo-nao/SKILL.md`, `.bo-nao.json`. Không có tệp nào cần sửa (cài mới thuần túy) thì không tạo thư mục sao lưu.

## 4. Tạo cái chưa có (KHÔNG BAO GIỜ ghi đè tệp đã có)
Với mỗi tệp trong danh sách, **chưa có ở B thì chép từ A** (tạo thư mục cha nếu cần); có rồi thì giữ nguyên, không đụng. Tệp dữ liệu của học viên (các `.md` trong ngăn, `NHAT_KY_PHAN_LOAI.md`, ba sổ ngăn 09, tệp trong `00` và `06`) tuyệt đối không ghi đè.

- `00_HOP_THU_NHAP/HUONG_DAN_BO_TAI_LIEU_VAO_DAY.md`
- `01_CA_NHAN_VA_THUONG_HIEU/ho_so_founder_va_thuong_hieu.md`
- `02_SAN_PHAM_VA_BANG_GIA/danh_muc_san_pham_va_bang_gia.md`
- `03_KHACH_HANG_MUC_TIEU/chan_dung_khach_hang_va_faq.md`
- `04_GIONG_VAN_VA_NGON_TU/quy_chuan_giong_van_va_tu_cam.md`
- `05_QUY_TRINH_VA_CONG_VIEC/quy_trinh_va_kich_ban_chuan.md`
- `06_KHO_MEDIA_VA_TAI_LIEU_GOC/anh/README.md`, `.../tai-lieu-goc/README.md`, `.../video/README.md`
- `09_CONG_VIEC_VA_LICH/SO_VIEC.md`, `LICH_HEN.md`, `NHAT_KY.md` (ba sổ mẫu; bảng đúng khuôn cột, KHÔNG đổi cột)
- `NHAT_KY_PHAN_LOAI.md`
- `README.md`: chưa có thì chép; có rồi mà dòng đầu chứa `(v2.0)` (bản v2 nguyên bản) thì sao lưu rồi thay bằng bản của A; còn lại giữ nguyên.

**Tuyệt đối không tạo** ngăn `07_...` hay `08_...`, không đụng `08_XUONG_VIDEO/`, `10_NHAN_SU_SO/`, `.may-video/` và mọi tệp/thư mục lạ khác của học viên.
**Không chép** sang B: `CAI_DAT.md`, `CAU_LENH_CAI.md`, `CAU_LENH_KICH_HOAT_1_CHAM.txt`, `nang-cap/`, `mau/`, `_bao_cao/`, `.git/`, `.gitignore`.

## 5. Ghi/thay "phần luật của bộ não" trong CLAUDE.md, AGENTS.md, INDEX.md
Mỗi tệp có phần do bộ não quản lý, nằm giữa hai dấu `<!-- BO-NAO:BEGIN -->` và `<!-- BO-NAO:END -->`. Nội dung (chỉ phần giữa, không kèm dấu) lấy từ A:

| Tệp ở B | Nội dung phần BO-NAO lấy từ |
| :-- | :-- |
| `CLAUDE.md` | `mau/khoi_bo_nao_claude.md` |
| `AGENTS.md` | `mau/khoi_bo_nao_agents.md` |
| `INDEX.md` | `mau/khoi_bo_nao_index.md` |

Cách ghi (cùng cách xưởng video dùng): `BEGIN` + xuống dòng + nội dung + xuống dòng + `END`.
- **Tệp đã có phần BO-NAO:** thay đúng đoạn giữa hai dấu; mọi thứ bên ngoài giữ nguyên từng byte.
- **Tệp chưa tồn tại:**
  - `CLAUDE.md`, `AGENTS.md`: tạo tệp chỉ chứa phần BO-NAO.
  - `INDEX.md`: chép nguyên `INDEX.md` của A (gồm phần BO-NAO và các bảng dữ liệu).
- **Tệp đã có, chưa có phần BO-NAO, và KHÔNG phải bản v2 nguyên bản** (ví dụ chỉ có khối `XUONG-VIDEO` hoặc luật riêng của học viên): **chèn phần BO-NAO LÊN ĐẦU tệp**, giữ nguyên phần còn lại.
- **Nâng cấp từ v2** (`CLAUDE.md`/`AGENTS.md` chứa luật v2, không có dấu BO-NAO): so phần văn bản nằm NGOÀI mọi khối đánh dấu (`XUONG-VIDEO`, `NHAN-SU-SO`...) với bản mẫu v2 là `nang-cap/v2/CLAUDE_v2.md` (hay `AGENTS_v2.md`), bỏ qua khoảng trắng, xuống dòng và dòng trống.
  - Trùng mẫu v2: thay toàn bộ phần văn bản v2 đó bằng phần BO-NAO (đặt lên đầu); các khối khác giữ nguyên.
  - Có dòng/đoạn học viên tự thêm (không có trong mẫu v2): sau phần BO-NAO, thêm tiêu đề `## Ghi chú riêng của Anh/Chị` rồi chép các dòng đó vào, giữ nguyên chữ. Bản gốc đã nằm trong `.sao-luu/`. Báo cho học viên biết có ghi chú riêng được giữ lại.
- **`INDEX.md` đã có (v2 hoặc có dữ liệu):** giữ nguyên MỌI bảng dữ liệu; chỉ chèn phần BO-NAO lên đầu. Nếu `INDEX.md` chưa có tiêu đề `# CÂY CHỈ MỤC BỘ NÃO` (ví dụ tệp chỉ có khối của xưởng), thì sau khối BO-NAO và các khối sẵn có, nối thêm cuối tệp phần "dữ liệu của Anh/Chị" lấy từ `INDEX.md` của A (từ dòng `# CÂY CHỈ MỤC BỘ NÃO` trở xuống).
  - INDEX v2 có bảng "Sổ media" 4 cột: giữ nguyên, không sửa cột. Từ lần nạp sau, AI ghi thêm cột "Nằm ở" bằng cách thêm cột vào bảng (đã có trong skill).
  - Thiếu dòng `09` trong bảng cây chỉ mục: thêm 3 dòng `09 · SO_VIEC.md`, `LICH_HEN.md`, `NHAT_KY.md` (lấy mẫu từ INDEX của A) vào cuối bảng "Cây chỉ mục".
- Khối `XUONG-VIDEO`, `NHAN-SU-SO` ở bất kỳ tệp nào: **không đụng một ký tự**. Sau khi ghi, đọc lại để chắc các khối đó còn nguyên.

## 6. Kỹ năng phan-loai-bo-nao (chép cả hai nơi)
Với mỗi đích `B/.claude/skills/phan-loai-bo-nao/SKILL.md` và `B/.agents/skills/phan-loai-bo-nao/SKILL.md` (nguồn: `.claude/skills/phan-loai-bo-nao/SKILL.md` ở A):
- Chưa có: tạo thư mục, chép.
- Có và dòng `nguon: bo-nao-ai-khoi-dong` (trong phần `metadata:` đầu tệp): sao lưu rồi ghi đè bằng bản của A.
- Có, KHÔNG có dấu `nguon`, nhưng chứa dòng `# SKILL: Phân loại vào Bộ Não (4 mảnh)` (đúng là kỹ năng v2 của bộ não): sao lưu rồi ghi đè bằng bản của A.
- Có, nhưng không rơi vào hai trường hợp trên (học viên tự viết kỹ năng trùng tên): **bỏ qua, không ghi đè**, báo `⚠ kỹ năng phan-loai-bo-nao của Anh/Chị là bản riêng, em giữ nguyên, chưa cập nhật`.
Không chạm kỹ năng khác (kể cả của xưởng, của nhân sự số).

## 7. Dọn `.git` lỡ có (cài bằng câu lệnh cũ)
Nếu B có thư mục `.git`: đọc `B/.git/config`. Chỉ khi địa chỉ remote chứa `bo-nao-ai-khoi-dong` (tức là do câu lệnh cũ tải về) thì bỏ thư mục `.git` đó, để dữ liệu cá nhân không bị nối ngược lên mạng. Cho vào Thùng rác nếu máy làm được (Windows: `Microsoft.VisualBasic.FileIO.FileSystem.DeleteDirectory(..., 'SendToRecycleBin')`; Mac: `osascript -e 'tell application "Finder" to delete POSIX file "<đường dẫn>"'`), không được thì xóa. Báo cho học viên. Nếu remote là kho khác (kho riêng của học viên): **giữ nguyên**, chỉ nhắc nhẹ.

## 8. Ghi phiên bản (làm cuối cùng, sau khi mọi thứ ở trên xong)
Ghi `B/.bo-nao.json` (một tệp JSON một dòng, chữ viết thẳng):
```
{"ten": "bo-nao-ai-khoi-dong", "phien_ban": "3.0.0", "cai_luc": "<ngày giờ hiện tại, dạng yyyy-mm-ddThh:mm:ss>"}
```
Đã có thì sao lưu rồi ghi lại (chỉ khi phiên bản khác 3.0.0; xem mục 2).

## 9. Dọn dẹp
- Chỉ xóa thư mục giải nén và tệp zip ở **thư mục tạm của máy** (nơi em tải về). Không xóa gì trong B.
- Trong B, cái gì cần bỏ thì hỏi Anh/Chị và chuyển vào Thùng rác.

## 10. Bảng kiểm cuối và 3 câu thử
In bảng kiểm (✔ đã có, ＋ vừa tạo, ↻ vừa cập nhật, ⚠ cần lưu ý):

| Mục | Trạng thái |
| :-- | :-- |
| Trạng thái ban đầu (T0..T4) | … |
| Ngăn 00–06 và 09 | ✔/＋ từng ngăn |
| Phần luật trong CLAUDE.md / AGENTS.md / INDEX.md | ＋ hoặc ↻ |
| Kỹ năng phan-loai-bo-nao (Claude / Antigravity) | ＋ / ↻ / ⚠ |
| Xưởng Video AI (08_XUONG_VIDEO) | còn nguyên / không có |
| Ghi chú riêng được giữ lại | có / không |
| Đã sao lưu | đường dẫn `.sao-luu/...` hoặc "không cần" |
| Phiên bản | 3.0.0 |

Rồi nói với học viên: "Xong rồi ạ. Anh/Chị thử ngay 3 câu này:"
1. `Nạp bộ não từ thư mục <đường dẫn thư mục tài liệu của Anh/Chị>` (em sẽ khảo sát, đưa bản đồ phân loại để Anh/Chị gõ OK một lần).
2. `Ghi giúp tôi: mai 9 giờ hẹn khách báo giá, nhắc trước 30 phút` (em ghi vào sổ lịch hẹn).
3. `Hôm nay tôi có việc gì?`

Nhắc: muốn cập nhật bản mới sau này, chỉ cần dán lại đúng câu lệnh cài. Dữ liệu đã nạp không bị mất.
