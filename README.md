# Quản lý Chào phí · Cấp đơn · Bồi thường

Công cụ web (1 file `index.html`) để theo dõi **bản chào phí → Win/Fail → cấp đơn → bồi thường → Loss Ratio**, theo **Nhóm khách hàng (Tập đoàn) → Nhóm dự án → Đối tượng** và theo **Năm UY**.

Mở trực tiếp trên trình duyệt; không cần cài đặt và không cần máy chủ.

## 3 màn hình

| Màn hình | Nội dung |
|---|---|
| **1. Chào phí & Cấp đơn** | Danh sách bản chào: STBH, TLP, Phí 100%, % tham gia, Phí PTI, L/F, MKT, Payout. Có thể đổi **trạng thái** ngay trên bảng (Đang chào → PTI đã duyệt → Đã cấp đơn / Fail / Không chào nữa), ghi **lý do Win/Fail** và **số HĐ**. Nút **＋ Thêm từ Ticket** đọc ticket để tự điền. |
| **2. Bồi thường** | Mỗi vụ tổn thất là 1 dòng gắn với 1 đơn đã cấp: ngày XR/TB, nguyên nhân, diễn giải, Ước/Paid/Từ chối, Loss 100%, số HSBT. **Loss PTI = Loss 100% × % tham gia** (tự tính, có thể nhập tay để ghi đè). |
| **3. Tổng quan** | Thẻ KPI (gồm số dự án **sắp hết hạn ≤ 60 ngày**), biểu đồ Phí PTI so với BT PTI theo UY, bảng xu hướng UY (win rate, phí, BT paid/ước, **LR**, tăng trưởng). Bảng theo Nhóm KH / Nhóm dự án / LHBH / Leader-Follow: **bấm ▸ để xổ danh sách dự án** trong nhóm, bấm tên dự án để nhảy tới chi tiết. Bảng **Chi tiết theo dự án**: hiệu lực, tình trạng hiệu lực (còn bao nhiêu ngày / hết hạn), STBH, % tham gia, phí, BT, LR; lọc theo tình trạng hiệu lực, tìm kiếm, sắp xếp; bấm ▸ để xem từng dòng đơn (LHBH × UY: số HĐ, thời hạn BH, STBH PTI, TLP, payout, MKT…) và từng vụ bồi thường. Ngoài ra có bảng lý do Win/Fail. |

Bộ lọc **Nhóm KH**, **Năm UY** và **Đơn vị (VNĐ/Triệu/Tỷ)** trên thanh tiêu đề áp dụng cho cả 3 màn hình.

### Công thức
- Phí PTI = Phí 100% chưa VAT × Tỷ lệ tham gia
- **LR PTI = (BT PTI Paid + BT PTI Ước) / Phí PTI**, chỉ tính trên các đơn **Đã cấp đơn** (vụ "Từ chối" tính bằng 0)
- LR 100% đơn = Tổng Loss 100% / Phí 100%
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

## Lưu trữ & chia sẻ dữ liệu
- Dữ liệu chỉ lưu **trong trình duyệt của máy đang dùng** (localStorage). Công cụ không gửi dữ liệu lên GitHub hay Internet.
- **⬇ Xuất Excel**: tạo file `QuanLyChaoPhi_YYYYMMDD.xlsx` gồm 3 sheet `ChaoPhi`, `BoiThuong`, `TongHop_KH_UY`. Dùng file này để sao lưu hoặc gửi cho đồng nghiệp.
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
