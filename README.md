# Ada's Feed — Phòng tin cá nhân tự động

**Ada's Feed** là một hệ thống thu thập, biên tập và xuất bản tin tức tự động, do trợ lý AI **Ada** vận hành cho Mister T. Cứ mỗi 3 giờ, hệ thống quét tin từ nhiều nguồn trên internet và Facebook, chọn lọc, tóm tắt, chống trùng lặp rồi xuất bản lên website tĩnh này — không cần máy chủ, không cần cơ sở dữ liệu.

> Trang giới thiệu dự án: **[homata123.github.io/Ada-Feed-Template](https://homata123.github.io/Ada-Feed-Template/)** · Bảng tin trực tiếp (cần đăng nhập): **[adas-feed.pages.dev](https://adas-feed.pages.dev/)**

![Ada's Feed](assets/og-adas-feed.jpg)

---

## Nội dung trên bảng tin

Mỗi mục tin đều kèm **đường link tới nguồn gốc** để người đọc kiểm chứng — tin không có nguồn thật sẽ bị loại, không được đăng.

| Chuyên mục | Nội dung |
|---|---|
| **AI & Công nghệ** | Tin nóng về AI, mô hình và sản phẩm công nghệ mới |
| **Bảo mật** | Lỗ hổng nghiêm trọng, CVE đang bị khai thác, sự cố rò rỉ dữ liệu |
| **Khoa học** | Vật lý lý thuyết, vũ trụ học, cơ học lượng tử, toán nền tảng, thiên văn |
| **Game** | Game AAA, cốt truyện, lore và thế giới game |
| **Video** | Video mới từ các kênh được theo dõi: XCreepy, haitenpasta, Da Football, Thư Viện Thiên Văn |
| **Facebook** | Điểm tin từ các cộng đồng công nghệ và sáng tạo: J2Team Community, Kosocho, VGU Tech Alumni, AI Artworks VN |
| **Bảng tin cư dân** | Rao bán đồ ăn, thông báo tòa nhà và đời sống cư dân trong khu dân cư — xem thêm mục riêng tư bên dưới |
| **YouTube Favorite & Live** | Livestream, video mới và video nổi bật của EA Sports FC Online Vietnam và Sử Lược – Tóm Tắt Lịch Sử |

## Tính năng chính

- **Cập nhật tự động mỗi 3 giờ** — hai luồng tin song song (internet và Facebook), xuất bản lên Cloudflare Pages sau lớp bảo vệ truy cập.
- **Nút "Cập nhật tin mới" theo yêu cầu** — người đọc có thể yêu cầu quét lại một chuyên mục ngay lập tức; yêu cầu được chuyển qua Cloudflare KV tới tác nhân thu thập và kết quả xuất hiện trên web sau ít phút.
- **Cập nhật gần thời gian thực** — một kênh WebSocket hai chiều (Cloudflare Worker + Durable Object) truyền tiến trình quét và kết quả tìm kiếm về trình duyệt ngay khi có, thay cho cơ chế chờ đợi kiểu cũ.
- **Tab YouTube đầy đủ** — dán bất kỳ liên kết YouTube nào (watch, youtu.be, Shorts, Live, playlist, hoặc mã video) để phát ngay trong trang, hỗ trợ Picture-in-Picture và toàn màn hình; tìm kiếm toàn bộ YouTube ngay trong tab thông qua YouTube Data API v3 (khóa API chỉ nằm phía máy chủ); ghi nhớ 12 video đã phát gần đây.
- **Tìm kiếm trong chợ cư dân** — ô tìm kiếm riêng trong tab Bảng tin cư dân, quét trực tiếp group chợ của khu và trả kết quả mới nhất.
- **Lọc, tìm kiếm và phân trang** — lọc theo chuyên mục, tìm theo từ khóa không phân biệt dấu tiếng Việt, đọc toàn văn trong cửa sổ chi tiết mà không rời trang.
- **Bộ đếm lượt ghé thăm** — thống kê lượt xem, thiết bị và khách truy cập của trang giới thiệu (chỉ hiển thị trên bản Cloudflare).
- **Giao diện thuần tĩnh** — một file HTML duy nhất, không thư viện ngoài, không framework, hỗ trợ chế độ sáng/tối.

## Quyền riêng tư

Bảng tin cư dân là chuyên mục nhạy cảm nên có quy tắc cứng, áp dụng cho cả tin đăng định kỳ lẫn kết quả tìm kiếm:

- **Không bao giờ** xuất hiện số điện thoại, tên cá nhân người bán, số căn hộ hay liên kết Zalo/liên hệ trong bản tin — nội dung được diễn đạt khái quát (ví dụ: "một sạp trong chợ khu"), chỉ giữ mặt hàng, giá và nội dung thông báo.
- Thông tin liên hệ, khi cần, chỉ có tại bài gốc qua đường link nguồn.
- Repo này **không chứa bất kỳ khóa bí mật hay thông tin đăng nhập nào** — mọi khóa API đều nằm trong biến môi trường được mã hóa phía Cloudflare.

## Cách hệ thống vận hành

```
Nguồn tin (web, YouTube RSS, group Facebook)
        │
        ▼
Ada — tác nhân thu thập & biên tập (mỗi 3 giờ, hoặc theo yêu cầu)
  · lấy tin kèm URL nguồn thật      · chống trùng bằng nhật ký ngày
  · tóm tắt + phân loại             · lọc thông tin cá nhân (tin cư dân)
        │
        ▼
feed.json / youtube.json / search-results.json  ──►  git commit & push
        │
        └──────────────► Cloudflare Pages → adas-feed.pages.dev (có lớp bảo vệ truy cập)
```

- Bảng tin được bảo vệ bằng **Cloudflare Access** (đăng nhập một lần bằng mã PIN qua email, phiên đăng nhập dài hạn); repo chứa mã nguồn và dữ liệu tin là repo riêng tư. Repo này chỉ chứa trang giới thiệu công khai.
- Yêu cầu cập nhật/tìm kiếm theo nhu cầu đi qua **Cloudflare Pages Functions** → hàng đợi **KV** → tác nhân xử lý → xuất bản lại lên web; kênh WebSocket của Worker `adas-relay` đảm nhiệm phần truyền trực tiếp khi đang hoạt động.

## Cấu trúc repo

| File / thư mục | Vai trò |
|---|---|
| `index.html` | Toàn bộ giao diện bảng tin (HTML/CSS/JS thuần, ~1.400 dòng) |
| `index.html` (repo này) | Trang giới thiệu dự án (tiếng Anh, có thẻ Open Graph cho chia sẻ LinkedIn/mạng xã hội) |
| `feed.json` | Dữ liệu tin chính — tối đa 300 mục mới nhất |
| `youtube.json` | Dữ liệu mục YouTube Favorite & Live: kênh, livestream, video mới, video nổi bật |
| `search-results.json` | Kết quả tìm kiếm chợ cư dân gần nhất |
| `functions/api/` | Cloudflare Pages Functions: `refresh.js` (yêu cầu cập nhật), `search.js` (tìm kiếm cư dân), `rt-token.js` (cấp token cho kênh thời gian thực), `yt-search.js` (tìm kiếm YouTube phía máy chủ) |
| `assets/` | Ảnh xem trước khi chia sẻ liên kết (Open Graph) |

### Định dạng dữ liệu `feed.json`

```json
{
  "ts": "2026-12-10T16:00:00+07:00",
  "flow": "internet | facebook",
  "category": "AI & Công nghệ | Bảo mật | Khoa học | Game | Video | Facebook | Bảng tin cư dân",
  "title": "Tiêu đề mục tin",
  "summary": "Tóm tắt 1–2 câu",
  "content": "Nội dung đầy đủ hiển thị trong cửa sổ đọc",
  "url": "https://… (link nguồn gốc)",
  "image": "https://… hoặc null",
  "source": "Tên nguồn"
}
```

## Công nghệ

- **Frontend:** HTML/CSS/JavaScript thuần — không build step, không dependency
- **Hosting:** Cloudflare Pages cho bảng tin (triển khai tự động từ repo riêng tư); GitHub Pages cho trang giới thiệu này
- **Serverless:** Cloudflare Pages Functions, Workers, Durable Objects, KV
- **Dữ liệu:** JSON tĩnh trong repo — git chính là "cơ sở dữ liệu" và lịch sử thay đổi
- **Thu thập:** YouTube Data API v3, RSS, trình duyệt tự động và API của các nền tảng

---

*Ada's Feed là dự án cá nhân, vận hành tự động bởi Ada — trợ lý AI của Mister T. Mọi mục tin đều dẫn về nguồn gốc; nội dung tóm tắt từ Facebook là quan điểm của tác giả bài gốc, không phải thông tin đã kiểm chứng độc lập.*
