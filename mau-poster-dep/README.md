# Bản sao trang Mẫu poster đẹp insieutoc.vn

Sao tĩnh trang https://insieutoc.vn/mau-poster-dep/ chụp ngày 15/12/2026, giữ nguyên HTML, CSS, JS, ảnh, font của site thật.
Link trong trang (menu, nút, bài viết) vẫn trỏ về site thật.

Chỉ sửa 4 chỗ không nhìn thấy, để bản sao không ảnh hưởng site thật:

1. `meta robots` đổi thành `noindex, nofollow` để Google không index bản trùng lặp.
2. Mã GTM `GTM-WJS4HTR` và GA4 `G-ZMJF8N7744` đổi thành mã giả, để lượt xem bản sao không đổ vào số liệu của khách (cả Yandex vì nó nạp qua GTM).
3. Form CF7 "Đặt in ngay" trỏ sang địa chỉ chết, để gửi thử không thành lead thật.
4. Form nổi My Sticky Elements trỏ sang địa chỉ chết, cùng lý do.

Thêm 1 chỉnh kỹ thuật: `page.js` của theme gắn cứng ảnh icon "Zalo 2" bằng đường dẫn gốc `/wp-content/...`, đổi thành `wp-content/...` để ảnh hiện được khi trang nằm dưới thư mục repo của GitHub Pages.

Lỗi sẵn có trên site thật cũng giữ nguyên: `foogallery.min.css` 404, lỗi JS `ScrollMagic is not defined`, 6 dòng link mở đầu bằng `????`.

Kiểm 15/12/2026 trên Chrome, so với trang thật: chiều cao desktop 1366px = 33.452px, mobile 390px = 23.538px, từng khối bằng trang thật. Huy hiệu DMCA ở footer (ảnh của images.dmca.com) lúc cao 26px, lúc cao 150px tùy lần tải, nên tổng chiều cao có thể lệch 49px. Số ảnh và độ dài chữ khớp (45 ảnh / 6.393 ký tự desktop), 0 ảnh hỏng. Khác biệt duy nhất: WooCommerce gọi `?wc-ajax=get_refreshed_fragments` để làm mới giỏ hàng, máy chủ tĩnh không trả lời được nên giỏ hàng giữ nguyên chữ "Chưa có sản phẩm trong giỏ hàng" có sẵn trong HTML.

## Dựng lại

Ngoài repo, trong thư mục cha:

```
python3 -I mirror.py _raw.html repo/mau-poster-dep
python3 -I patch.py repo/mau-poster-dep
python3 -I form_fix.py repo/mau-poster-dep/index.html ../insieutoc-trang-chu-live/site/index.html
python3 -I head_fix.py repo/mau-poster-dep/index.html
python3 -I form_compact_fix.py repo/mau-poster-dep/index.html
python3 -I related_fix.py repo/mau-poster-dep/index.html
python3 -I share_fix.py repo/mau-poster-dep/index.html
```

## Sửa trang

Toàn bộ nội dung nằm trong `index.html`. Ảnh ở `wp-content/uploads/`.

## Đã chỉnh

- 15/12/2026: **form sidebar trái** "Đặt in ngay" (4 ô) → form liên hệ của bản sao trang chủ (Bạn cần · Họ tên · SĐT · Email · Sản phẩm · Số lượng · Thời gian cần hàng · Ghi chú · Tải file · nút đỏ "Gửi yêu cầu báo giá ngay"), chép nguyên khối CF7 + CSS + JS từ trang chủ, khung xanh `#00A1E4`, 1 cột vì sidebar rộng 275px. Bỏ tiêu đề "Đặt in ngay". **Sidebar dính khi cuộn** (≥850px) bằng `position:sticky`: theme vốn ghim bằng ScrollMagic nhưng thư viện không được tải nên trên site thật sidebar không dính. Form cao hơn màn hình (vd 1366×768) thì dính theo mép dưới, nút Gửi luôn thấy. **Thôi dính khi tới khối đánh giá ★ 5/5** (`.blog-post-rating`): JS giới hạn chiều cao cột sidebar tới mép trên khối đó. Mobile giữ như theme (form nằm cuối trang). Script `form_fix.py` (ngoài repo, sau `patch.py`).
- 15/12/2026: **dưới H1** 2 dòng ngày ("Ngày cập nhật : … bởi …" + "ĐĂNG VÀO 02/03/2021 BỞI …") → **1 hàng cùng nút Google** (≥1200px; hẹp hơn thì nút xuống dòng): icon người "bởi **Phạm Đăng Hưng**" (link trang tác giả) · icon lịch "Cập nhật 12/12/2026". Thêm nút **"Thêm In Siêu Tốc làm nguồn ưu tiên trên Google"** (logo Google, mũi tên) → `https://www.google.com/preferences/source?q=insieutoc.vn`, mở tab mới. Bẫy: Flatsome ẩn `time.updated` không kèm `.published` → thẻ `<time>` không được mang class `updated`. Script `head_fix.py` (ngoài repo, sau `form_fix.py`).
- 15/12/2026: **form sidebar gọn lại** (user chọn hướng "Gọn + mở rộng"): thêm "Nhận báo giá in poster" + 1 câu dẫn; chỉ hiện Bạn cần · Họ và tên · Số điện thoại · nút Gửi; 6 ô không bắt buộc (Email, Sản phẩm, Số lượng, Thời gian, Ghi chú, File) ẩn sau nút "+ Thêm chi tiết (không bắt buộc)" — tên trường CF7 giữ nguyên, chỉ thêm class + CSS. Chọn loại khác "Báo giá in ấn" thì ô "Nội dung cần hỗ trợ" luôn hiện. Chữ gợi ý = ví dụ (Nguyễn Văn A, 0903 xxx xxx, VD: poster A2…). Dưới nút: "hoặc Chat Zalo 0903 79 68 29 →". Khung xanh 12 → 5px. Cao 855 → 482px (mở hết 995px), vừa trọn màn laptop 768px khi dính. Bẫy: chữ nút để `nowrap` làm lưới form nở quá thẻ → ô chạm mép phải; lưới phải `minmax(0,1fr)`. Script `form_compact_fix.py` (ngoài repo, sau `head_fix.py`).
- 15/12/2026 (cùng ngày, theo feedback): **bỏ hẳn nút "Thêm chi tiết" và 5 ô Email, Sản phẩm, Số lượng, Thời gian, File** — form còn Bạn cần · Họ và tên · Số điện thoại / Zalo · nút Gửi (cao 451px). Ô Ghi chú ẩn khi "Báo giá in ấn", chọn loại khác thì hiện với nhãn "Nội dung". Tiêu đề đổi "Nhận báo giá in". Dòng "hoặc Chat Zalo" → **nút xanh Zalo** `#0068FF` có logo (kiểu nút Zalo xanh đặc của trang chủ); thẻ form hẹp hơn 210px (≈1024–1199px) thì nút chỉ ghi "Chat Zalo" cho vừa 1 dòng.
- 15/12/2026 (tiếp): **thêm lại Email + Nội dung**, luôn hiện (user: "thêm email", "bị thiếu nội dung"). Form: Bạn cần · Họ và tên · Số điện thoại / Zalo · Email · Nội dung · nút Gửi · nút Zalo (cao 624px, vẫn trọn màn 768px). Ô ghi chú mang nhãn "Nội dung" ở mọi loại yêu cầu; chữ gợi ý "Kích thước, số lượng, chất liệu…" (Báo giá) / "Mô tả ngắn yêu cầu của bạn" (loại khác). Email không bắt buộc như form trang chủ (form cũ "Đặt in ngay" bắt buộc).
- 15/12/2026: khối **Bài viết liên quan trải rộng cả trang** — cắt khỏi cột bài, đặt hàng riêng `row > large-12 col` dưới bài + form, thẳng mép trái form; tiêu đề căn trái; 3 thẻ chia đều (1366px: 275 → 377px/thẻ). Mobile: thứ tự giờ là bài → form → liên quan (slider 1 thẻ/lần như theme). Script `related_fix.py` (ngoài repo, sau `form_compact_fix.py`).
- 15/12/2026: **nút → `<button onclick>`** (user yêu cầu): nút "nguồn ưu tiên trên Google" (`head_fix.py`), nút "Chat Zalo" form (`form_compact_fix.py`), 5 nút chia sẻ Facebook/Email/LinkedIn/Tumblr/Telegram (`share_fix.py`, Email dùng `location.href='mailto:…'`, thêm aria-label). Reset kiểu `<button>` của Flatsome → kích thước/vị trí/màu đo lại khớp bản `<a>` cũ.
