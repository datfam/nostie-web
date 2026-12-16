# nostie.xyz

Website tĩnh của Nostie (app sổ tay cho iPhone): trang giới thiệu, Help & Support, Privacy Policy, Terms of Use.
Không có bước build: HTML + một file CSS, không JavaScript, không tải gì từ bên ngoài (không font, CDN hay analytics).
Deploy thẳng thư mục gốc lên GitHub Pages, chạy ở gốc tên miền `https://nostie.xyz/`.

## Cấu trúc
- `index.html`: trang chủ. Hero (trang giấy kẻ dòng + trang nhật ký trên mặt bàn gỗ), 3 bước (tranh Thỏ từ onboarding),
  tính năng kèm ảnh app (kệ sổ, trang viết, mẫu trang, lịch, mặt bàn), 8 ô tiện ích nhỏ, Free vs Pro (không ghi giá), cam kết riêng tư.
- `support/index.html`: FAQ (thẻ `details`) + email. Đây là “Support URL” trên App Store.
- `privacy/index.html`, `terms/index.html`: Privacy Policy và Terms of Use.
- `404.html`: GitHub Pages trả trang này cho mọi địa chỉ không có, ở mọi độ sâu (ví dụ `/foo/bar/`).
  Vì vậy riêng trang này dùng đường dẫn bắt đầu bằng `/` (`/privacy/`, `/assets/...`), không cần script hay `<base>`.
- `assets/css/site.css`: toàn bộ giao diện. Màu lấy từ `Shared/Design/` của app (kem `#F5EFE3`, giấy `#F3EAD7`, mực `#2B2420`,
  đỏ cà chua `#D65A3F`, xanh cobalt, bạc hà, mù tạt, gỗ bàn `#D6B58A`, kệ `#CFA97C`). Chữ dùng font hệ thống:
  serif cho tiêu đề, monospace cho nhãn nhỏ (giống chữ máy đánh chữ trong app).
- `assets/img/`:
  - icon `favicon-32.png`, `icon-64.png`, `icon-180.png`, `icon-512.png` (thu nhỏ từ `AppIcon.png` của app);
  - `og.png`: ảnh khi chia sẻ link, 1200×630;
  - `screens/`: ảnh app (JPEG): `page-en-1`, `page-en-7` (trang nhật ký mẫu tiếng Anh), `shelf-en` (phần trên của kệ),
    `templates-en` (mẫu Weekly), `calendar-en`;
  - `art/`: `how-1/2/3-en`, `pro-en` (tranh Thỏ cắt từ màn onboarding), `desk-*` (9 mẫu mặt bàn).
- `CNAME` (`nostie.xyz`), `.nojekyll`, `robots.txt`, `sitemap.xml`.

Các trang thường dùng đường dẫn tương đối (`../privacy/`). Chỉ `canonical`, `og:url`, `og:image`, JSON-LD, `robots.txt` và
`sitemap.xml` ghi tuyệt đối `https://nostie.xyz/…`.

App mở các địa chỉ này (đã điền trong `Nostie/App/AppConfig.swift`), **giữ nguyên đường dẫn**:
- https://nostie.xyz/privacy/
- https://nostie.xyz/terms/
- https://nostie.xyz/support/

## Xem thử
```bash
python3 -m http.server 8080
```
Chạy trong thư mục gốc của repo, rồi mở http://localhost:8080. (Server của Python không trả `404.html` cho địa chỉ lạ;
muốn xem trang 404 thì mở thẳng http://localhost:8080/404.html.)

## Cần sửa gì
- **Khi app lên App Store:** trong `index.html` thay hai viên “Coming soon on the App Store” (hero và cuối trang) bằng
  badge chính thức của Apple + link app (đã để sẵn comment chỗ cần thay). Lưu file badge vào `assets/img/` (web không tải gì từ ngoài),
  và thêm `<meta name="apple-itunes-app" content="app-id=…">` vào `<head>`.
- **Email liên hệ:** `datfam05@gmail.com`, có trong cả 5 trang HTML. Đổi email thì tìm và thay ở tất cả, và ở `AppConfig.supportEmail`.
- **Privacy / Terms:** sửa nội dung thì đổi luôn dòng “Last updated …” và `lastmod` trong `sitemap.xml`.
  Privacy phải khớp với app và với mục App Privacy trên App Store Connect: Firebase Analytics (đúng danh sách sự kiện trong
  `NostieAnalytics.swift`), RevenueCat (ID ẩn danh + app-instance ID của Firebase), iCloud CloudKit (kho riêng), ảnh qua picker,
  camera để quét, Face ID, thông báo local. Thêm SDK, sự kiện analytics hay quyền mới thì phải sửa Privacy trước khi nộp bản đó.
  Privacy hứa giữ dữ liệu analytics tối đa **14 tháng**: nhớ đặt Firebase → Admin → Data Settings → Data retention = 14 months.
- **Free vs Pro:** cố ý không ghi giá (giá khác nhau theo quốc gia). Đổi quyền lợi Pro trong app thì sửa danh sách ở `#pro`.
  Hiện không có dùng thử; Terms viết “nếu có dùng thử” nên bật dùng thử sau này không cần sửa.

## Làm lại ảnh
- Nguồn là các ảnh render trong thư mục `build/` của repo app (snapshot test). Ảnh trang nhật ký là trang giấy không có khung app.
- Thu về rộng 720–750px, JPEG progressive chất lượng ~0,72–0,82, mỗi file ≤ ~180 KB. Máy không có `cwebp` nên hiện chỉ dùng JPEG.
- Tranh Thỏ: cắt phần tranh (y 470–1150, rộng 880) của ảnh `onboarding-N-440-en.png`; nền tranh đúng màu kem `#F5EFE3` của web.
  Chỉ dùng tranh Thỏ render từ app; không vẽ Thỏ khác.
- Không dùng ảnh có thẻ “câu hỏi hôm nay” trên kệ (tính năng đang bỏ), ảnh có giá tiền, hay ảnh có ảnh chụp của người khác cần ghi nguồn.
- `og.png`: dựng bằng một trang HTML 1200×630 (icon + chữ “Nostie” + ảnh `page-en-1` trên mặt bàn gỗ), chụp bằng Chrome headless.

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
