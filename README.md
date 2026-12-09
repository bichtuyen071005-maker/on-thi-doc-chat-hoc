# Ôn thi cuối kỳ - Độc chất học (ĐHBK TP.HCM)

Trang web ôn tập tĩnh, chạy hoàn toàn trên trình duyệt, không cần server.

## Nội dung

| Chương | Trắc nghiệm | Tự luận |
|---|---|---|
| Đại cương Độc chất học (+ đề kiểm tra của thầy) | 43 | 5 |
| Kim loại nặng | 78 | 9 |
| Dung môi hữu cơ dễ bay hơi | 59 | 8 |
| Độc chất trong nhựa | 52 | 6 |
| Độc chất học thực phẩm | 67 | 6 |
| Độc chất học mỹ phẩm | 60 | 6 |
| Bụi mịn | 62 | 6 |
| Không gian kín | 51 | 5 |
| **Tổng** | **472** | **51** |

## Các phân hệ

- **Tổng quan** — tiến độ theo chương, tỷ lệ đúng, lịch sử thi thử
- **Lý thuyết** — hệ thống hóa theo slide bài giảng, có khung vàng ★ Hay ra thi
- **Luyện tập** — trắc nghiệm theo chương, mỗi câu có giải thích
- **Thi thử** — đề ngẫu nhiên 30/40/60/80 câu, bấm giờ, chấm điểm, xem lại chi tiết
- **Tự luận** — câu hỏi kèm dàn ý chấm theo ý, có ô ghi nháp
- **Câu sai** — tự gom câu làm sai để ôn lại
- **Tra cứu** — tìm toàn văn trong lý thuyết, trắc nghiệm và tự luận

Tiến độ được lưu bằng `localStorage` của trình duyệt.

## Đưa lên GitHub Pages

1. Tạo repository mới trên GitHub (ví dụ `on-thi-doc-chat-hoc`), để **Public**.
2. Tải toàn bộ các file và thư mục trong gói này lên nhánh `main`
   (nút **Add file → Upload files**, kéo thả cả thư mục `css` và `js`).
3. Vào **Settings → Pages**:
   - *Source*: `Deploy from a branch`
   - *Branch*: `main` — thư mục `/ (root)` → **Save**
4. Đợi 1–2 phút, trang sẽ chạy tại
   `https://<tên-tài-khoản>.github.io/<tên-repo>/`

Hoặc dùng dòng lệnh:

```bash
git init
git add .
git commit -m "Ôn thi Độc chất học"
git branch -M main
git remote add origin https://github.com/<tên-tài-khoản>/<tên-repo>.git
git push -u origin main
```

## Cấu trúc thư mục

```
index.html          trang chính
css/style.css       giao diện
js/app.js           toàn bộ logic
js/ch0.js … ch7.js  nội dung từng chương (lý thuyết + trắc nghiệm + tự luận)
```

## Thêm hoặc sửa câu hỏi

Mở file chương tương ứng trong `js/`. Mỗi câu trắc nghiệm có dạng:

```js
{q:"Nội dung câu hỏi",
 o:["Đáp án A","Đáp án B","Đáp án C","Đáp án D"],
 a:0,                       // chỉ số đáp án đúng (0 = A)
 e:"Giải thích hiển thị sau khi kiểm tra"}
```

Câu có nhiều đáp án đúng:

```js
{q:"...", o:[...], a:[0,3], multi:true, e:"..."}
```
