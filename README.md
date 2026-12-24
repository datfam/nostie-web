# nostie.xyz

Website tĩnh của Nostie (app sổ tay cho iPhone và iPad): trang giới thiệu, Help & Support, Privacy Policy, Terms of Use.
Không có bước build: HTML + một file CSS, không JavaScript, không tải gì từ bên ngoài (không font, CDN hay analytics).
Deploy thẳng thư mục gốc lên GitHub Pages, chạy ở gốc tên miền `https://nostie.xyz/`.

## Cấu trúc
- `index.html`: trang chủ. Hero (trang giấy kẻ dòng + trang nhật ký trên mặt bàn gỗ), 3 bước (tranh Thỏ từ onboarding),
  tính năng kèm ảnh app (kệ sổ, trang viết, iPad và Apple Pencil, mẫu trang, lịch, mặt bàn), 8 ô tiện ích nhỏ, Free vs Pro (không ghi giá), cam kết riêng tư.
- `support/index.html`: FAQ (thẻ `details`) + email. Đây là “Support URL” trên App Store.
- `privacy/index.html`, `terms/index.html`: Privacy Policy và Terms of Use.
- `vi/index.html`, `vi/support/`, `vi/privacy/`, `vi/terms/`: bản tiếng Việt của 4 trang trên (viết lại cho tự nhiên, không dịch từng chữ).
  Privacy và Terms tiếng Việt có ghi: nếu khác bản tiếng Anh thì bản tiếng Anh được dùng.
- `404.html`: GitHub Pages trả trang này cho mọi địa chỉ không có, ở mọi độ sâu (ví dụ `/foo/bar/`).
  Vì vậy riêng trang này dùng đường dẫn bắt đầu bằng `/` (`/privacy/`, `/assets/...`), không cần script hay `<base>`.
- `assets/css/site.css`: toàn bộ giao diện. Màu lấy từ `Shared/Design/` của app (kem `#F5EFE3`, giấy `#F3EAD7`, mực `#2B2420`,
  đỏ cà chua `#D65A3F`, xanh cobalt, bạc hà, mù tạt, gỗ bàn `#D6B58A`, kệ `#CFA97C`). Chữ dùng font hệ thống:
  serif cho tiêu đề, monospace cho nhãn nhỏ (giống chữ máy đánh chữ trong app).
- `assets/img/`:
  - icon `favicon-32.png`, `icon-64.png`, `icon-180.png`, `icon-512.png` (thu nhỏ từ `AppIcon.png` của app);
  - `og.png` (tiếng Anh) và `og-vi.png` (tiếng Việt): ảnh khi chia sẻ link, 1200×630;
  - `screens/` (JPEG):
    - tiếng Anh: `page-en-1` (trang nhật ký mẫu ở hero), `page-en-7` (nửa dưới một trang), `shelf-en` (phần trên của kệ),
      `templates-en` (mẫu Ideas), `calendar-en` (lưới lịch), `pencil-en` (iPad);
    - tiếng Việt: `reader-vi` (sổ đang mở trên nền vải chàm, ở hero), `page-vi-2` (nửa dưới một trang), `shelf-vi`,
      `templates-vi` (mẫu Đồ mang theo), `calendar-vi` (lưới lịch, bàn đêm), `pencil-vi` (iPad; hai ảnh `pencil-*` cắt từ ảnh 02 của bộ ảnh iPad trên App Store);
  - `art/`: `how-1-en` (dùng chung cho cả hai thứ tiếng vì giống hệt), `how-2/3-en|vi`, `pro-en|vi` (tranh Thỏ cắt từ màn onboarding),
    `desk-*` (9 mẫu mặt bàn).
- `CNAME` (`nostie.xyz`), `.nojekyll`, `robots.txt`, `sitemap.xml`.

Các trang thường dùng đường dẫn tương đối (`../privacy/`). Chỉ `canonical`, `og:url`, `og:image`, JSON-LD, `robots.txt` và
`sitemap.xml` ghi tuyệt đối `https://nostie.xyz/…`.

App mở các địa chỉ này (đã điền trong `Nostie/App/AppConfig.swift`), **giữ nguyên đường dẫn**:
- https://nostie.xyz/privacy/
- https://nostie.xyz/terms/
- https://nostie.xyz/support/

Bản tiếng Việt: https://nostie.xyz/vi/, /vi/support/, /vi/privacy/, /vi/terms/.

## Hai thứ tiếng
- Mỗi trang tiếng Anh có link “Tiếng Việt” ở thanh trên, mỗi trang tiếng Việt có link “English”, trỏ thẳng tới trang tương ứng.
  Không dùng JavaScript, không tự chuyển theo ngôn ngữ trình duyệt.
- `<head>` của cả 8 trang có `hreflang` en / vi / x-default (x-default là bản tiếng Anh); `sitemap.xml` ghi lại các cặp này.
- Sửa nội dung một trang thì sửa cả bản còn lại, và đổi ngày “Last updated” / “Cập nhật lần cuối” ở cả hai.
- App hiện luôn mở link tiếng Anh (`AppConfig`); muốn app tiếng Việt mở bản `/vi/` thì phải sửa app.

## Xem thử
```bash
python3 -m http.server 8080
```
Chạy trong thư mục gốc của repo, rồi mở http://localhost:8080 (bản tiếng Việt: http://localhost:8080/vi/). (Server của Python không trả `404.html` cho địa chỉ lạ;
muốn xem trang 404 thì mở thẳng http://localhost:8080/404.html.)

## Cần sửa gì
- **Link App Store:** nút `.btn-store` có ở hero và cuối trang của `index.html` (`https://apps.apple.com/app/id6847521157`) và
  `vi/index.html` (`https://apps.apple.com/vn/app/id6847521157`), kèm `downloadUrl` trong JSON-LD và thẻ `apple-itunes-app`
  (Safari trên iPhone tự hiện thanh mở App Store). Thẻ này chỉ có ở hai trang chủ, vì app mở thẳng Privacy, Terms, Support.
  Nút là của web, không phải badge của Apple. Muốn dùng badge thì lưu file vào `assets/img/`, không lấy thẳng từ máy chủ Apple:
  Privacy hứa web không dùng nội dung từ trang khác.
- **Chú thỏ không có tên:** web chỉ gọi là “a little bunny”, “the bunny”, “chú thỏ” (DAT). Còn sót tên “Thỏ” trong Terms (hai thứ tiếng).
- **Email liên hệ:** `datfam05@gmail.com`, có trong cả 9 trang HTML. Đổi email thì tìm và thay ở tất cả, và ở `AppConfig.supportEmail`.
- **Privacy / Terms:** sửa nội dung thì đổi luôn dòng “Last updated …” và `lastmod` trong `sitemap.xml`.
  Privacy phải khớp với app và với mục App Privacy trên App Store Connect: Firebase Analytics (đúng danh sách sự kiện trong
  `NostieAnalytics.swift`), RevenueCat (ID ẩn danh + app-instance ID của Firebase), iCloud CloudKit (kho riêng), ảnh qua picker,
  camera để quét, Face ID, thông báo local. Thêm SDK, sự kiện analytics hay quyền mới thì phải sửa Privacy trước khi nộp bản đó.
  Privacy hứa giữ dữ liệu analytics tối đa **14 tháng**: nhớ đặt Firebase → Admin → Data Settings → Data retention = 14 months.
- **Free vs Pro:** cố ý không ghi giá (giá khác nhau theo quốc gia). Đổi quyền lợi Pro trong app thì sửa danh sách ở `#pro` của cả hai trang chủ
  (khớp với bảng “Miễn phí / Pro” ở phần 15 của `NOSTIE_SPEC.md`; viết lại theo bản 1.4.0 ngày 2026-12-24).
  Hiện không có dùng thử; Terms viết “nếu có dùng thử” nên bật dùng thử sau này không cần sửa.

## Làm lại ảnh
- Nguồn là các ảnh render trong thư mục `build/` của repo app (snapshot test). Ảnh trang nhật ký là trang giấy không có khung app.
- Thu về rộng 720–750px, JPEG progressive chất lượng ~0,72–0,82, mỗi file ≤ ~180 KB. Máy không có `cwebp` nên hiện chỉ dùng JPEG.
- Tranh Thỏ: cắt phần tranh (y 470–1150, rộng 880) của ảnh `onboarding-N-440-en.png`; nền tranh đúng màu kem `#F5EFE3` của web.
  Chỉ dùng tranh Thỏ render từ app; không vẽ Thỏ khác.
- Tránh ảnh lộ năm hay tháng (dấu ngày trên trang, tiêu đề lịch, “Week 50 · Dec 7–13”), để web không trông cũ đi:
  trang có dấu ngày thì cắt lấy nửa dưới, lịch thì chỉ lấy lưới ngày, mẫu trang thì chọn mẫu không có ngày (Ideas, Đồ mang theo),
  kệ tiếng Việt cắt bỏ gáy “Vol. 1 2026”. Còn sót: trang hero tiếng Anh (`page-en-1`, “DEC 9, 2026”, chưa có trang mẫu nào
  không có dấu ngày) và dấu “16.12.26” rất nhỏ trên tranh onboarding.
- Không dùng ảnh có thẻ “câu hỏi hôm nay” trên kệ (tính năng đang bỏ), ảnh có giá tiền, hay ảnh có ảnh chụp của người khác cần ghi nguồn.
- `og.png`, `og-vi.png`: dựng bằng một trang HTML 1200×630 (icon + chữ “Nostie” + câu giới thiệu + `page-en-7` hoặc `page-vi-2`
  trên mặt bàn gỗ), chụp bằng Chrome headless.

## Nối tên miền nostie.xyz

File `CNAME` đã có `nostie.xyz`. Ở nơi mua tên miền (phần DNS), xoá bản ghi parking rồi thêm:

| Type | Host | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| AAAA | @ | 2606:50c0:8000::153 |
| AAAA | @ | 2606:50c0:8001::153 |
| AAAA | @ | 2606:50c0:8002::153 |
| AAAA | @ | 2606:50c0:8003::153 |
| CNAME | www | datfam.github.io. |

Rồi trên GitHub:
1. Repo → Settings → Pages: nguồn là nhánh `main`, thư mục gốc (`/`); ô **Custom domain** ghi `nostie.xyz`, bấm Save.
2. Khi DNS chạy (vài phút đến vài giờ) và GitHub cấp xong chứng chỉ: tick **Enforce HTTPS**.
3. (Nên làm) Xác minh tên miền: avatar → Settings → Pages → **Add a domain**, thêm bản ghi TXT GitHub đưa ra vào DNS,
   để không ai khác dùng được `nostie.xyz` cho repo của họ.

Kiểm tra: `dig nostie.xyz +short` ra 4 địa chỉ 185.199.x.153; https://nostie.xyz/privacy/ mở được.
