# Quản lý Chào phí · Cấp đơn · Bồi thường

Công cụ web (1 file `index.html`) để theo dõi **bản chào phí → Win/Fail → cấp đơn → bồi thường → Loss Ratio**, theo **Nhóm khách hàng (Tập đoàn) → Nhóm dự án → Đối tượng** và theo **Năm UY**.

Mở trực tiếp trên trình duyệt; không cần cài đặt và không cần máy chủ.

## 3 màn hình

| Màn hình | Nội dung |
|---|---|
| **1. Chào phí & Cấp đơn** | Danh sách bản chào: UY, Nhóm KH, Mã Ilead, đối tượng, nhóm dự án, LHBH, L/F, % PTI, hiệu lực từ / đến, STBH, TLP, Phí 100%, Phí PTI, trạng thái, lý do Win/Fail, số HĐ, BT + GĐ PTI, LR. **Bấm vào ô để sửa trực tiếp** (Enter = lưu, Esc = huỷ, Tab = sang ô kế tiếp). **Mỗi cột có nút ▾** để lọc kiểu Excel và sắp xếp. Nút ✎ cuối dòng mở form đầy đủ; nút **＋ Thêm từ Ticket** đọc ticket để tự điền. |
| **2. Bồi thường** | Mỗi vụ tổn thất là 1 dòng gắn với 1 đơn đã cấp. Nút **⬆ Nhập file BT hệ thống (DGQ / TCK)** nạp tự động từ báo cáo bồi thường toàn PTI (xem mục dưới). Các cột: **UY hợp đồng** (năm bắt đầu hiệu lực), ngày XR/TB, nguyên nhân, diễn giải, tình trạng, **% PTI**, Loss 100%, **BT PTI**, **Phí GĐ PTI**, **BT + GĐ PTI**, số HSBT, nguồn. Lọc ▾ theo từng cột và sửa trực tiếp như màn 1. Vụ lấy từ hệ thống (nhãn HT) chỉ sửa được Nguyên nhân và Diễn giải; số tiền theo file DGQ / TCK. Vụ nhập tay: BT PTI = Loss 100% × % PTI (có thể nhập tay để ghi đè). |
| **3. Tổng quan** | Có 2 chế độ, đổi bằng nút năm ở đầu màn hình hoặc bộ lọc **Năm UY**. **Nhiều năm / Tất cả năm** (xu hướng): thẻ KPI có % thay đổi năm gần nhất và tăng trưởng bình quân (CAGR); cột chồng **Phí PTI theo năm × nhóm KH** (bấm tên nhóm ở chú giải để lọc); Phí PTI so với BT + GĐ; đường **LR PTI qua các năm** có ngưỡng 60% / 100%; bảng **Nhóm KH × Năm** (phí, % thay đổi, LR). **Chọn 1 năm** (chi tiết, so với năm trước): KPI có ▲▼ so với năm trước, **tỷ lệ tái tục**; biểu đồ **cầu nối phí** (năm trước → Mới → Tăng phí → Giảm phí → Không tái tục → Đang chào → Chưa tái tục → năm này); **tỷ trọng nhóm KH** (vạch đen = năm trước); bảng **Tình trạng tái tục** (Đã tái tục ↑/↓, Đang chào tái tục, Không tái tục, Hết hạn chưa chào, Chưa đến hạn, Mới) lọc được theo cột; cơ cấu LHBH; bồi thường theo nhóm KH. Khi đang lọc 1 nhóm KH, các biểu đồ chia theo **loại hình** thay cho nhóm KH. Bên dưới là các bảng theo Nhóm KH / Nhóm dự án / LHBH / Leader-Follow (bấm ▸ để xổ dự án), bảng lý do Win/Fail và **Chi tiết theo dự án**. |

Bộ lọc **Nhóm KH**, **Năm UY** (chọn được **một hoặc nhiều năm**) và **Đơn vị (VNĐ/Triệu/Tỷ)** trên thanh tiêu đề áp dụng cho cả 3 màn hình.

**Tái tục** so khớp dự án theo Nhóm KH + Đối tượng (tên dự án) giữa năm trước và năm đang xem. Nếu tên đối tượng khác nhau giữa 2 năm, dự án sẽ bị tính là "Mới" + "Chưa tái tục"; hãy sửa tên đối tượng cho thống nhất.

### Công thức
- Phí PTI = Phí 100% chưa VAT × Tỷ lệ tham gia
- **LR PTI = (BT PTI Paid + BT PTI Ước + Phí giám định PTI) / Phí PTI**, chỉ tính trên các đơn **Đã cấp đơn** (vụ "Từ chối" tính BT bằng 0)
- LR 100% đơn = (BT + GĐ quy về 100%) / Phí 100%
- Win rate = Đã cấp đơn / (Đã cấp đơn + Fail + Không chào nữa)
- Màu LR: xanh khi < 60%, cam khi ≥ 60%, đỏ khi ≥ 100%

## Đọc ticket (Bước 14)
1. Mở ticket trên hệ thống, bấm **Ctrl+A** rồi **Ctrl+C**, sau đó dán vào ô trong công cụ.
   Có thể dùng file **PDF có chữ** thay cho việc dán: in ticket bằng *Save as PDF* của Chrome/Edge rồi kéo-thả file vào.
   PDF in bằng *Microsoft Print to PDF* là ảnh, công cụ không đọc được.
2. Công cụ lấy dữ liệu tại **Bước 14** (UW TSKT xây dựng chương trình gửi đơn vị): mã NVBH, NĐBH, MST, đối tượng, LHBH, loại HĐ, HĐ cũ, hiệu lực, tỷ lệ tham gia, STBH, TLP, phí trước thuế, MKT, payout, cán bộ khai thác.
   Nếu ticket đã có **Bước 16**, công cụ đọc thêm kết quả chào (Thành công → *Đã cấp đơn*), số đơn và ghi chú (Leader/Follow).
3. Các trường tự điền được tô vàng. Hãy kiểm tra lại rồi bấm **Lưu**. Nếu mã ticket đã có trong dữ liệu, công cụ hỏi bạn có muốn cập nhật dòng cũ không.
4. Nhóm KH và Nhóm dự án được đoán từ dữ liệu đã có (theo MST/tên NĐBH/tên tập đoàn); nếu chưa đoán được thì chọn tay.

## Nhập file bồi thường hệ thống (DGQ / TCK)
Dùng file báo cáo bồi thường toàn PTI, sheet `Table`, có các cột `SO_HS`, `SO_GCN`, `TIEN_U`…:
- **DGQ** (đã giải quyết) là **lũy kế từ đầu năm**. Tiền ghi nhận là **Paid**. Với năm cũ, chỉ cần file **DGQ T12** của năm đó.
- **TCK** (tồn chưa giải quyết) là số dư tại cuối kỳ. Tiền ghi nhận là **Ước**.
- Kỳ của file lấy từ tên file (ví dụ `DGQ T11.2026.xlsx` là kỳ 2026-11). Có thể chọn nhiều file, nhiều năm cùng lúc và theo thứ tự bất kỳ. Nhập lại một file không làm nhân đôi số tiền.

Cách công cụ xử lý:
1. **Chỉ lấy BP KHL**: dòng có `DIM_DVI_000 = "000-KHL"`, hoặc số HĐ chứa `000-BKD`, hoặc MA_DVI 000 thuộc phòng BKD. Sau đó **cộng mọi dòng cùng số HSBT ở mọi đơn vị**, vì đồng bảo hiểm nội bộ chia tiền cho các đơn vị 0002, 025, 033…
2. **Tiền**: BT PTI = `TIEN_U`. Phí GĐ PTI = `TIEN_G` (DGQ) hoặc `TIEN_GDU` (TCK). Loss 100% = BT PTI / `TL_PTI`. Vụ DGQ có tiền 0 vẫn để tình trạng Paid 0 đồng. Chữ font TCVN3 (ABC) được tự chuyển sang Unicode.
3. **Paid theo từng năm**: mỗi năm lấy file DGQ có kỳ mới nhất, rồi cộng các năm lại. Vụ còn trong file TCK mới nhất có tình trạng *Ước*, số tiền = phần đã trả + phần ước còn lại.
4. **Cần kiểm tra**: vụ Ước có trong file TCK cũ nhưng không còn trong file TCK mới nhất, và chưa thấy trong DGQ, sẽ được gắn cờ **⚠ Cần kiểm tra** (vẫn tính theo số ước cũ). Khi nhập file DGQ của kỳ đó, vụ tự chuyển sang Paid.
5. **Khớp với dòng đơn** theo **Số HĐ** (`SO_GCN` = cột *Số hợp đồng* của dòng đơn). Vụ không khớp vào **danh sách chờ gán** (nút **⚠ Chờ gán đơn**): chọn dòng đơn cho từng số HĐ rồi bấm *Gán*. Công cụ nhớ cách gán này cho các lần nhập sau. Nút *Bỏ qua* dùng cho số HĐ không cần theo dõi.
6. **Vụ đã nhập tay trùng số HSBT**: số tiền, tình trạng và ngày bị ghi đè theo hệ thống. Diễn giải đã nhập vẫn được giữ.

Có thể nạp DGQ/TCK bằng nút **⬆ Nhập Excel** ở thanh tiêu đề, vì công cụ tự nhận ra loại file.

## Lưu trữ & chia sẻ dữ liệu
- Dữ liệu chỉ lưu **trong trình duyệt của máy đang dùng** (localStorage). Công cụ không gửi dữ liệu lên GitHub hay Internet.
- **⬇ Xuất Excel**: tạo file `QuanLyChaoPhi_YYYYMMDD.xlsx` gồm các sheet `ChaoPhi`, `BoiThuong`, `TongHop_KH_UY` và `Meta`. Sheet `Meta` cùng cột JSON trong `BoiThuong` giữ dữ liệu hệ thống để khôi phục đầy đủ; không sửa tay 2 phần này. Dùng file này để sao lưu hoặc gửi cho đồng nghiệp.
- **⬆ Nhập Excel**: nhận 2 loại file:
  - file đã xuất từ công cụ (khi trùng ID, dòng trong file sẽ ghi đè dòng hiện có);
  - **file theo dõi cũ** có sheet `Detail` (ví dụ *Theo dõi Đơn BIM Group - Tổng hợp.xlsx*). Công cụ hỏi tên Nhóm KH (tự gợi ý từ tên file), rồi chuyển cột bồi thường trong Detail thành dòng bồi thường. Dòng có nhiều vụ gộp trong 1 ô được giữ nguyên diễn giải.
- Nếu xoá dữ liệu trình duyệt thì dữ liệu trong công cụ cũng mất, nên hãy **Xuất Excel định kỳ**.

## Đưa lên GitHub Pages
```bash
git init
git add index.html README.md .gitignore
git commit -m "Công cụ quản lý chào phí"
git branch -M main
git remote add origin https://github.com/<tai-khoan>/<ten-repo>.git
git push -u origin main
```
Trên GitHub vào **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)`**. Sau khoảng 1 phút, công cụ chạy tại `https://<tai-khoan>.github.io/<ten-repo>/`.

> ⚠️ **Không commit file dữ liệu** (`*.xlsx`, ticket PDF) lên GitHub, nhất là khi repo để public. File `.gitignore` đã chặn sẵn các loại file này.

Thư viện dùng qua CDN (máy cần có Internet khi mở công cụ): [SheetJS](https://sheetjs.com) để đọc/ghi Excel, [pdf.js](https://mozilla.github.io/pdf.js/) để đọc PDF.
