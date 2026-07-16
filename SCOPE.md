# SCOPE.md

**Bản hợp đồng. Đóng băng Jul 13, 2026. Ship Aug 23, 2026.**

Cái gì không nằm trong danh sách IN thì là OUT. Ý tưởng nào muốn thêm → viết vào `LATER.md`, không sửa file này.

---

## MỘT CÂU DUY NHẤT

> Cho 5 con AI frontier cùng dự đoán trận Ngoại hạng Anh, ghi log dự đoán của chúng **trước giờ bóng lăn** không thể sửa, so với kết quả thật, và đưa cả cuộc thi lên internet trước Aug 23.

Đây là **dự án kỹ thuật phần mềm**. Cuộc thi giữa các AI là payload. Cái khung quanh nó (orchestration, immutability, deploy, CI) mới là điểm.

**Tinh thần: innovation > accuracy.** Tớ không quan tâm con AI đoán đúng hay sai. Cái hay là *cuộc thi tồn tại, chạy được, và công bằng*. Hack first, polish second, always ship.

---

## IN SCOPE (v1)

- Chỉ Ngoại hạng Anh (Premier League)
- **5 con LLM** dự đoán mỗi trận, mỗi con trả về: tỷ số sau 90 phút · ai thắng (H/D/A) · độ tự tin %
- Gọi 5 con **song song (async)**, chịu lỗi từng con — 1 con timeout thì 4 con còn lại vẫn ghi
- Chuẩn hoá 5 output lộn xộn về **một schema** (Pydantic validate)
- Dự đoán ghi log **trước kickoff**, không thể sửa, ép ở tầng database
- Kết quả trận nạp vào sau khi đá xong
- **Bảng xếp hạng**: con nào trúng kết quả H/D/A nhiều nhất (đây là phần "vui")
- Deploy lên internet công khai, chạy không cần bật laptop

## OUT OF SCOPE (v1) — cưỡng lại mấy cái này

- ❌ League khác
- ❌ Kèo khác (tài/xỉu, cả hai đội ghi bàn...)
- ❌ Tài khoản người dùng, đăng nhập
- ❌ **Cố làm AI đoán chính xác hơn** ← accuracy không phải mục tiêu, đừng phí thời gian ở đây
- ❌ Prompt engineering vô tận để "vắt" thêm % đúng
- ❌ Frontend đẹp
- ❌ Microservices
- ❌ Data pipeline hoàn hảo
- ❌ Bất cứ thứ gì "chỉ muốn thử cho biết"

---

## BẤT BIẾN (THE INVARIANT)

`predictions.created_at < matches.kickoff_utc`

Ép ở tầng database, không phải ở code. Mọi nỗ lực ghi đè hoặc lùi ngày một dự đoán phải **báo lỗi thật to**.

**Vì sao nó là cả dự án:** không có nó, cuộc thi vô nghĩa — làm sao biết con AI đoán *trước* trận chứ không phải sau khi đã biết tỷ số? Đây là thứ đảm bảo cuộc thi công bằng, và là thứ tớ bảo vệ được khi bị nhà tuyển dụng hỏi vặn. Hầu như không đồ án sinh viên nào có cái này.

---

## QUYẾT ĐỊNH CHỐT SẴN

| Quyết định | Đáp án |
|---|---|
| Cách gọi 5 model | OpenRouter — 1 API key, 1 hoá đơn, chọc được GPT/Claude/Gemini/Llama/Mistral |
| 5 model cụ thể | `___` (chốt ở Tuần 2 — trộn model xịn + model free) |
| Nguồn lịch thi đấu sắp tới | football-data.org v4, free tier (10 req/phút) |
| Nguồn kết quả lịch sử | football-data.co.uk CSVs |
| Stack | Python, FastAPI, PostgreSQL, Docker, GitHub Actions |
| Host | `___` |
| Trần chi tiêu / tháng (token + hosting) | **$10** (token gần như free, hosting ~$5) |
| Hạn deploy (không thương lượng) | **Mon Aug 10, 2026** |
| Fallback nếu data pipeline quá hạn Jul 27 | Hardcode 1 file CSV. Đi tiếp. |
| Fallback nếu deploy vỡ cả Tuần 4 | Deploy không kèm DB — 1 endpoint JSON tĩnh. Lấy cái URL trước. |

---

## ĐỊNH NGHĨA "XONG"

Sprint kết thúc khi một người lạ có thể:

1. Mở một URL công khai,
2. Thấy bảng xếp hạng 5 con AI + dự đoán của từng con cho các trận sắp tới,
3. Đọc câu này và biết nó đúng:

> *"Mỗi dự đoán trên trang này được ghi vào database trước giờ bóng lăn và không thể sửa. 5 con AI cùng dự đoán. Đây là con nào đang dẫn đầu."*

---

## KÝ TÊN

Commit ngày `___`. Không mở lại cho tới Aug 23.

*Ý tưởng đã đóng băng. Giờ tôi là một kỹ sư phần mềm.*