# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 06
- **Họ tên:Vũ Minh Quân**
- **Lớp:CNTT2**
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):Chat-gpt**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:1.https://chatgpt.com/share/6b35c2fe-27f8-83ec-840d-e83a30f6cba5**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file doithong/css/style.css.

- [ ] Ảnh co giãn
- [ ] Khối thẻ 1 / 1 / 1 thẻ mỗi hàng
- [ ] Thẻ dọc dưới 768px, nằm ngang từ 768px
- [ ] Chân trang xếp dọc dưới 1024px, cùng hàng từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | height: 300px|Ở mọi kích thước màn hình, ảnh có thể bị kéo giãn hoặc méo vì chiều cao cố định, không giữ đúng tỉ lệ. | Đổi thành height: auto;|
| 2 | .card { flex-direction: row; }| Dưới 768px, ảnh và nội dung nằm ngang thay vì xếp dọc như yêu cầu mobile-first.| Đổi thành flex-direction: column;|
| 3 | @media (min-width: 768) và .card { flex-direction: column; }| Truy vấn thiếu đơn vị px nên không hợp lệ, không áp dụng được. Ngoài ra, hướng xếp trong truy vấn cũng bị ngược yêu cầu.| Đổi thành @media (min-width: 768px) và flex-direction: row;|

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px |1 | | không|
| 768px |1| |không |
| 1280px |1 | không|

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
