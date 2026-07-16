# SCOPE.md

Jul 13, 2026. Ship Aug 23, 2026.
---

## GOALS

Một web service để 5 mô hình AI frontier (Claude, OpenAI, Deepseek, TBD ) cùng dự đoán các trận Ngoại hạng Anh. Mỗi dự đoán bị khoá vào database trước giờ bóng lăn và không thể sửa. Sau khi trận kết thúc, hệ thống tự chấm điểm và cập nhật bảng xếp hạng xem con AI nào đúng nhiều nhất. Kiểu cuộc đua giữa các model AI về dự đoán bóng đá.

---

## IN SCOPE (v1)

- Premier League
- 5 Model dự đoán mỗi trận, mỗi con trả về: tỷ số sau 90 phút · Win/Draw/Lose · confident rate %
- Gọi 5 con **song song (async)**, chịu lỗi từng con — 1 con timeout thì 4 con còn lại vẫn ghi
- Dự đoán ghi log trước trận, không thể sửa
- Kết quả trận nạp vào sau khi đá xong
- **Bảng xếp hạng**: con nào trúng kết quả H/D/A nhiều nhất
- Deploy lên Internet công khai, chạy không cần bật laptop

## OUT OF SCOPE (v1)
- ❌ League khác
- ❌ Kèo khác 
- ❌ Tài khoản người dùng, đăng nhập
- ❌ **Cố làm AI đoán chính xác hơn** 
- ❌ Prompt engineering vô tận để "vắt" thêm % đúng
- ❌ Frontend đẹp
- ❌ Microservices
- ❌ Data pipeline hoàn hảo
- ❌ Bất cứ thứ gì "chỉ muốn thử cho biết"
- ❌ Public building trên X/ Thread/ Facebook/ Instagram/ Reddit, Linkedln ...
- ❌ Build pipeline để tự động share post trên social platform

---

## QUYẾT ĐỊNH CHỐT SẴN

1. Gọi 3 - 5 model thông qua OpenRouter
2. Khi test - dùng model free để test cùng loại
3. Nguồn lịch thi đấu sắp tới: football-data.org v4, free tier (10 req/phút) 
4. Stack | Python, FastAPI/ RestAPI, PostgreSQL, Docker, GitHub Actions 
5. Fee EST / mo: hosting + token ~ 10$/tháng

---

## ĐỊNH NGHĨA "XONG"

Sprint kết thúc khi một người lạ có thể:

1. Mở một URL công khai,
2. Thấy bảng xếp hạng 5 con AI + dự đoán của từng con cho các trận sắp tới,
3. "Mỗi dự đoán trên trang này được ghi vào database trước giờ bóng lăn và không thể sửa. 5 con AI cùng dự đoán. Sau khi trận kết thúc sẽ trả về kết quả và tỷ lệ đúng."*
