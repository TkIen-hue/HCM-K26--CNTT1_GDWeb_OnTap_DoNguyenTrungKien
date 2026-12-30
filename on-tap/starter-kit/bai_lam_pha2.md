# BÀI LÀM PHA 2 – HACKATHON 01 (ĐỀ ÔN TẬP)

- **Mã đề:** Ôn tập
- **Họ tên:** Đỗ Nguyễn Trung Kiên
- **Lớp:** KS26-HCM-CNTT1
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://share.gemini.google/dvKhB7gg5qd6

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file cinesao/css/style.css.

- [x] Ảnh co giãn
- [x] Thẻ phim 1 / 2 / 3 mỗi hàng
- [x] Header, hero, chân trang xếp dọc dưới 768px
- [x] Sidebar dưới nội dung dưới 1024px, bên phải từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | Thiếu display: flex; trong các khối .header-inner (dòng 7), .main-nav ul (dòng 12), .hero-inner (dòng 17), .footer-inner (dòng 21) và .layout (dòng 25). | các thuộc tính flex-*, justify-content, align-items không hoạt động, bố cục không xếp ngang ở >= 768px và >= 1024px. | Thêm display: flex; cho các khối trên |
| 2 | Khối .layout (dòng 25–27) thiếu align-items: stretch;. | Dưới 1024px (390px, 768px); nếu bị ăn align-items: flex-start, .sidebar xếp dưới không giãn hết chiều ngang. | Thêm align-items: stretch; vào .layout ở mức gốc. |
| 3 | Không có bộ chọn .sidebar nào trong file. | < 1024px thiếu width: 100%; >= 1024px (1024px, 1280px) không giữ cột cố định 300px | .sidebar { width: 100%; } ở gốc và .sidebar { flex: 0 0 300px; width: 300px; } trong @media (min-width: 1024px). |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ phim trên hàng đầu | Chiều rộng thẻ phim đầu tiên (px) | Sidebar nằm bên phải hay bên dưới | Trang có cuộn ngang không |
|---|---|---|---|---|
| 390px | 1 | 350px | Bên dưới | Không |
| 768px | 2 | 330px | Bên dưới | Không |
| 1280px | 3 | 244.4px | Bên trái | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
- Khớp với với yêu cầu 4.7.
